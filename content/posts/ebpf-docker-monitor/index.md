+++
date = '2026-12-08T18:24:09+02:00'
title = 'eBPF Docker Monitor with Go'
description = 'Learn how to build an eBPF container monitor in Go using cgroups v2, ring buffers, and Prometheus metrics to track Docker network traffic and file access.'
tags = ['ebpf', 'go', 'docker', 'linux', 'observability']
+++

## The idea

It could be cool to make something that lets us monitor network traffic and/or file access for each Docker container on our machine. This will allow us to mix containers, network, and filesystem events.

This way we will make an eBPF application with small eBPF programs that will work together to feed our monitor client.

## The Architecture 

Before writing a single line of C or Go, we need to define how our pieces will talk to each other.

We can't use PIDs to track our Docker containers because they rely on short-lived processes, and with scaling and restart policies, we will have a hard time following them. Instead of this, we will use a built-in Linux mechanism.

A Docker container is, in the big picture, a process running sandboxed on the host with limits. Those limits are defined with **cgroups**, and basically, cgroups are groups for processes. With cgroups, you can define limits and track usage. This [image from Julia Evans](https://wizardzines.com/comics/cgroups/) sums it all up.

![image.png](./attachments/image.png)

Linux isolates every container inside its own **cgroup v2** directory (for example `/sys/fs/cgroup/system.slice/docker-<container_id>.scope` on systemd distros like Fedora or Ubuntu). Note that this path is specific to **systemd**, on other init systems or Docker Desktop (Mac or Windows), the cgroup hierarchy might be different. I'm on Fedora _BTW_... I have some leftovers from some hydrofoil CFD testing (using OpenFOAM, Python, and Go, I will make an article on it later). If we list the running containers and then look at the folder cited above, you will immediately understand.

```shell
➜  ~ docker ps
CONTAINER ID   IMAGE                            COMMAND                  NAMES
fa5945e9e09f   openfoam-gui-test-openfoam_api   "uvicorn app.main:ap…"   openfoam_api
a43a1bc89a69   redis:alpine                     "docker-entrypoint.s…"   openfoam_redis
38808a4f315b   openfoam-2406-foampy:latest      "/openfoam/run sleep…"   openfoam_worker

➜  ~ ls /sys/fs/cgroup/system.slice | grep docker
docker-38808a4f315b755b596c374683882d79f5ff97f8ec3306396845ad9bc809c478.scope
docker-a43a1bc89a694a971dfb8d8045569c575e485edc5c0747d356582055ace63689.scope
docker-fa5945e9e09f057778bb50277020391223f74fd1b42548eb92dac4a567fd3d43.scope
docker.service
docker.socket
``` 

I'll give you a few seconds to make the correlation... Notice how the container ID matches our folder names? `38808a4f315b` and `docker-38808a4f315b755b596c374683882d79f5ff97f8ec3306396845ad9bc809c478.scope`

```shell
➜  ~ docker inspect 38808a4f315b
[
    {
        "Id": "38808a4f315b755b596c374683882d79f5ff97f8ec3306396845ad9bc809c478",
        ...
    }
]    
```

Finally we can also watch the inode number for each cgroup folder 

```shell
➜  system.slice stat -c "%i %n" /sys/fs/cgroup/system.slice/docker-*.scope
15744 /sys/fs/cgroup/system.slice/docker-38808a4f315b....c478.scope
17955 /sys/fs/cgroup/system.slice/docker-a43a1bc89a69....3689.scope
15331 /sys/fs/cgroup/system.slice/docker-fa5945e9e09f....3d43.scope
```

So here is our neat trick. The inode number `15744` of that cgroup folder is the exact same 64-bit `cgroup_id` that the Linux kernel exposes to our eBPF programs. One single ID ties everything together: the container name in Go, the filesystem syscalls, and the network packets.

So to sum up : 
- `15744` is our `cgroup_id` which is a `uint64` (also the inode of the `/sys/fs/cgroup/system.slice/docker-38808a4f315b....c478.scope` folder)
- `38808a4f315b...` is a 64-character string hash for the `container_id`
- `openfoam_worker` is our container name mapped in Docker for the `container_id`

![arch.png](./attachments/arch.png)

So we will have eBPF programs for network metrics and logs, shared storage via **eBPF maps**, and a **Ring Buffer**.

TLDR: A **Ring Buffer** is simply a fixed-size **eBPF map** that works like a circular queue (FIFO) to stream events to User Space. If Go doesn't read fast enough and the buffer gets full, new incoming events are dropped until space frees up, so it never blocks the kernel. Here is [the documentation](https://docs.ebpf.io/linux/map-type/BPF_MAP_TYPE_RINGBUF/) for it !

## Prerequisites

Before we dive into the code, you'll need a few tools installed on your machine : 
- **Clang & LLVM** : to compile our C code into eBPF bytecode.
- **bpftool** : to generate the `vmlinux.h` header and inspect maps.
- **bpf2go** : the tool that generates Go bindings for our eBPF programs. You can install it with :
  ```shell
  go install github.com/cilium/ebpf/cmd/bpf2go@latest
  ```
You can omit them, but you'll get errors when compiling the app, just saying... 

## Getting the Containers' IDs

Since we've seen that Docker containers are constrained by **cgroups**, I'll try not to use the Docker library to retrieve the identifiers as they are in the `/sys/fs/cgroup/system.slice` directory.

For the boilerplate I'll use the same project as the minimal example from the previous article, don't be surprised in the commit logs (if you take a look) if you see the same minimal.bpf.c and other files, I'll remove them after but I need a working base. 

First we will create multiple `struct`s for our containers' data. Please note that `Trace` is not fully defined yet because I'm not there yet. Here is the content of the newly created `internal/docker/container.go`

```go
type Metrics struct {
	TxCount uint64
	RxCount uint64
}

type Trace struct {
	Data string
}

type Container struct {
	ID       string
	CgroupID uint64
	Name     string
	Metrics  Metrics
	Traces   []Trace
}
```

We will scan `/sys/fs/cgroup/system.slice`, filter out all the Docker cgroup folders and get their 64-character identifiers present in the folder's name as well as their inode. 

```go

const cgroupDir = "/sys/fs/cgroup/system.slice"

func Discover() (map[uint64]*Container, error) {

	entries, err := os.ReadDir(cgroupDir)

	if err != nil {
		return nil, err
	}

	containers := make(map[uint64]*Container)

	for _, entry := range entries {

		if !isDockerCgroup(entry) {
			continue
		}

		containerID := parseContainerID(entry)

		inode, err := getInode(entry)

		if err != nil {
			return nil, err
		}

		containers[inode] = &Container{
			ID:       containerID,
			Name:     "Test container",
			CgroupID: inode,
		}
	}

	return containers, nil
}
```

For the functions they are really simple, the inode one is more subtle. `isDockerCgroup` is a simple filter function for a directory entry.

```go
func isDockerCgroup(entry os.DirEntry) bool {

	if !entry.IsDir() {
		return false
	}

	directoryName := entry.Name()

	if !strings.HasPrefix(directoryName, "docker-") {
		return false
	}

	if !strings.HasSuffix(directoryName, ".scope") {
		return false
	}

	return true
}
```

`parseContainerID` is here to extract the Docker identifier from the folder name

```go
func parseContainerID(entry os.DirEntry) string {

	directoryName := entry.Name()

	containerID := strings.TrimPrefix(directoryName, "docker-")

	containerID = strings.TrimSuffix(containerID, ".scope")

	return containerID
}
```

Finally `getInode` as its name implies will ask the filesystem for the index node with a `syscall`

```go
func getInode(entry os.DirEntry) (uint64, error) {

	info, err := entry.Info()

	if err != nil {
		return 0, err
	}

	stat, ok := info.Sys().(*syscall.Stat_t)

	if !ok {
		return 0, fmt.Errorf("failed to get inode for %s", entry.Name())
	}

	return stat.Ino, nil
}
```

In the `cmd/ebpf-docker-monitor/main.go` we simply call and display.

```go
package main

import (
	"ebpf-docker-monitor/internal/docker"
	"log"
)

func main() {
	discover, err := docker.Discover()

	if err != nil {
		log.Fatal(err)
	}

	for cgroupID, container := range discover {
		log.Printf("Container: %s (%s), Cgroup ID: %d", container.ID, container.Name, cgroupID)
	}
}
```

Now if we run it we have almost all the data we need except the name of the container (also I've manually reduced here the 64-character hash to make it more readable)

 ```shell
 ➜ make run
go generate ./...
go build -o bin/ebpf-docker-monitor ./cmd/ebpf-docker-monitor
sudo ./bin/ebpf-docker-monitor
2026/12/02 16:24:59 Container: a43a1bc89a69....3689 (Test container), Cgroup ID: 17955
2026/12/02 16:24:59 Container: fa5945e9e09f....3d43 (Test container), Cgroup ID: 15331
2026/12/02 16:24:59 Container: 38808a4f315b....c478 (Test container), Cgroup ID: 15744
 ```

A quick word on `sudo`, loading and attaching eBPF programs to the kernel is a privileged operation. You'll need `CAP_BPF`, `CAP_SYS_ADMIN` or simply `root` access to run the monitor.

## Getting the containers' names

I mentioned earlier that I wouldn't use the official Docker Go SDK (the legacy `docker/docker` client, which has since been deprecated in favor of the `moby/moby` client module). Instead, we'll simply query `/var/run/docker.sock`. Since it exposes a standard REST API, it's straightforward: we call it, fetch all running containers, and map their names back to their identifiers. The official SDK is quite heavy, and we only need a single endpoint. 

**Security Warning** : keep in mind that having write access to the Docker Unix socket is equivalent to having **root** privileges on the host. Be careful with who can access this socket, so don't make an eBPF webservice with unrestricted public upload and remote code execution for instance.  

First, let's create a new file `internal/docker/client.go`. To fetch the container list, we'll call `GET /containers/json` ([documentation](https://docs.docker.com/reference/api/engine/version/v1.57/operations/ContainerList/)). From the JSON response, we only care about two fields:
- `Id`: the 64-character hexadecimal string identifying the container.
- `Names`: the names associated with the container. As noted in the documentation, *"For historic reasons, names are prefixed with a forward-slash."*

We can define a minimal struct matching only the fields we need from the API response:

```go
type dockerContainer struct {
	ID    string   `json:"Id"`
	Names []string `json:"Names"`
}
```

According to the [documentation](https://docs.docker.com/reference/api/engine/version/v1.57/operations/ContainerList/), the  `curl` request looks like this:

```shell
curl \
  --request GET \
  --unix-socket "\${DOCKER_SOCKET:-/var/run/docker.sock}" \
  --header 'Accept: application/json' \
  'http://localhost/v1.57/containers/json'
```

Next, we need an HTTP client capable of talking over a **Unix socket** instead of the network. Go's `net/http` makes this clean because it decouples the high-level HTTP logic (`http.Client`) from the underlying transport layer (`http.Transport`). 

By overriding `DialContext` on `http.Transport` (which uses DNS and TCP by default), we redirect all traffic through local Inter-Process Communication (IPC) via the Unix socket. I took this pattern from this [Podman Go example](https://oneuptime.com/blog/post/2026-03-18-use-podman-rest-api-with-go/view), as the Podman REST API mirrors the Docker one.

Note that `http.Client` still requires a valid URL with a complete scheme (`http://...`). That's why we pass `http://localhost`, even though there is no TCP server listening on localhost, `http://pizza-network` would have worked just as well !

```go
func newDockerClient(socketPath string) *http.Client {
	return &http.Client{
		Transport: &http.Transport{
			DialContext: func(ctx context.Context, network, addr string) (net.Conn, error) {
				var d net.Dialer
				return d.DialContext(ctx, "unix", socketPath)
			},
		},
		Timeout: 30 * time.Second,
	}
}
```

Now for the fun part,  fetching and mapping the names :

```go
func fetchContainerNames() (map[string]string, error) {

	// Initialize our custom HTTP client pointing to the Docker Unix socket
	client := newDockerClient("/var/run/docker.sock")

	// The API version prefix (v1.57) is optional
	// omitting it defaults to the daemon's supported version
	response, err := client.Get("http://localhost/containers/json")
	if err != nil {
		return nil, err
	}

	defer func() {
		_ = response.Body.Close()
	}()

	if response.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("failed to get containers: %s", response.Status)
	}

	var containers []dockerContainer

	// Decode the JSON response directly into our slice of structs
	if err := json.NewDecoder(response.Body).Decode(&containers); err != nil {
		return nil, err
	}

	containerNames := make(map[string]string, len(containers))

	for _, container := range containers {
		if len(container.Names) == 0 {
			continue
		}

		// Map the container ID to its name, stripping the leading forward-slash
		containerNames[container.ID] = strings.TrimPrefix(container.Names[0], "/")
	}

	return containerNames, nil
}
```

Finally we can get the container names and enrich our struct in the `Discover()` function

```go
func Discover() (map[uint64]*Container, error) {

	containerNames, err := fetchContainerNames()

	if err != nil {
		return nil, err
	}

	...

	for _, entry := range entries {

		....

		containers[inode] = &Container{
			ID:       containerID,
			Name:     containerNames[containerID],
			CgroupID: inode,
		}
	}

	return containers, nil
}
```

This is now the output, as expected with the right container names

```shell
➜ make run
go generate ./...
go build -o bin/ebpf-docker-monitor ./cmd/ebpf-docker-monitor
sudo ./bin/ebpf-docker-monitor
2026/12/03 10:54:52 Container: 38808a4f315b....c478 (openfoam_worker), Cgroup ID: 15744
2026/12/03 10:54:52 Container: a43a1bc89a69....3689 (openfoam_redis), Cgroup ID: 17955
2026/12/03 10:54:52 Container: fa5945e9e09f....3d43 (openfoam_api), Cgroup ID: 15331
```

## Kernel Space Program

If we take a look at our diagram, we have three **BPF maps** with one as a **RingBuf**. Since the **BPF map** `tracked_cgroups` is used by all programs (`cgroup_skb` and `tp/syscalls/sys_enter_openat`) we will use a single BPF C entrypoint file, this way we won't add complexity as we go but we will use multiple header files in order to have a clean structure when we'll be sure that our probe is working.

If you haven't generated your CO-RE (**C**ompile **O**nce - **R**un **E**verywhere) header file with all the kernel type definitions we can use with BPF you can generate it with this command

```shell
➜ cd bpf/headers
➜ bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h
skipping /sys/kernel/btf/vmlinux (will be loaded as base)
```

First we will create the `bpf/monitor.bpf.c` and add the mandatory license section as well as an output to the kernel debug logs using `bpf_printk`

```c
//go:build ignore

#include "vmlinux.h"
#include <bpf/bpf_helpers.h>

SEC("tp/syscalls/sys_enter_write")
int handle_tp(void *ctx)
{
	bpf_printk("BPF triggered");

	return 0;
}

char LICENSE[] SEC("license") = "Dual BSD/GPL";
```

In order to compile it we have to run `go generate ./...` at the root of our project but sadly it will not do anything if we don't have a directive in order to specify how to compile the file. I've created an `internal/probe/gen.go` file that only contains directives 

```go
package probe

//go:generate go tool bpf2go -no-strip -tags linux Bpf ../../bpf/monitor.bpf.c -- -I../../bpf/headers -Wno-missing-declarations
```

This directive is a bit complex, so I'll try to explain it simply :
- `//go:generate` each time you run `go generate ./...` what's after is called, and there must be no space between `//` and `go:generate` otherwise it's ignored
- `go tool bpf2go` Go asks the `bpf2go` tool to generate bindings from our BPF file.
	- `-no-strip` we ask to keep debug info and symbols from the `.o` files, it's mandatory for `CO-RE` to work and for the Linux Kernel verifier.
	-  `-tags linux` it adds `//go:build linux` on top of the generated Go files preventing the build from running on Windows for instance.
	- `Bpf` it's the prefix chosen for all the files and functions like `bpf_bpfel.go`,  `BpfObjects` or `LoadBpfObjects()`, I could have chosen `pizza` and it would have been `pizza_bpfel.go`, `pizzaObjects`  and `LoadPizzaObjects()` note that it's case-sensitive, so the public/private visibility will be enforced as well.
- `--` the separator for the `clang` compiler
	- `-I../../bpf/headers` we include the header files for the compilation
	- `-Wno-missing-declarations` disables warnings if a function does not have a prototype in a `.h` file

Now that we've successfully run the generate command we have four new files like in the previous article, so I won't be long on this part, I copy the boilerplate code but instead of leaving it in the `main.go` we will add it to `internal/probe/monitor.go` the only thing differing is that I've removed the global variable section.

```go
package probe

import (
	"log"

	"github.com/cilium/ebpf/link"
	"github.com/cilium/ebpf/rlimit"
)

func LoadMonitor() {
	// Remove memlock limit for kernels < 5.11
	if err := rlimit.RemoveMemlock(); err != nil {
		log.Fatalf("Failed to remove memlock: %v", err)
	}

	// 1. Load embedded BPF spec
	spec, err := LoadBpf()
	if err != nil {
		log.Fatalf("Failed to load BPF spec: %v", err)
	}

	// 2. Load eBPF objects into the kernel
	var objs BpfObjects
	if err := spec.LoadAndAssign(&objs, nil); err != nil {
		log.Fatalf("Failed to load and assign BPF objects: %v", err)
	}
	defer objs.Close()

	// 3. Hook to the sys_enter_write tracepoint
	tp, err := link.Tracepoint("syscalls", "sys_enter_write", objs.HandleTp, nil)

	if err != nil {
		log.Fatalf("Failed to attach tracepoint: %v", err)
	}
	defer tp.Close()

	log.Print("eBPF monitoring active. Waiting for events (Ctrl+C to quit)...")
}
```

Now if we run our program and watch the `/sys/kernel/debug/tracing/trace_pipe` we have this working output as expected (not filtering on a specific PID)

```shell
➜  ~ sudo cat /sys/kernel/debug/tracing/trace_pipe
 ebpf-docker-mon-921954  [011] ...11 423765.942111: bpf_trace_printk: BPF triggered
          auditd-895     [004] ...11 423765.942112: bpf_trace_printk: BPF triggered
 ebpf-docker-mon-922165  [011] ...11 423770.160148: bpf_trace_printk: BPF triggered
          auditd-895     [005] ...11 423770.160148: bpf_trace_printk: BPF triggered
```

----

Small note, I use GoLand as my main IDE but the C/C++ support is nonexistent, so I'm using Zed which has native support for C/C++. But since we use custom directives for `clang` we need to add a custom `.clangd` file at the root so the language engine can understand what's going on based on our `gen.go` directive file.

```yaml
CompileFlags:
  Add:
    - -target
    - bpf
    - -D__TARGET_ARCH_x86 # Change if you are on ARM64 or WTF64
    - -I./bpf/headers
    - -Wno-missing-declarations
    - -Wno-unknown-attributes
```
## BPF maps and network probe 

Now that we have our `monitor.bpf.c` compiling and running in our kernel, we will add our data structures for the metrics we need and the inode identifiers for filtering. From the **eBPF Map** type [documentation](https://ebpf.io), we could choose between `BPF_MAP_TYPE_HASH` and `BPF_MAP_TYPE_ARRAY`, but here we will use `HASH` because `ARRAY` is not really a key/value data structure, it uses indexes starting from `0` and is limited to its key type `__u32`, so 32 bits. Our inodes, on the other hand, are 64 bits (`__u64`), which is the max size of `ino_t` in the Linux kernel. So we're much better off with `HASH` as it can hold a key of type `__u64` and directly store our inodes (and implicitly, our container identifiers).

First we will define our `tracked_cgroups` `BPF_MAP_TYPE_HASH` so the filtering is done easily (I've also added a macro to define the max entries of each map)

```c
#define MAX_ENTRIES 1024

struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, MAX_ENTRIES);
    __type(key, __u64);
    __type(value, __u8);
} tracked_cgroups SEC(".maps");
```

For the network metrics we will use a struct in order to store the number of bytes in `TX` or `RX`, then we will add it to our map named `container_network_stats`.

```c
struct network_stats {
    __u64 rx_bytes;
    __u64 tx_bytes;
};

struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, MAX_ENTRIES);
    __type(key, __u64);
    __type(value, struct network_stats);
} container_network_stats SEC(".maps");
```

Now we can define the two handlers that will take care of filtering and counting the bytes coming in and out of our containers. We will return `1` and not `0` because unlike programs that use `0` to say "no errors" here a `0` means **DROP** the packet so... as we only count, we will not interrupt the traffic.

```c
SEC("cgroup_skb/ingress")
int handle_ingress(struct __sk_buff *skb){
	bpf_printk("packet IN");
    return 1;
}

SEC("cgroup_skb/egress")
int handle_egress(struct __sk_buff *skb){
    bpf_printk("packet OUT");
    return 1;
}
```

Now I want to try it before using our maps because `cgroup_skb/*` is not the same type as `tp/*`, the current Go code can't compile because now we are using new hook points. As the name implies and from the description on [aya-rs.dev](https://aya-rs.dev/book/programs/cgroup-skb.html) 

> Cgroup SKB programs are attached to v2 cgroups and get triggered by network traffic (egress or ingress) associated with processes inside the given cgroup. They allow to intercept and filter the traffic associated with particular cgroups (and therefore - containers).

----

**Sudden realization in the writing of the article** I have two choices : 
- **A** - Keeping my `tracked_cgroups` map and hooking the `cgroup_skb/*` globally and potentially watching every network bit that transits on the machine but on a single hook point
- **B** - Hooking `cgroup_skb/*` from the Go code to each of my containers but having to Link each one and risking memory leaks if there are 10 containers that are killed and not tracked.

Since eBPF is really efficient, I'll go with **A** and instead of hooking on `/sys/fs/cgroup/system.slice/docker-<id>.scope`, I'll use `/sys/fs/cgroup/system.slice`.

----

First we will create a new struct for holding our BPF objects, links as well as an attached method to later clean up things.

```go
type Monitor struct {
	objs    BpfObjects
	ingress link.Link
	egress  link.Link
}

func (m *Monitor) Close() error {
	return errors.Join(
		m.ingress.Close(),
		m.egress.Close(),
		m.objs.Close(),
	)
}
```

Then, same as the minimal example we will remove the memory limit, load BPF specs and objects. The only difference is now we return our `Monitor` data structure and we need a cgroup path.

```go
func NewMonitor(cgroupPath string) (*Monitor, error) {

	// Remove memlock limit for kernels < 5.11
	if err := rlimit.RemoveMemlock(); err != nil {
		return nil, fmt.Errorf("failed to remove memlock: %v", err)
	}

	// 1. Load embedded BPF spec
	spec, err := LoadBpf()
	if err != nil {
		return nil, fmt.Errorf("failed to load BPF spec: %v", err)
	}

	// 2. Load eBPF objects into the kernel

	var objs BpfObjects
	if err := spec.LoadAndAssign(&objs, nil); err != nil {
		return nil, fmt.Errorf("failed to load and assign BPF objects: %v", err)
	}
	
	...
```

Then we will hook onto both ingress and egress network monitors and then return our object.

```go
	...
	
	ingress, err := link.AttachCgroup(link.CgroupOptions{
		Path:    cgroupPath,
		Attach:  ebpf.AttachCGroupInetIngress,
		Program: objs.HandleIngress,
	})

	if err != nil {
		return nil, fmt.Errorf("failed to attach ingress cgroup: %v", err)
	}

	egress, err := link.AttachCgroup(link.CgroupOptions{
		Path:    cgroupPath,
		Attach:  ebpf.AttachCGroupInetEgress,
		Program: objs.HandleEgress,
	})

	if err != nil {
		return nil, fmt.Errorf("failed to attach egress cgroup: %v", err)
	}

	return &Monitor{
		objs:    objs,
		ingress: ingress,
		egress:  egress,
	}, nil
}
```

And finally in our `main.go` we can call our function with the right cgroup folder

```go
	// Load the eBPF program
	monitor, err := probe.NewMonitor("/sys/fs/cgroup/system.slice")

	if err != nil {
		return
	}

	defer monitor.Close()
```

And if we run our Go program now in the `/sys/kernel/debug/tracing/trace_pipe` we will be able to see ALL network packets transiting on my machine.

```shell
➜ sudo cat /sys/kernel/debug/tracing/trace_pipe
          <idle>-0       [002] ..s21 429722.945219: bpf_trace_printk: packet IN
          <idle>-0       [002] ..s21 429722.945229: bpf_trace_printk: packet IN
 systemd-resolve-372245  [004] ...11 429723.240324: bpf_trace_printk: packet OUT
 systemd-resolve-372245  [003] ...11 429724.990552: bpf_trace_printk: packet OUT
          chrome-945666  [002] ..s11 429725.376469: bpf_trace_printk: packet IN
          chrome-945666  [002] ..s21 429725.376489: bpf_trace_printk: packet OUT
 systemd-resolve-372245  [003] ...11 429725.990650: bpf_trace_printk: packet OUT
 systemd-resolve-372245  [001] ...11 429726.099353: bpf_trace_printk: packet OUT
          <idle>-0       [002] ..s21 429726.116005: bpf_trace_printk: packet IN
      tailscaled-1564    [007] ...11 429726.734925: bpf_trace_printk: packet OUT
      tailscaled-1564    [007] ...11 429726.734981: bpf_trace_printk: packet OUT
      tailscaled-1268    [003] ...11 429726.735100: bpf_trace_printk: packet OUT
       syncthing-1347    [012] ..s21 429729.443046: bpf_trace_printk: packet IN
       syncthing-1347    [012] ...11 429729.443067: bpf_trace_printk: packet OUT
       syncthing-1347    [012] ...11 429729.443099: bpf_trace_printk: packet OUT
 irq/212-iwlwifi-854     [004] ..s21 429729.691862: bpf_trace_printk: packet IN
 systemd-resolve-372245  [007] ...11 429729.827437: bpf_trace_printk: packet OUT
 systemd-resolve-372245  [007] ...11 429729.827545: bpf_trace_printk: packet OUT
 ...
```

As you can see there are a lot of things but not a lot of containers yet ah ah. We need to implement the filtering mechanism as well as the hydration of our BPF map `tracked_cgroups`. For this part we will add a simple method to our `Monitor` struct that will use the bindings created by bpf2go

```go
func (m *Monitor) SyncContainers(containers map[uint64]*docker.Container) error {
	for cgroupID, _ := range containers {
		err := m.objs.TrackedCgroups.Put(cgroupID, uint8(1))

		if err != nil {
			return fmt.Errorf("failed to put cgroup %d : %v", cgroupID, err)
		}
	}

	return nil
}
```

We can now in the `main.go` call our method 

```go
...

// Load the eBPF program
monitor, err := probe.NewMonitor("/sys/fs/cgroup/system.slice")

if err != nil {
	return
}

defer monitor.Close()

err = monitor.SyncContainers(containers)

if err != nil {
	return
}



...
```

Finally in our eBPF programs we can add the filter on the cgroup. We can get the cgroup identifier from the current packet with the function `bpf_skb_cgroup_id`. According to the [documentation](https://docs.ebpf.io/linux/helper-function/bpf_skb_cgroup_id/) we can read 

> This helper can be used on TC egress path, but not on ingress, and is available only if the kernel was compiled with the **CONFIG_SOCK_CGROUP_DATA** configuration option.

 **TC** stands for Traffic Control and the main program types used are `BPF_PROG_TYPE_SCHED_CLS` and `BPF_PROG_TYPE_SCHED_ACT`. To quote again another page of the official [documentation](https://docs.ebpf.io/linux/program-type/BPF_PROG_TYPE_SCHED_CLS/) 

> TC can be used for a number of use cases, all of them having to do with the manipulation of traffic. TC is for example used to implement QoS (Quality of Service) allowing latency sensitive traffic like VoIP (Voice over IP) to be processed ahead of lets say web traffic. It can also drop packets to simulate packet-loss, add latency to simulate distant clients or apply bandwidth limitations for applications or users, to name a few.

 I didn't know that before, that's why I've made this diagram to better represent the concepts

![tc-vs-skb.drawio.png](./attachments/tc-vs-skb.drawio.png)

We can't filter with cgroup at `TC` level because the kernel hasn't read the destination IP address / port yet to find which process it belongs to. That's why the docs say we can only use this on the egress side at TC level and it will always return zero on ingress. Anyway it's not something relevant for our case but I find it interesting to dive behind the words and try to understand the concepts, rather than coding and only doing what's on the plan, it's more rewarding.

We can now use the built-in function of BPF and filter from our maps inside our eBPF programs. We can retrieve the current cgroup identifier with 

```c
__u64 cgroup_id = bpf_skb_cgroup_id(skb);
```

Then look into our BPF Map with its reference and the current packet's cgroup id

```c 
bpf_map_lookup_elem(&tracked_cgroups, &cgroup_id)
```

That gives us this (I will refactor it into a simple function because the code will be redundant between both ingress and egress handlers)

```c
SEC("cgroup_skb/ingress")
int handle_ingress(struct __sk_buff *skb){

    __u64 cgroup_id = bpf_skb_cgroup_id(skb);

    if(bpf_map_lookup_elem(&tracked_cgroups, &cgroup_id) == NULL){
        return 1;
    }

	bpf_printk("packet IN");

    return 1;
}

SEC("cgroup_skb/egress")
int handle_egress(struct __sk_buff *skb){

    __u64 cgroup_id = bpf_skb_cgroup_id(skb);

    if(bpf_map_lookup_elem(&tracked_cgroups, &cgroup_id) == NULL){
        return 1;
    }

    bpf_printk("packet OUT");
    return 1;
}
```

Now let's run `sudo cat /sys/kernel/debug/tracing/trace_pipe` and see what's going on. 

```shell
➜  ~ sudo cat /sys/kernel/debug/tracing/trace_pipe

```

NOTHING ! As expected, before we had a ton of logs but if we run a network command like `docker exec openfoam_redis redis-cli ping` we finally get related network events / packets between the Redis CLI and the Redis server

```shell
➜  ~ sudo cat /sys/kernel/debug/tracing/trace_pipe

           <...>-1113636 [002] ...11 607210.593683: bpf_trace_printk: packet OUT
           <...>-1113636 [002] ..s21 607210.593705: bpf_trace_printk: packet IN
           <...>-1113636 [002] b.s21 607210.593714: bpf_trace_printk: packet OUT
           <...>-1113636 [002] ..s21 607210.593715: bpf_trace_printk: packet IN
           <...>-1113636 [002] ...11 607210.593722: bpf_trace_printk: packet OUT
           <...>-1113636 [002] ..s21 607210.593723: bpf_trace_printk: packet IN
           <...>-1113636 [002] ...11 607210.593759: bpf_trace_printk: packet OUT
           <...>-1113636 [002] ..s21 607210.593761: bpf_trace_printk: packet IN
           <...>-1113636 [002] ..s31 607210.593763: bpf_trace_printk: packet OUT
           <...>-1113636 [002] ..s21 607210.593764: bpf_trace_printk: packet IN
    redis-server-6460    [003] ...11 607210.597480: bpf_trace_printk: packet OUT
    redis-server-6460    [003] ..s21 607210.597487: bpf_trace_printk: packet IN
    redis-server-6460    [003] ..s31 607210.597491: bpf_trace_printk: packet OUT
    redis-server-6460    [003] ..s21 607210.597492: bpf_trace_printk: packet IN
       redis-cli-1113636 [001] ...11 607210.598135: bpf_trace_printk: packet OUT
       redis-cli-1113636 [001] ..s21 607210.598142: bpf_trace_printk: packet IN
    redis-server-6460    [003] ...11 607210.598394: bpf_trace_printk: packet OUT
    redis-server-6460    [003] ..s21 607210.598397: bpf_trace_printk: packet IN
    redis-server-6460    [003] ..s31 607210.598399: bpf_trace_printk: packet OUT
    redis-server-6460    [003] ..s21 607210.598406: bpf_trace_printk: packet IN

```

## Ramp up the counters

Since the packets are now from the tracked cgroups it will be quite simple to increment our containers' network statistics. First on the Go side we will initialize the counters, since less boilerplate code inside the probe is better. Inside the `SyncContainers` method we will fill the network stats struct for each container. 

```go
func (m *Monitor) SyncContainers(containers map[uint64]*docker.Container) error {
	for cgroupID, _ := range containers {
	
		...

		if err := m.objs.ContainerNetworkStats.Put(cgroupID, BpfNetworkStats{}); err != nil {
			return fmt.Errorf("init network stats for %d: %w", cgroupID, err)
		}
	}

	return nil
}
```

Confirming that `make run` does not throw errors we can now get back into our eBPF program. In order to prevent duplication we can create a new function that will take the context and the type of packet.

```c
void increment_network_counter(struct __sk_buff *skb, bool is_ingress){

    __u64 cgroup_id = bpf_skb_cgroup_id(skb);

    if (bpf_map_lookup_elem(&tracked_cgroups, &cgroup_id) == NULL) {
        return;
    }

    if(is_ingress){
        bpf_printk("packet IN");
    } else {
        bpf_printk("packet OUT");
    }

}

SEC("cgroup_skb/ingress")
int handle_ingress(struct __sk_buff *skb){
    increment_network_counter(skb, true);
    return 1;
}

SEC("cgroup_skb/egress")
int handle_egress(struct __sk_buff *skb){
    increment_network_counter(skb, false);
    return 1;
}
```

This way our handlers stay lean and readable. In order to increment our counter we first have to retrieve the pointer to the associated network structure and use an atomic increment helper like `__sync_fetch_and_add`. This is crucial because eBPF programs run on every CPU core. Without atomicity, two packets arriving at the same time on different cores could cause a **race condition** on the same counter. Using the same `bpf_map_lookup_elem` we can now search into our newly initialized `container_network_stats` BPF map and depending on the type of packet increment the `rx_bytes` or `tx_bytes` counter.

```c
void increment_network_counter(struct __sk_buff *skb, bool is_ingress){

    __u64 cgroup_id = bpf_skb_cgroup_id(skb);

    if (bpf_map_lookup_elem(&tracked_cgroups, &cgroup_id) == NULL) {
        return;
    }

    struct network_stats *stats = bpf_map_lookup_elem(&container_network_stats, &cgroup_id);

    if(is_ingress){
        __sync_fetch_and_add(&stats->rx_bytes, skb->len);

        bpf_printk("packet IN");
    } else {
        __sync_fetch_and_add(&stats->tx_bytes, skb->len);
        
        bpf_printk("packet OUT");
    }

}
```

Running `make run` ... the program stops, and we are greeted by this error 

```shell
➜  make run
go generate ./...
go build -o bin/ebpf-docker-monitor ./cmd/ebpf-docker-monitor
sudo ./bin/ebpf-docker-monitor
2026/12/06 18:31:39 Container: 38...78 (openfoam_worker), Cgroup ID: 15744
2026/12/06 18:31:39 Container: a4...89 (openfoam_redis), Cgroup ID: 17955
2026/12/06 18:31:39 Container: fa...43 (openfoam_api), Cgroup ID: 15331

2026/12/06 18:31:39 failed to load and assign BPF objects: assign values: field HandleEgress: program handle_egress: load program: permission denied:  (62 line(s) omitted)
make: *** [Makefile:10: run] Error 1
```

_permission denied_ ? Still I ran it with sudo so it must be something missing, especially in the error log. The [documentation](https://ebpf-go.dev/concepts/verifier-errors/) says : 

> A VerifierError is typically wrapped in other errors by the time it's returned to your application. By default (`%s`, `%v`, or calling `Error()`), the error renders a single-line summary. On kernels with diagnostics support, this is a short form of the 'Reason' and 'Suggestion' diagnostics.

And provides an example error message : 

```shell
load program: permission denied: R0 has never been initialized on this path, so the verifier cannot use it as an input (Initialize R0 on every path before this instruction)
```

Since the error is from the section where we `load and assign BPF objects` we can add a new directive from eBPF in order to see the whole error log. This helps us debug using the nice snippet from the documentation.

```go
func NewMonitor(cgroupPath string) (*Monitor, error) {

	...

	// 2. Load eBPF objects into the kernel
	var objs BpfObjects
	if err := spec.LoadAndAssign(&objs, nil); err != nil {

		ve, _ := errors.AsType[*ebpf.VerifierError](err)
		
		fmt.Printf("%-10v\n", ve)

		return nil, fmt.Errorf("failed to load and assign BPF objects: %v", err)
	}

	...
}
```

```shell
➜  ebpf-docker-monitor git:(main) ✗ make run
go generate ./...
go build -o bin/ebpf-docker-monitor ./cmd/ebpf-docker-monitor
sudo ./bin/ebpf-docker-monitor
2026/12/06 18:35:25 Container: 38...78 (openfoam_worker), Cgroup ID: 15744
2026/12/06 18:35:25 Container: a4...89 (openfoam_redis), Cgroup ID: 17955
2026/12/06 18:35:25 Container: fa...43 (openfoam_api), Cgroup ID: 15331

load program: permission denied:
        (53 line(s) omitted)
          Instruction context:
              11 | (18) r1 = 0xffff8cc8c35a9c00
          >>> 13 | (85) call bpf_map_lookup_elem#1
              14 | (61) r1 = *(u32 *)(r6 +0)
              15 | (db) lock *(u64 *)(r0 +8) += r1

        Suggestion:
          Add a NULL check before the access and dereference the pointer only on the non-NULL path.

        processed 14 insns (limit 1000000) max_states_per_insn 0 total_states 1 peak_states 1 mark_read 0
2026/12/06 18:35:25 failed to load and assign BPF objects: assign values: field HandleEgress: program handle_egress: load program: permission denied:  (62 line(s) omitted)
make: *** [Makefile:10: run] Error 1
```

And indeed it's much clearer,  *Add a NULL check before the access and dereference the pointer only on the non-NULL path.* 
So, I forgot to add a NULL check after getting the pointer, the verifier is doing great and prevents us from shipping runtime errors.

```c
...

struct network_stats *stats = bpf_map_lookup_elem(&container_network_stats, &cgroup_id);

if(stats == NULL){ // this was the missing check
	return; 
}

...
```

Running the same `ping` command and `cat` command to the kernel trace pipe we get the same output. So now on the Go side we must exploit the data in the network map !

```shell
➜  ~ sudo cat /sys/kernel/debug/tracing/trace_pipe
           <...>-1390558 [009] ...11 695167.382416: bpf_trace_printk: packet OUT
           <...>-1390558 [009] ..s21 695167.382439: bpf_trace_printk: packet IN
...
    redis-server-6460    [014] ..s31 695167.383211: bpf_trace_printk: packet OUT
    redis-server-6460    [014] ..s21 695167.383230: bpf_trace_printk: packet IN
```

Now we will create a new method `ReadNetworkStats` in our `monitor.go` file, this way, using the current instance of `Monitor` we will be able to access the BPF objects and our Map. Using the lookup function we can search our map and copy its content.

```go
func (m *Monitor) ReadNetworkStats(containers map[uint64]*docker.Container) error {
	for cgroupID, _ := range containers {

		var networkStats = BpfNetworkStats{}

		err := m.objs.ContainerNetworkStats.Lookup(cgroupID, &networkStats)

		if err != nil {
			return err
		}

		fmt.Println(networkStats)
	}

	return nil
}

```

Using a ticker to run every second while running the Redis ping command at the same time we now have an incrementing output. Here is our updated `main.go` file.

```go
func main() {

	...

	err = monitor.SyncContainers(containers)

	if err != nil {
		log.Fatal(err)
	}

	ticker := time.NewTicker(time.Second)
	defer ticker.Stop()

	stopper := make(chan os.Signal, 1)
	signal.Notify(stopper, os.Interrupt, syscall.SIGTERM)

	for {
		select {
		case <-ticker.C:
		
			if err := monitor.ReadNetworkStats(containers); err != nil {
				log.Printf("error reading network stats: %v", err)
				continue
			}
			
		case <-stopper:
			log.Println("Shutting down gracefully...")
			return
		}
	}
}
```

```shell
➜  make run
go generate ./...
go build -o bin/ebpf-docker-monitor ./cmd/ebpf-docker-monitor
sudo ./bin/ebpf-docker-monitor
{{{}} 0 0}
{{{}} 0 0}
{{{}} 0 0}
{{{}} 0 0}
{{{}} 0 0}
{{{}} 5570 5570}
{{{}} 0 0}
{{{}} 0 0}
{{{}} 7241 7241}
```

This is cool but quite ugly so let's implement an output method for our container's objects. In `container.go` we decorate the `Container` struct like this 

```go
type Container struct {
	ID       string
	CgroupID uint64
	Name     string
	Metrics  Metrics
	Traces   []Trace
}

func (c *Container) PrintNetworkStats() {
	log.Printf("[%s] RX: %d B | TX: %d B", c.Name, c.Metrics.RxCount, c.Metrics.TxCount)
}
```

Then in our `monitor.go` we remove the `Println` and update our counters. Note that I've added another check to prevent our program from crashing in case a tracked container is stopped or removed.

```go
func (m *Monitor) ReadNetworkStats(containers map[uint64]*docker.Container) error {
	for cgroupID, _ := range containers {

		var networkStats BpfNetworkStats = BpfNetworkStats{}

		err := m.objs.ContainerNetworkStats.Lookup(cgroupID, &networkStats)

		if err != nil {
			if errors.Is(err, ebpf.ErrKeyNotExist) {
				continue // if the container is stopped or else
			}
			return fmt.Errorf("lookup network stats for %d: %w", cgroupID, err)
		}

		containers[cgroupID].Metrics = docker.Metrics{
			RxCount: networkStats.RxBytes,
			TxCount: networkStats.TxBytes,
		}
	}

	return nil
}
```

 Also in the `main.go` file we can update accordingly.

```go
...
for {
	select {
	case <-ticker.C:

		fmt.Print("\033[H\033[2J") // Clear the shell

		if err := monitor.ReadNetworkStats(containers); err != nil {
			log.Printf("error reading network stats: %v", err)
			continue
		}

		for _, container := range containers {
			container.PrintNetworkStats()
		}
...
```

Running the program again is now much clearer

```shell
2026/12/06 19:20:01 [openfoam_api] RX: 0 B | TX: 0 B
2026/12/06 19:20:01 [openfoam_worker] RX: 0 B | TX: 0 B
2026/12/06 19:20:01 [openfoam_redis] RX: 15039 B | TX: 15039 B
```

## Extract the traces

Since the `BPF_MAP_TYPE_RINGBUF` is still a BPF map we will declare it the same way inside our `monitor.bpf.c` except we will define a fixed size, so in case of "too many" events or if on the Go side the reader can't keep up, the new incoming events are dropped until space frees up. From the official [example](https://github.com/anakryiko/bpf-ringbuf-examples/blob/main/src/ringbuf-output.bpf.c) we can create this 

```c
struct file_event{
    __u64 cgroup_id;
    __u32 pid;
    __u8 command[16]; 
    __u8 filename[256];
};

struct {
	__uint(type, BPF_MAP_TYPE_RINGBUF);
	__uint(max_entries, 256 * 1024);
} file_events SEC(".maps");
```

Unlike the `BPF_MAP_TYPE_HASH` we can't define a value or key... so there isn't here a way to explicitly define a relation between the map and the `file_event` struct. But `bpf2go` will generate the binding for it when we use it. Now we can implement our program for the events `tp/syscalls/sys_enter_openat`. The logic is quite the same for the filtering process, except the cgroup identifier can be retrieved directly with the helper `bpf_get_current_cgroup_id()`

```c
SEC("tp/syscalls/sys_enter_openat")
int handle_openat(struct trace_event_raw_sys_enter *ctx){

    __u64 cgroup_id = bpf_get_current_cgroup_id();

    if (bpf_map_lookup_elem(&tracked_cgroups, &cgroup_id) == NULL) {
        return 0;
    }

    bpf_printk("File opened in cgroup %llu", cgroup_id);

    return 0;
 }
```

Note that we now return `0` instead of `1`. Unlike `cgroup_skb` that understands `1` to **PASS** and `0` to **DROP**, here the kernel expects `0`, any other value may be rejected. 

On the Go side `monitor.go` it's pretty much the same as our first example in the last article. First we will add a new tracepoint link inside our struct and in its close method

```go
type Monitor struct {
	objs       BpfObjects
	ingress    link.Link
	egress     link.Link
	tracepoint link.Link // New link
}

func (m *Monitor) Close() error {
	return errors.Join(
		m.tracepoint.Close(),
		m.ingress.Close(),
		m.egress.Close(),
		m.objs.Close(),
	)
}
```

Then load the newly created eBPF program with `link.Tracepoint` on the specific event `sys_enter_openat`

```go
func NewMonitor(cgroupPath string) (*Monitor, error) {

    ...

	tracepoint, err := link.Tracepoint("syscalls", "sys_enter_openat", objs.HandleOpenat, nil)

	if err != nil {
		return nil, fmt.Errorf("failed to attach tracepoint syscalls: %v", err)
	}

	return &Monitor{
		objs:       objs,
		ingress:    ingress,
		egress:     egress,
		tracepoint: tracepoint,
	}, nil
}
```

Finally, if we run our program and run an `ls` or `cat` command inside a container we now have unreadable output !

```shell
➜  ~ sudo cat /sys/kernel/debug/tracing/trace_pipe
cat-1478324 [010] ...11 755816.022283: bpf_trace_printk: File opened in cgroup 15331
cat-1478324 [010] ...11 755816.022569: bpf_trace_printk: File opened in cgroup 15331
ls-1478370 [010] ...11 755822.051613: bpf_trace_printk: File opened in cgroup 15331
ls-1478370 [010] ...11 755822.051714: bpf_trace_printk: File opened in cgroup 15331
```

 We can now focus on filling the `BPF_MAP_TYPE_RINGBUF`. Using the [example](https://github.com/saultab/arp-monitor-ebpf-xdp/blob/main/ringbuf-reserve-submit.bpf.c) we can use the same pattern ([zero-copy](https://en.wikipedia.org/wiki/Zero-copy) with `bpf_ringbuf_reserve`) to prevent using too much memory and creating intermediate variables. The **stack** of a BPF program is limited to 512 bytes, for instance if we had initialized our struct beforehand we would have wasted around 284 bytes (`8 + 4 + 16 + 256`), more than half of our stack...
 
 ```c
 SEC("tp/syscalls/sys_enter_openat")
int handle_openat(struct trace_event_raw_sys_enter *ctx){

	...
	
	// zero-copy instead of using bpf_ringbuf_output
    struct file_event *event = bpf_ringbuf_reserve(&file_events, sizeof(struct file_event), 0);

    if (!event) {
        return 0;
    }

	// current cgroup
    event->cgroup_id = cgroup_id;
    
    // current PID
    event->pid = bpf_get_current_pid_tgid() >> 32;
    
    // current command
    bpf_get_current_comm(&event->command, sizeof(event->command));
    
    // current file
    bpf_probe_read_user_str(&event->filename, sizeof(event->filename), (const char *)ctx->args[1]);

	// as the name implies ... submit the ringbuf
    bpf_ringbuf_submit(event, 0);

    return 0;
}
 ```

Now in order to use those events, on the Go side we must initialize a reader then add the same close mechanism as before inside our `monitor.go`

```go
type Monitor struct {
	...
	reader     *ringbuf.Reader
}

func (m *Monitor) Close() error {
	return errors.Join(
		m.reader.Close(),
		...
	)
}

func NewMonitor(cgroupPath string) (*Monitor, error) {

	...

	reader, err := ringbuf.NewReader(objs.FileEvents)

	if err != nil {
		return nil, fmt.Errorf("ringbuf reader creation error: %v", err)
	}

	return &Monitor{
		objs:       objs,
		ingress:    ingress,
		egress:     egress,
		tracepoint: tracepoint,
		reader:     reader,
	}, nil
}
```

Then we can create a new method for our Monitor for us to consume the data present in the RingBuf.

```go
func (m *Monitor) ReadFileEvents(containers map[uint64]*docker.Container) error {

	var fileEvents = BpfFileEvent{} // The issue
	
	...
```

With the autocompletion I only had `BpfMapFileEvent` not `BpfFileEvent`... So it was complicated to understand why at first. I thought we could maybe specify something in the bpf2go command ?

```shell
Options:
  ...
  -target string
        clang target(s) to compile for (comma separated) (default "bpfel,bpfeb")
  -type Name
        Name of a type to generate a Go declaration for, may be repeated
```

Indeed we can add a type in order for it to be generated, so here is the updated `gen.go` 

```go
package probe

//go:generate go tool bpf2go -no-strip -tags linux -type file_event Bpf ../../bpf/monitor.bpf.c -- -I../../bpf/headers -Wno-missing-declarations
```

But now I get another error when I try to compile everything

```shell
➜  make run                                 
go generate ./...
Error: collect C types: looking up type file_event: not found
internal/probe/gen.go:3: running "go": exit status 1
make: *** [Makefile:4: generate] Error 1
```

But after looking at many examples online and on the `cilium/ebpf` issues, I saw that there is a directive `__attribute__((unused))` that can be used to mark things as unused but still "used" so the compiler does not discard them in the compilation process

```c
struct file_event {
    __u64 cgroup_id;
    __u32 pid;
    __u8 command[16]; 
    __u8 filename[256];
};

const struct file_event *unused_file_event __attribute__((unused));
```

Now we finally have our `BpfFileEvent{}` struct available in the autocompletion and looking at the generated definitions, it's what we need. 

```go
type BpfFileEvent struct {
	_        structs.HostLayout
	CgroupId uint64
	Pid      uint32
	Command  int8
	Filename int8
	_        [2]byte
}
```

```go
func (m *Monitor) ReadFileEvents(containers map[uint64]*docker.Container) error {

	var fileEvents = BpfFileEvent{}

	for {
		record, err := m.reader.Read()

		if err != nil {
			log.Printf("reading from ringbuf: %v", err)
			continue
		}

		if err := binary.Read(bytes.NewReader(record.RawSample), binary.LittleEndian, &fileEvents); err != nil {
			log.Printf("parsing event: %v", err)
			continue
		}

		comm := unix.ByteSliceToString(fileEvents.Command[:])
		filename := unix.ByteSliceToString(fileEvents.Filename[:])

		if c, ok := containers[fileEvents.CgroupId]; ok {
			log.Printf("[%s] (%s:%d) opened %s", c.Name, comm, fileEvents.Pid, filename)
		}
	}
}
```

The part with the binary read and the byte slice comes from this [example](https://github.com/cilium/ebpf/blob/main/examples/ringbuffer/main.go#L85-L91) but I'll try to explain it.

`record.RawSample` is simply a byte slice `[]byte`  so when we call `m.reader.Read()` the reader gives us the *284 bytes* from our C struct without any knowledge of the structs in C or Go.
The `binary.Read` expects a clean stream `io.Reader` so in order to provide it we create a `bytes.NewReader` and specify the type of byte storage `LittleEndian` or `BigEndian` and the reference to our struct so it can recreate it.

In C when we define a string without a size variable elsewhere we have a fixed-size array of bytes like `uint8` or `uint64` full of null bytes `\0` or `0x00`. If we decoded those bytes and used them as is, for instance if the *command* was `redis-cli`, we would have a string with the remaining characters of the 256-byte string full of `NUL` ASCII characters. So first we transform our fixed-size `uint8` array into a slice with `[:]`  then `unix.ByteSliceToString` reads the string until it finds a NUL character and removes the rest.

Now inside the `main.go` we can call our reader inside a simple *goroutine* 

```go
...
stopper := make(chan os.Signal, 1)
signal.Notify(stopper, os.Interrupt, syscall.SIGTERM)

go monitor.ReadFileEvents(containers)

for {
...
```

Let's compile and launch. When I run an `ls` inside a container I see things but those disappear too quickly due to our console flush with `fmt.Print("\033[H\033[2J")`... `CTRL+C` and ...

```shell
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
...
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
2026/12/08 12:45:36 reading from ringbuf: %!w(*fmt.wrapError=&{ringbuffer: file already closed 0xbcf4a0})
```

The console is full of errors but those are not critical, it's just the reader that can't read something closed so we need to ignore this. Let's add a clause for it in the first error handler of `ReadFileEvents()`

```go
if err != nil {
	if errors.Is(err, ringbuf.ErrClosed) {
		return nil // Normal shutdown during monitor.Close()
	}
	log.Printf("reading from ringbuf: %v", err)
	continue
}
```

Let's `ping` again and `ls`  with `docker exec openfoam_redis redis-cli ping` and `docker exec openfoam_api ls`

```shell
➜ make run
go generate ./...
go build -o bin/ebpf-docker-monitor ./cmd/ebpf-docker-monitor
sudo ./bin/ebpf-docker-monitor
2026/12/08 15:47:24 [openfoam_worker] RX: 0 B | TX: 0 B
2026/12/08 15:47:24 [openfoam_redis] RX: 0 B | TX: 0 B
2026/12/08 15:47:24 [openfoam_api] RX: 0 B | TX: 0 B
2026/12/08 15:47:25 [openfoam_redis] (6:1726214) opened /etc/ld.so.cache
2026/12/08 15:47:25 [openfoam_redis] (6:1726214) opened /lib64/libresolv.so.2
2026/12/08 15:47:25 [openfoam_redis] (6:1726214) opened /lib64/libseccomp.so.2
2026/12/08 15:47:25 [openfoam_redis] (6:1726214) opened /lib64/libc.so.6
2026/12/08 15:47:25 [openfoam_redis] (6:1726214) opened /proc/self/oom_score_adj
2026/12/08 15:47:25 [openfoam_redis] (runc:[1:CHILD]:1726215) opened /proc/1423942/ns/ipc
2026/12/08 15:47:25 [openfoam_redis] (runc:[1:CHILD]:1726215) opened /proc/1423942/ns/uts
2026/12/08 15:47:25 [openfoam_redis] (runc:[1:CHILD]:1726215) opened /proc/1423942/ns/net
...
2026/12/08 15:47:25 [openfoam_redis] (runc:[2:INIT]:1726216) opened 5
2026/12/08 15:47:25 [openfoam_worker] RX: 0 B | TX: 0 B
2026/12/08 15:47:25 [openfoam_redis] RX: 557 B | TX: 557 B
2026/12/08 15:47:25 [openfoam_api] RX: 0 B | TX: 0 B
2026/12/08 15:47:26 [openfoam_worker] RX: 0 B | TX: 0 B
2026/12/08 15:47:26 [openfoam_redis] RX: 557 B | TX: 557 B
2026/12/08 15:47:26 [openfoam_api] RX: 0 B | TX: 0 B
2026/12/08 15:47:27 [openfoam_api] (6:1726258) opened /etc/ld.so.cache
2026/12/08 15:47:27 [openfoam_api] (6:1726258) opened /lib64/libresolv.so.2
2026/12/08 15:47:27 [openfoam_api] (6:1726258) opened /lib64/libseccomp.so.2
2026/12/08 15:47:27 [openfoam_api] (6:1726258) opened /lib64/libc.so.6
2026/12/08 15:47:27 [openfoam_api] (6:1726258) opened /proc/self/oom_score_adj
2026/12/08 15:47:27 [openfoam_api] (runc:[1:CHILD]:1726259) opened /proc/6449/ns/ipc
2026/12/08 15:47:27 [openfoam_api] (runc:[1:CHILD]:1726259) opened /proc/6449/ns/uts
2026/12/08 15:47:27 [openfoam_api] (runc:[1:CHILD]:1726259) opened /proc/6449/ns/net
...
2026/12/08 15:47:27 [openfoam_api] (ls:1726260) opened /usr/lib/locale/C.utf8/LC_CTYPE
2026/12/08 15:47:27 [openfoam_api] (ls:1726260) opened .
2026/12/08 15:47:27 [openfoam_worker] RX: 0 B | TX: 0 B
2026/12/08 15:47:27 [openfoam_redis] RX: 557 B | TX: 557 B
..
2026/12/08 15:47:29 [openfoam_redis] RX: 557 B | TX: 557 B
2026/12/08 15:47:29 [openfoam_api] RX: 0 B | TX: 0 B
^C
2026/12/08 15:47:29 Shutting down gracefully...
```

Great we now have "observability" from our containers, we can see `redis` spawning subprocesses to respond with PONG and `ls` using LC_* files for formatting the output. 

Now what ? 
## Friendship ended with Printf. Grafana is new best friend

Out of the scope of this article so I'll not publish on it (you'll have to dig inside the code ha ha) but you will have a screenshot. For it to be more relevant, I've spun up an app that can generate a lot of network traffic and file ops.

![image-1.png](./attachments/image-1.png)

I rewrote the main in order to periodically sync the containers' tracked cgroups, added a webserver to serve a Prometheus endpoint, then containerized our app and made a compose file with a Prometheus and Grafana server provisioned with a dashboard.
## Next steps in observability

By knowing where a packet comes from and where it's headed to, we can create a dynamic container relationship graph showing how traffic flows between services. In another article we will create this dynamic visualizer and try to implement it on a Docker Swarm cluster !

You can find the full code of this project on my GitHub : https://github.com/dayio/ebpf-docker-monitor




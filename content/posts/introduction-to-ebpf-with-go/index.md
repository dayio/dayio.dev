+++
date = '2026-12-01T11:11:46+02:00'
title = 'Introduction to eBPF with Go'
description = 'Learn how to load and attach an eBPF program using Go to monitor Linux kernel events.'
tags = ['ebpf', 'go', 'linux']
+++

## Introduction

The Linux kernel is awesome! It's extensive, light, modular, and compatible with almost all CPU architectures. Used by millions of computers, servers, or embedded devices like smartphones, SoCs, and even some SFP ONU/ONT GPON modules have a Linux kernel running inside.

Most of its security is provided by the separation of **User Space** and **Kernel Space**, preventing unsafe programs from accessing hardware or other processes. Since most of the programs you use run in **User Space**, if you want to monitor a network interface to count, filter, or redirect packets, you'll have to rely a lot on system calls or high-level APIs. That is not efficient and will eat up a lot of needed resources for your main applications. For instance, classic `tcpdump` had to copy all packets from **Kernel Space** to **User Space** just to inspect them, wasting a lot of CPU resources.

You could write a kernel module or even fork and compile your own kernel. It's not the most practical solution, and definitely not the safest (one small bug and you crash the whole OS). You might also try to submit your code directly into the Linux kernel, but bear in mind that the other half of its security is provided by the community. You can't just merge whatever you want because people need to read and validate your changes, and you might get into an argument with Mr. Torvalds if you push it a little too far ha ha.

Gladly for us, we have a much better solution. Named **BPF** (**B**erkeley **P**acket **F**ilter) and created in 1992, it's a raw data-link interface that can be bound to any network interface. Using filters, we only capture what is interesting to us, preventing the overhead of copying every single packet to our program. BPF programs run in the kernel under safety restrictions that reduce the risk of crashes, although kernel bugs can still cause them.

Now **eBPF** (**E**xtended **B**erkeley **P**acket **F**ilter), created in 2014, adds a ton of new usages, not just limited to network packets. It basically turns the Linux kernel into a programmable engine. We can attach programs to almost any event in the OS like a file being opened, a program starting, a disk read, or a network connection opening (all checked by an in-kernel verifier before running so it stays safe).

Today, tools like Cilium use eBPF to route container traffic in Kubernetes as fast as possible, bypassing traditional `iptables` lookup tables that end up saturating once you scale up your containers. At the kernel level, we don't hit those bottlenecks. Tools like Falco also watch system calls in real time to catch weird behaviors and instantly alert you if a program tries to read `/etc/shadow`. Finally, observability at scale can be done with tools like Grafana Beyla.

![image.png](./attachments/image.png)

[source: ebpf.io](https://ebpf.io/what-is-ebpf)

Now that we get the big picture, let's see how to pull some data straight from the kernel.

## Where do we begin ?

A BPF application can have one or more BPF programs, BPF maps (key-value stores), and global variables (single value stores). Global variables are shared between all programs, which allows us to write complex logic that can handle almost any use case.

Before jumping into Go, let's start with a basic C example using `libbpf`. We will take [minimal.bpf.c](https://github.com/libbpf/libbpf-bootstrap/blob/master/examples/c/minimal.bpf.c) from the `libbpf-bootstrap` repository so we have a clean, common base.

```c
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>

char LICENSE[] SEC("license") = "Dual BSD/GPL";

int my_pid = 0;

SEC("tp/syscalls/sys_enter_write")
int handle_tp(void *ctx)
{
	int pid = bpf_get_current_pid_tgid() >> 32;

	if (pid != my_pid)
		return 0;

	bpf_printk("BPF triggered from PID %d.\n", pid);

	return 0;
}
```

We will cut this code into understandable chunks.

```c
#include <linux/bpf.h>
#include <bpf/bpf_helpers.h>
```

First, the imports. `<linux/bpf.h>` gives us the core BPF definitions, enums, and structs provided by the kernel. Later on, we will replace this with `vmlinux.h`, which is a really long auto-generated file containing all the kernel's internal types. `bpf_helpers.h` provides the helper functions and macros from the `libbpf` library.

```c
char LICENSE[] SEC("license") = "Dual BSD/GPL";
```

The `LICENSE` line isn't just legal boilerplate, the Linux kernel actually checks it. Some kernel helpers (like `bpf_printk` below) are restricted to GPL compatible programs, so without it, the verifier will simply refuse to load our code... Also this is the list of [compatible licenses](https://github.com/torvalds/linux/blob/master/include/linux/license.h)

```c
int my_pid = 0;
```

As simple as it may seem, it's our bridge with **User Space**. It's a global variable. Later on, we will use more advanced data structures like eBPF maps.

```c
SEC("tp/syscalls/sys_enter_write")
int handle_tp(void *ctx)
```

The `handle_tp()` function will be executed right before each `sys_enter_write` system call. `SEC()` is a macro that puts our function into a specific **ELF** (Executable and Linkable Format) section. Since there isn't a strict standard for defining program types in C, loaders like `libbpf` read these section names (formatted with `/` like a path) to figure out the program type and which hook to attach it to (you can find the full list of hooks [here](https://docs.ebpf.io/linux/program-type/)).

In `tp/syscalls/sys_enter_write`, the first part `tp` stands for `BPF_PROG_TYPE_TRACEPOINT`, and as the documentation suggests, the format is `tp/<category>/<name>`. So every time a program calls `write()`, the `sys_enter_write` event fires and our `handle_tp()` function gets called.

```c
int pid = bpf_get_current_pid_tgid() >> 32;

if (pid != my_pid)
	return 0;

bpf_printk("BPF triggered from PID %d.\n", pid);

return 0;
```

Now, to get the PID, we call `bpf_get_current_pid_tgid()`. This helper returns a 64-bit unsigned integer packing two values:
- The **upper 32 bits** hold the TGID (Thread Group ID), which is what **User Space** calls the PID of the main process.
- The **lower 32 bits** hold the kernel PID, which is actually the **User Space** TID (Thread ID) of that specific thread.

To discard the thread ID and keep only the process PID, we just shift the value 32 bits to the right (`>> 32`).

Finally, if it matches `my_pid`, we log a message using `bpf_printk()`, which is a convenience macro around the `bpf_trace_printk()` helper (basically the BPF equivalent of `printf()`). Instead of printing to your terminal, this writes straight into `/sys/kernel/debug/tracing/trace_pipe`.

This is the Go program that is responsible for loading and injecting the eBPF program.

```go
package main

import (
	"log"
	"os"
	"os/signal"
	"syscall"

	"github.com/cilium/ebpf/link"
	"github.com/cilium/ebpf/rlimit"

	"ebpf-intro/internal/probe"
)

func main() {
	// Remove memlock limit for kernels < 5.11
	if err := rlimit.RemoveMemlock(); err != nil {
		log.Fatalf("Failed to remove memlock: %v", err)
	}

	// 1. Load embedded BPF spec
	spec, err := probe.LoadBpf()
	if err != nil {
		log.Fatalf("Failed to load BPF spec: %v", err)
	}

	// 2. Global variables configuration
	if err := spec.Variables["my_pid"].Set(int32(os.Getpid())); err != nil {
		log.Fatalf("Failed to set my_pid: %v", err)
	}

	// 3. Load eBPF objects into the kernel
	var objs probe.BpfObjects
	if err := spec.LoadAndAssign(&objs, nil); err != nil {
		log.Fatalf("Failed to load and assign BPF objects: %v", err)
	}
	defer objs.Close()

	// 4. Hook to the sys_enter_write tracepoint
	tp, err := link.Tracepoint("syscalls", "sys_enter_write", objs.HandleTp, nil)
	if err != nil {
		log.Fatalf("Failed to attach tracepoint: %v", err)
	}
	defer tp.Close()

	log.Printf("eBPF monitoring active (filtered PID: %d). Waiting for events (Ctrl+C to quit)...", os.Getpid())

	stopper := make(chan os.Signal, 1)
	signal.Notify(stopper, os.Interrupt, syscall.SIGTERM)
	<-stopper

	log.Println("Shutting down gracefully...")
}
```

To connect the eBPF C code and our Go client without manually juggling compiled object files, we use `bpf2go` (from the `cilium/ebpf` library). In the `internal/probe` folder, we have a small `gen.go` file with a single `go:generate` directive. We could also put this directive in our `main.go` and keep the generated files right next to it, but I don't like having a mess, even in an example.


```go
package probe

//go:generate go tool bpf2go -no-strip -tags linux Bpf ../../bpf/minimal.bpf.c -- -I../../bpf/headers -Wno-missing-declarations
```

When we run `go generate` we have `bpf2go` invoking `clang` in order to compile our `minimal.bpf.c` into eBPF bytecode `.o` and at the same time, generating the Go bindings like :
- `bpf_bpfel.go` _el_ suffix is for *Little-Endian*
- `bpf_bpfeb.go` _eb_ suffix is for *Big-Endian*

In short, *Little-Endian* targets architectures such as *x86_64* and most *arm64* systems. *Big-Endian* is used by architectures such as IBM System/z *s390x*, while PowerPC and MIPS can use either byte order depending on the system. We could exclude targets we don't need at build time, but meh.

Just so those relative paths (`../../bpf/...`) make sense, here is our project layout (not everything is shown, just the main pieces for reference)

```shell
├── bpf/                    # eBPF source code written in C
│   ├── headers/            # C headers for CO-RE (Compile Once - Run Everywhere)
│   │   ├── vmlinux.h       # Kernel types definition for portability
│   │   └── bpf/            # Helper headers (libbpf/ebpf)
│   └── minimal.bpf.c       # Our example from above
├── cmd/                    # 
│   └── ebpf-intro/       # 
│       └── main.go         # Our entry point
└── internal/               # 
    └── probe/              # Logic for interacting with the eBPF probe
        ├── gen.go          # 'go generate' directives for bpf2go
        └── bpf_bpf*.go     # Generated files (glue code + embedded bytecode)
```

Now let's generate, build, and run it via our `Makefile` (using `sudo`, since loading eBPF programs into the kernel requires elevated privileges)

```shell
➜  ebpf-intro git:(master) ✗ make run
go generate ./...
go build -o bin/ebpf-intro ./cmd/ebpf-intro
sudo ./bin/ebpf-intro

2026/11/29 16:49:02 eBPF monitoring active (filtered PID: 246610). Waiting for events (Ctrl+C to quit)...
^C2026/11/29 16:49:13 Shutting down gracefully...
```

And in another terminal, if we watch the kernel's `trace_pipe`:

```shell
➜  ~ sudo cat /sys/kernel/debug/tracing/trace_pipe
         <...>-246610  [006] ...11 231438.382956: bpf_trace_printk: BPF triggered from PID 246610.
    ebpf-intro-246610  [006] ...11 231439.287158: bpf_trace_printk: BPF triggered from PID 246610.
```

Wait, we didn't write a loop like the original C example, so why did it trigger ?
Go's `log.Printf()` writes to `stderr` under the hood, firing a `write()` *syscall* right after our tracepoint is attached (and hitting Ctrl+C will trigger it one more time when it prints `"Shutting down gracefully..."`).

You can find the full source code for this example [here, on GitHub](https://github.com/dayio/ebpf-intro).

Now that we have a working Go + eBPF setup, in the [next article](https://dayio.dev/posts/ebpf-docker-monitor/) we will build something actually useful.

Monitoring Docker containers network traffic and file access at the kernel level.

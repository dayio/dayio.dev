+++
date = '2026-10-07T14:55:06+02:00'
title = 'Docker Swarm cloud config'
description = 'Stories and provisioning Docker Swarm nodes with cloud-init on Ubuntu.'
tags = ['docker', 'devops', 'swarm']
+++

A long time ago, I used to copy and paste scripts from my GitHub Gists to automate tasks, provision instances, install software, and create DC/OS or Galera clusters. Here are a few examples from more than ten years ago:

- [MySQL backup](https://gist.github.com/dayio/3e1bae84f407e0ae86a9)
- [Firewall configuration with iptables](https://gist.github.com/dayio/f3f6a3f7f506b5c92482)
- [Laravel server provisioning](https://gist.github.com/dayio/d628cb47c6af6845b8d0b7f4d15ee4fe)
- [Galera cluster provisioning](https://gist.github.com/dayio/24c57323720dc0c5b372c9b409b6bb57)

At the same time, I was also using [cloud-config files](https://gist.github.com/dayio/44df3fec702707bd5d852905adcadbf7) to initialize an etcd cluster for a Rancher deployment I managed, here is an example:
```yaml
#cloud-config

hostname: "etcd2"

ssh_authorized_keys:
  - "ssh-rsa ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQCts9BMhnE0p7VPpID7A8n2MgDnD2DKHWqnA+qPtPYaCgTMRe+K8THM+JnkOxSYt6uznAkoWarMUxcCewUpiUhnHRajYX1y5MPBx9LlvqtTBV0OqMcsU0owdSNK7GI3il/sSusReECUqAmSy9W8b7CZLvtC6btVcfqmuo8X01xjuK0LRJ0z3hOaVfwj2eEgJNeYXGxIc4b9jCyxgHGbHNvALTwTpBaDwWH/suEPP8Kk8R+w9nr1Qz806yw+Qi8LGJOCpAcyhRmkIDuaFNxmMHRML63AUHK6a40RLmZjjpSQgYLJOo7qiRjX/i+7y3qLULPfjuk3eCd+iGl3YM+T3O5d root@Rancher-router.irisit.local"

coreos:
  etcd2:
    # generate a new token for each unique cluster from https://discovery.etcd.io/new?size=3
    # specify the initial size of your cluster with ?size=X
    discovery: "https://discovery.etcd.io/2d7d18dc3963a419b2fdc2570a1648cc"
    # multi-region and multi-cloud deployments need to use $public_ipv4
    advertise-client-urls: http://10.33.0.207:2379
    initial-advertise-peer-urls: http://10.33.0.207:2380
    # listen on both the official ports and the legacy ports
    # legacy ports can be omitted if your application doesn't depend on them
    listen-client-urls: http://0.0.0.0:2379,http://0.0.0.0:4001
    listen-peer-urls: http://10.33.0.207:2380
  fleet:
    metadata: "role=services,cabinet=two"

  units:
      - name: etcd2.service
        command: start
      - name: fleet.service
        command: start
      - name: 00-eth0.network
        runtime: true
        content:  |
          [Match]
          Name=eth0

          [Network]
          Gateway=10.33.0.10
          Address=10.33.0.207/24
          DNS=10.33.0.100
```

I got into container orchestration early and implemented or tested:
- Mesos
- DC/OS (Mesos, but easier to use)
- Marathon (an application orchestrator for Mesos and DC/OS)
- Rancher
- Kubernetes 1.5
- Early Docker Swarm

I built working CI/CD pipelines with Jenkins for those environments. It was a lot of work, but it was fun at the time.

Today, we have great tools and developer-friendly cloud providers like Scaleway. I no longer need to set everything up from scratch. When Docker Swarm is enough for most of us, a cloud-config file makes provisioning its nodes quick and repeatable.

I wrote more about [why Docker Swarm is still my go-to](/posts/why-docker-swarm-is-still-my-go-to-in-2026/), so I won't repeat the whole story here ha ha.

My ideal KISS (**K**eep **I**t **S**imple and **S**ecure) infrastructure would be a cluster of instances behind a Public Gateway (PGW), with a Load Balancer in front connected to the instances over a Private Network, and shared File Storage available to the machines. This setup gives me plenty of room to grow, though shared storage and network capacity still need consideration. Adding an instance to the cluster takes about three minutes, including the time spent choosing its name. And that always takes time ([please click](https://www.commitstrip.com/en/2015/10/27/one-of-the-coders-hardest-problems/)).

What used to take hours can now take minutes, or even seconds with snapshots.

## Provisioning a Swarm node

Here is the cloud-config file I use as a starting point for most of my clusters. It targets Ubuntu, installs Docker, configures UFW, and uses `13031` as a custom SSH port. The Valkey setting is useful if you plan to run Valkey on the node.

Replace `10.0.0.0/24` with the trusted private network used by your Swarm nodes before using this example. Ensure your cloud provider's firewall also permits the required traffic between nodes, but never exposes the Swarm ports to untrusted networks. Allow SSH only from trusted sources where possible.

Depending on your Ubuntu image, SSH may use socket activation or another configuration file may take precedence. Check the effective SSH configuration and test access on the new port before closing your existing session; restarting `ssh` alone may not change the listening port on every image.

```yaml
#cloud-config

# 1. System Update
package_update: true
package_upgrade: true

# 2. Packages Installation
packages:
  - ca-certificates
  - curl
  - gnupg
  - ufw

# 3. SSH Configuration (Port 13031) & Kernel Sysctl
write_files:
  - path: /etc/ssh/sshd_config.d/99-custom-port.conf
    permissions: '0644'
    content: |
      Port 13031
  - path: /etc/sysctl.d/99-valkey.conf
    permissions: '0644'
    content: |
      vm.overcommit_memory = 1

# 4. Execution Commands
runcmd:
  # --- OFFICIAL DOCKER INSTALLATION ---
  - install -m 0755 -d /etc/apt/keyrings
  - curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
  - chmod a+r /etc/apt/keyrings/docker.gpg
  - echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null
  - apt-get update
  - apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

  # --- FIREWALL CONFIGURATION (UFW) ---
  # IMPORTANT: Open the NEW SSH port (13031) before enabling the firewall
  - ufw allow 13031/tcp comment 'SSH Custom Port'

  # Web Ports (Traefik)
  - ufw allow 80/tcp    comment 'HTTP Traefik'
  - ufw allow 443/tcp   comment 'HTTPS Traefik'

  # Docker Swarm Ports (Cluster Internal)
  - ufw allow from 10.0.0.0/24 to any port 2377 proto tcp comment 'Swarm Manager'
  - ufw allow from 10.0.0.0/24 to any port 7946 proto tcp comment 'Swarm Node Comm TCP'
  - ufw allow from 10.0.0.0/24 to any port 7946 proto udp comment 'Swarm Node Comm UDP'
  - ufw allow from 10.0.0.0/24 to any port 4789 proto udp comment 'Swarm Overlay Network'

  # Firewall Activation
  - ufw --force enable

  # --- APPLY SSH & SYSCTL CONFIG ---
  # Apply sysctl parameters
  - sysctl --system

  # Restart SSH service to apply port 13031
  - systemctl restart ssh

  # --- START DOCKER ---
  - systemctl enable docker
  - systemctl start docker

final_message: "Server ready. SSH listening on port 13031. Docker installed."
```

Docker's published container ports can bypass UFW rules, so don't rely on UFW alone to protect published services. Review which ports you publish and use a provider-level firewall where appropriate. If you use encrypted overlay networks, additional network rules are needed for IP protocol 50 (ESP).

## Conclusion

This configuration prepares each node, but it does not create the Swarm. You still need to initialize a manager and join the other nodes. It's a starting point, not a complete security policy, so adapt the network rules and SSH setup to your environment and verify them before deploying workloads. 

For me, it turns a repetitive setup into a small, reusable file and leaves more time for the applications themselves. I'll share how to build a fully functional, production-grade Swarm cluster in a future post!

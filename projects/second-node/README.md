# Second Node: Laptop Server

Turning an old HP EliteBook 840 G3 into a second always-on server (`drainlab-node`), so my mini PC can focus on running the modded Minecraft server.

**Status:** In progress. The node runs Rocky Linux with the lid closed, is reachable over Tailscale, and runs Pi-hole in Docker. See the [build log](build-log.md).

## Goals

- Move the small always-on services (Pi-hole and the dashboard) off the mini PC
- Keep DNS and monitoring running even when the Minecraft server crashes or restarts
- Connect both machines through my 8-port switch
- Make the setup repeatable, so adding a third machine is easy

## Hardware

| Part | Detail |
|---|---|
| Laptop | HP EliteBook 840 G3 |
| CPU | Intel Core i5-6300U (2 cores, 4 threads) |
| RAM | 16 GB, upgraded from 8 GB |
| Storage | 256 GB SSD |
| Network | Built-in Ethernet, wired |

## Design decisions

| Area | Decision | Why |
|---|---|---|
| Operating system | Rocky Linux 10, Minimal install | Same OS as my first server, so commands, firewall rules and notes carry over |
| Considered instead | Ubuntu Server, Proxmox | Ubuntu means learning a second package manager; Proxmox is a tight fit on a 2-core CPU |
| How the machines work together | Two separate Docker hosts | Simple to run and fix. Kubernetes is a later project |
| Accounts | Root disabled, my own user with `sudo` | Normal permissions by default, admin rights only when a command needs them |

## Plan

| Step | Status |
|---|---|
| Install Rocky Linux and get on the network | Done |
| Run with the lid closed | Done |
| Tailscale and Docker | Done |
| Move Pi-hole, testing it before turning off the old one | In progress |
| Move the dashboard and have it watch both machines | Planned |
| Automate the setup with Ansible | Planned |
| Add a third machine | Planned |

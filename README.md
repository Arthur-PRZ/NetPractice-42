# 🌐 NetPractice

A 42 project focused on **networking fundamentals** and **subnetting**.

---

## Introduction

NetPractice is a practical exercise to understand how **TCP/IP networks** work.  
Through 10 levels, you configure networks by assigning correct IP addresses, subnet masks and routes to make all devices communicate with each other.

There is no code to write — the challenge is purely about **understanding and applying networking concepts**.

### Key Concepts

- **IP Address** — unique identifier for a device on a network (e.g. `192.168.1.1`)
- **Subnet Mask** — defines which part of the IP is the network and which is the host (e.g. `255.255.255.0` = `/24`)
- **CIDR Notation** — compact way to write a subnet mask (e.g. `/24`, `/28`)
- **Routing** — how packets are forwarded from one network to another
- **Gateway** — the device that connects a local network to another network or the internet
- **Subnetting** — dividing a network into smaller sub-networks
- **Switch** — connects multiple devices within the same network
- **Router** — connects multiple networks together and routes traffic between them

---

## Subnetting Cheatsheet

| CIDR | Subnet Mask | Hosts available |
|---|---|---|
| `/24` | `255.255.255.0` | 254 |
| `/25` | `255.255.255.128` | 126 |
| `/26` | `255.255.255.192` | 62 |
| `/27` | `255.255.255.224` | 30 |
| `/28` | `255.255.255.240` | 14 |
| `/29` | `255.255.255.248` | 6 |
| `/30` | `255.255.255.252` | 2 |

---

## Levels Overview

| Level | Topics covered |
|---|---|
| `01` | Basic IP configuration |
| `02` | Subnet masks |
| `03` | Switches |
| `04` | Routers |
| `05` | Routing between networks |
| `06` | Internet routing |
| `07` | Subnetting |
| `08` | Multiple routers |
| `09` | Complex topology |
| `10` | Full network configuration |

---

## Author

Made by [Arthur-PRZ](https://github.com/Arthur-PRZ)

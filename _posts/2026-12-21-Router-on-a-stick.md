---
layout: post
title: "Router-on-a-Stick: One Cable, Many Networks"
date: 2026-12-21
---

When I started learning inter-VLAN routing, the term "router-on-a-stick"
sounded more complicated than the idea actually is. Here's the plain-language
version first, then the configuration.

## The idea, before the jargon

Imagine an office building with separate departments on separate floors —
Sales, Engineering, Accounting. You want them kept apart for security, but
occasionally they need to talk to each other. The problem: you've only run
*one* network cable from the router to the switch, and you need that one cable
to serve every floor.

Router-on-a-stick solves this by splitting that single physical connection into
several *virtual* ones — one per department.

## Topology
![Topology in Packet Tracer](/photos/Topology-Screenshot.png)

## Address Table

| Device | VLAN | IP Address | Subnet Mask | Gateway |
|---|---:|---|---|---|
| PC0 | 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Laptop0 | 10 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| Server0 | 20 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |

## Naming the pieces

- **VLAN** — a logical "floor." Keeps each department's traffic separate even
  though they share the same physical switch.
- **Trunk link** — the one cable, carrying traffic for *all* the floors at once,
  with a tag on each frame saying which VLAN it belongs to.
- **Subinterface** — a virtual interface on the router (like `g0/0.10`). One per
  VLAN, each holding the default gateway for that network. The physical port
  itself gets no IP address — just `no shutdown`.

The tag is the glue. "802.1Q" — which sounds intimidating — just means the
agreed way of labeling each frame with its VLAN number so both ends know which
floor it came from.

## The configuration

On the switch, the port facing the router becomes a trunk:

![Topology in Packet Tracer](/photos/Switch-commands.png)

On the router, one subinterface per VLAN, each tagging with 802.1Q:

    Router(config)# interface g0/0
    Router(config-if)# no shutdown
    Router(config)# interface g0/0.10
    Router(config-subif)# encapsulation dot1Q 10
    Router(config-subif)# ip address 192.168.10.1 255.255.255.0
    Router(config)# interface g0/0.20
    Router(config-subif)# encapsulation dot1Q 20
    Router(config-subif)# ip address 192.168.20.1 255.255.255.0

## Verification: Make sure it works

    Router# show ip route
    Router# show ip interface brief
    Switch# show interfaces trunk
    PC> ping 192.168.20.10


## Why it clicks

The mental model that made it stick for me: the trunk is a highway with lanes
(the VLANs), 802.1Q paints the lane markings, and each subinterface is the
router's on-ramp for one specific lane. One physical road, many lanes, one
router directing traffic between them.

*Next up: locking down the back door with SSH.*

Right now anyone who can reach these devices can configure them — so the next post tightens that up with SSH, swapping insecure Telnet for an encrypted login on both the switch and the router.

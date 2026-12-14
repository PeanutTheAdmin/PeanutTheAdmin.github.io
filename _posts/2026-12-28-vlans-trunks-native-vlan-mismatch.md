---
title: "VLANs, trunks, and the native VLAN mismatch that bites everyone"
date: 2026-12-28 06:00:00 -0600
categories: [Networking, Switching]
tags: [vlans, 802-1q, trunking, native-vlan, cisco]
---

## What it is

A VLAN splits one physical switch into separate networks. Ports in VLAN 10 can talk to each other, ports in VLAN 20 can talk to each other, but VLAN 10 and VLAN 20 can't reach each other without a router or Layer 3 switch in between. Same hardware, separate broadcast domains.

There are two kinds of switch ports you'll work with:

- **Access port:** belongs to one VLAN. This is what you plug a PC, printer, or phone into. The device has no idea VLANs exist.
- **Trunk port:** carries many VLANs over one link. This is what connects switches to each other, or a switch to a router, firewall, or hypervisor.

A trunk keeps the VLANs straight with 802.1Q tagging. The switch adds a small tag to each frame that says which VLAN it belongs to, and the switch on the other end reads it and drops the frame into the right VLAN.

There's one exception. Each trunk has a **native VLAN**, and frames in that VLAN cross the link with no tag. When a switch receives an untagged frame on a trunk, it puts it in whatever its own native VLAN is. On Cisco gear that defaults to VLAN 1. Other vendors often call the same idea the PVID or the "untagged" VLAN.

That's where the mismatch comes from, and I'll get to it below.

## How you configure it

Here's an access port for a workstation in VLAN 10:

```cisco
interface GigabitEthernet1/0/5
 description Workstation
 switchport mode access
 switchport access vlan 10
```

And a trunk to another switch carrying VLANs 10, 20, and 30:

```cisco
interface GigabitEthernet1/0/24
 description Uplink to SW2
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30
```

What each trunk line does:

- `switchport mode trunk` makes it a trunk on purpose.
- `switchport nonegotiate` turns off DTP so the port isn't negotiating anything.
- `switchport trunk native vlan 999` moves the native VLAN off VLAN 1 to an unused VLAN.
- `switchport trunk allowed vlan 10,20,30` limits the trunk to the VLANs that link actually needs.

The other end needs the same native VLAN and allowed list. On switches that also support Cisco's older ISL trunking, like the Catalyst 3560 and 3750, you have to add `switchport trunk encapsulation dot1q` before `switchport mode trunk` will take. Switches that only do 802.1Q, like the 2960, don't have that command.

One trap worth knowing: when you add a VLAN to an existing trunk, use `add`.

```cisco
interface GigabitEthernet1/0/24
 switchport trunk allowed vlan add 40
```

Without `add`, `switchport trunk allowed vlan 40` replaces the whole list and the trunk now carries only VLAN 40.

To check your work, run this on both ends and compare:

```cisco
SW1# show interfaces trunk

Port        Mode             Encapsulation  Status        Native vlan
Gi1/0/24    on               802.1q         trunking      999

Port        Vlans allowed on trunk
Gi1/0/24    10,20,30
```

The real output has two more sections below this (VLANs allowed and active, and VLANs forwarding). The first two are the ones to compare.

## The native VLAN mismatch

A mismatch happens when the two ends of a trunk disagree on the native VLAN. Say SW1 uses native VLAN 10 and SW2 uses VLAN 1. SW1 sends VLAN 10 traffic untagged, and SW2 puts it in VLAN 1. You've just glued two VLANs together. Clients grab addresses from the wrong DHCP scope, things half work, and traffic ends up where it shouldn't.

<video src="/assets/images/vlan-trunk.mp4" autoplay loop muted playsinline style="width:100%; max-width:800px;"></video>

_A tagged frame crossing a trunk, then what happens when the two ends disagree on the native VLAN._

On Cisco-to-Cisco links running PVST+ or Rapid PVST+, spanning tree usually catches it first. PVST+ tags its BPDUs with the VLAN they came from, so the switch notices the mismatch, puts the port in a "PVID inconsistent" state, and blocks both VLANs on that link. They stop working across it instead of merging. With CDP running you'll also get a log message:

```text
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on GigabitEthernet1/0/24 (10), with SW2 GigabitEthernet1/0/24 (1).
```

Trunk to a firewall, hypervisor, or another vendor's switch, and you usually get no warning at all. The fix is the same either way: make the native VLAN match on both ends.

## What it solves and when to use it

VLANs let you separate traffic without buying separate switches. Put users, servers, voice, cameras, and management in their own VLANs, and you control what talks to what at the router or firewall instead of letting everything share one flat network. Broadcasts stay smaller, and a problem in one segment doesn't spill into the rest.

When to use which port type:

- **Access port** for anything that's a single device in a single VLAN.
- **Trunk port** for links that need to carry more than one VLAN: switch to switch, switch to router or firewall, or switch to a virtualization host.

And for every trunk, the short version:

- Set it as a trunk explicitly on both ends and turn off DTP.
- Use an unused VLAN as the native VLAN, and match it on both ends.
- Allow only the VLANs the link needs, and use `add` when changing the list.

Moving the native VLAN off VLAN 1 also closes off double-tagging VLAN hopping, an attack that only works when an attacker's access VLAN matches the trunk's native VLAN.

---
title: "STP, RSTP, and MST without the textbook headache"
date: 2027-02-08 06:00:00 -0600
categories: [Networking, Switching]
tags: [stp, rstp, mst, spanning-tree, portfast, bpdu-guard, cisco]
---

## What it is

Spanning tree stops Layer 2 loops. If two switches are connected by more than one path, a broadcast frame can circle between them forever, because Ethernet has no TTL to kill it. Spanning tree finds those extra paths and blocks them, leaving one loop-free path between any two points. If the active path fails, it unblocks a backup.

It does that by electing one switch as the **root bridge**. Every other switch works out its best path back to the root and blocks anything redundant. The switch with the lowest bridge ID wins, and the bridge ID is a priority value plus the switch's MAC address. Every Cisco switch ships with the same default priority (32768), so if you never touch it, the switch with the lowest MAC address becomes root. That's often the oldest switch on the network, wherever it happens to sit.

<video src="/assets/images/stp-failover.mp4" autoplay loop muted playsinline style="width:100%; max-width:800px;"></video>

_When the active uplink fails, the blocked port moves to forwarding and Host A's traffic takes the backup path._

There are three versions you'll run into:

- **STP (802.1D)**: the original. It works, but a port takes 30 to 50 seconds to start forwarding.
- **RSTP (802.1w)**: same idea, but switches negotiate directly instead of waiting on timers, so it usually converges in a second or two. On Cisco this runs per VLAN as **Rapid-PVST+**.
- **MST (802.1s)**: RSTP, but you group many VLANs into a few instances so the switch runs a handful of trees instead of one per VLAN.

Two features go with all of them at the edge of the network:

- **PortFast** tells the switch a port goes to an end device, so it starts forwarding right away instead of waiting.
- **BPDU Guard** shuts a PortFast port down if a switch is ever plugged into it.

## How you configure it

### Pick the mode

For most Cisco networks, Rapid-PVST+ is the one to use:

```text
spanning-tree mode rapid-pvst
```

If you need MST, every switch in the region needs the same name, revision number, and VLAN mapping, or they won't act as one region:

```text
spanning-tree mode mst
!
spanning-tree mst configuration
 name CAMPUS
 revision 1
 instance 1 vlan 10,30
 instance 2 vlan 20,40
```

### Set the root on purpose

This is the most important part. Put the root on the switch your traffic already goes through, which is usually the distribution or core switch that acts as the default gateway for those VLANs. Give a second switch a slightly higher priority so it takes over if the root fails. Leave access switches at the default.

```text
! DIST1 (primary root)
spanning-tree vlan 10,20,30,40 priority 4096

! DIST2 (backup root)
spanning-tree vlan 10,20,30,40 priority 8192
```

For MST, set priority per instance instead (`spanning-tree mst 0-2 priority 4096`). Priority has to be a multiple of 4096.

If you run HSRP or VRRP, make the active gateway for a VLAN the root for that same VLAN. Otherwise traffic goes to the root first and then back over to the gateway. (More on that in the [HSRP vs VRRP vs GLBP post]({% post_url 2026-12-14-hsrp-vs-vrrp-vs-glbp %}).)

### Turn on PortFast and BPDU Guard for host ports

Per interface:

```text
interface range GigabitEthernet1/0/1 - 48
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
```

Or globally for every access port:

```text
spanning-tree portfast default
spanning-tree portfast bpduguard default
```

Newer IOS versions add the word `edge` to these (`spanning-tree portfast edge default`). If the first form gets rejected, try that one.

When BPDU Guard trips, the port goes err-disabled. You can leave it down for someone to look at, or let it recover on its own:

```text
errdisable recovery cause bpduguard
errdisable recovery interval 300
```

### Check it

From an access switch:

```text
show spanning-tree root
show spanning-tree vlan 10
```

The root ID should be your distribution switch, and the uplink toward it should show as the root port. The root priority will show as 4106 for VLAN 10, because the VLAN number is added to the priority. That's normal.

## What it solves and when to use it

**Spanning tree itself** solves loops. You want it on in any switched network, even one you think has no redundant links, because someone will eventually plug a cable into the wrong place. Don't turn it off.

**RSTP (Rapid-PVST+)** is the right default for almost everyone. It fixes classic STP's slow convergence and it's simple to troubleshoot because each VLAN has its own tree. There's no good reason to run plain 802.1D today.

**MST** is worth the extra planning when you have a lot of VLANs (enough that running a tree per VLAN starts to load the switch CPU) or when you're mixing vendors, since MST is an open standard and PVST+ is Cisco's. Cisco switches also cap how many spanning-tree instances they'll run (128 on a lot of Catalyst access switches), and Rapid-PVST+ uses one per VLAN, so a network with hundreds of VLANs needs MST.

**Setting the root yourself** solves traffic taking strange paths and the root moving when someone adds or replaces a switch. Do it on every network. Use explicit priorities rather than `spanning-tree vlan X root primary`, since that command is a one-time calculation and won't defend the root if a lower-priority switch shows up later.

**PortFast** solves end devices waiting to come online. Without it, PCs can miss DHCP and PXE boots can time out. Use it on every port that goes to a host, and never on a port that goes to another switch.

**BPDU Guard** solves someone plugging a switch (or a looped cable) into a user port, and stops a rogue switch from taking over as root. Use it everywhere you use PortFast.

The short version: run Rapid-PVST+, set the root on your gateway switches, and turn on PortFast with BPDU Guard on every host port.

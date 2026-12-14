---
title: "HSRP vs VRRP vs GLBP: picking a first-hop redundancy protocol"
date: 2026-12-14 06:00:00 -0600
categories: [Networking, Routing]
tags: [hsrp, vrrp, glbp, fhrp, high-availability, cisco]
---

## The problem

Every host on a subnet has one default gateway. If that gateway router dies, the hosts lose their way off the network, even if a second router is sitting right next to it. Hosts don't know the second router exists.

HSRP, VRRP, and GLBP all fix this the same basic way. They're called first-hop redundancy protocols (FHRPs), and the big difference between them is who makes them: HSRP and GLBP are Cisco proprietary, and VRRP is an open standard.

## What it is

You put two routers on the same subnet and give them a shared virtual IP address. Hosts use that virtual IP as their default gateway. The routers talk to each other, decide which one answers for the virtual IP, and if that router fails, the other one takes over the same IP (and the same virtual MAC). The hosts never notice the switch.

<video src="/assets/images/hsrp-failover.mp4" autoplay loop muted playsinline style="width:100%; max-width:800px;"></video>

_HSRP failover: R1 goes down, and R2 takes over the virtual gateway._

The three protocols differ in a few ways:

- **HSRP** (Cisco only): one router is Active and forwards traffic, the other is Standby and waits.
- **VRRP** (open standard): same idea, different names. One Master, one or more Backups. Runs on Cisco, Juniper, Arista, MikroTik, many firewalls, and Linux.
- **GLBP** (Cisco only): both routers forward traffic at the same time. One router, the active virtual gateway, answers ARP for the virtual IP and hands out a different virtual MAC to different hosts, so the load gets split.

Two settings show up in all three and are worth knowing before you configure anything:

- **Preemption:** if the preferred router reboots and comes back, does it take the gateway role back? HSRP and GLBP (for its main gateway role) default to no. VRRP defaults to yes.
- **Tracking:** lowers a router's priority when something it depends on (like its WAN uplink) goes down, so the other router takes over. Without it, a router with a dead uplink keeps answering as the gateway and drops traffic. GLBP does this with a separate weighting value instead of priority, but the idea is the same.

## How you configure it

All examples use two routers on 192.168.1.0/24, with 192.168.1.1 as the virtual gateway. R1 is 192.168.1.2 and should be the primary. R2 is 192.168.1.3. Higher priority wins, and the default is 100.

### HSRP

```cisco
! R1
interface GigabitEthernet0/1
 ip address 192.168.1.2 255.255.255.0
 standby version 2
 standby 10 ip 192.168.1.1
 standby 10 priority 110
 standby 10 preempt delay minimum 60
 standby 10 track 1 decrement 20
!
track 1 interface GigabitEthernet0/0 line-protocol
```

```cisco
! R2
interface GigabitEthernet0/1
 ip address 192.168.1.3 255.255.255.0
 standby version 2
 standby 10 ip 192.168.1.1
 standby 10 preempt
```

R1 runs at priority 110. If its uplink (Gi0/0) goes down, tracking drops it to 90, and R2 (at 100, with preempt on) takes over. The `delay minimum 60` gives R1 time to finish booting and converge before it grabs the role back. Use version 2 on new configs, since v1 and v2 don't talk to each other and IPv6 needs v2.

### VRRP

```cisco
! R1
interface GigabitEthernet0/1
 ip address 192.168.1.2 255.255.255.0
 vrrp 10 ip 192.168.1.1
 vrrp 10 priority 110
 vrrp 10 track 1 decrement 20
!
track 1 interface GigabitEthernet0/0 line-protocol
```

```cisco
! R2
interface GigabitEthernet0/1
 ip address 192.168.1.3 255.255.255.0
 vrrp 10 ip 192.168.1.1
```

No preempt line is needed because VRRP preempts by default. This is VRRP version 2, which is what classic Cisco IOS runs.

If the other router is a different vendor, make sure it's also running VRRP version 2. Version 3 is the newer standard (it adds IPv6), and it only works with version 2 if the device has a compatibility setting for it. The simple fix is to run the same version on both routers.

### GLBP

```cisco
! R1
interface GigabitEthernet0/1
 ip address 192.168.1.2 255.255.255.0
 glbp 10 ip 192.168.1.1
 glbp 10 priority 110
 glbp 10 preempt
 glbp 10 load-balancing round-robin
```

R2 gets the same lines minus the priority. Hosts that ARP for 192.168.1.1 get R1's or R2's virtual MAC in turn, so both routers forward traffic.

### Checking it

```text
R1# show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Gi0/1       10   110 P Active  local           192.168.1.3     192.168.1.1
```

`show vrrp brief` and `show glbp brief` give you the same kind of view. If both routers say they're Active (or Master), they can't hear each other. Check the VLAN, any ACLs, and that the group numbers and versions match.

## What it solves and when to use which

All three solve the same problem: one dead router shouldn't take down a whole subnet. Picking between them mostly comes down to what hardware you have.

- **Any non-Cisco device in the pair: VRRP.** It's the only one that runs on everything.
- **All Cisco: HSRP v2.** It's supported almost everywhere in Cisco's lineup, and it's the one most Cisco people already know.
- **GLBP: rarely.** It's clever, but plenty of Cisco switches don't support it, so check your hardware before you plan around it. You can get a similar load split with HSRP or VRRP by making R1 primary for some VLANs and R2 primary for others.

Whichever one you pick, turn on preemption with a delay and track the uplink. Those two settings matter more than which protocol name is in the config.

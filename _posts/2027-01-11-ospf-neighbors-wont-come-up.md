---
title: "Why your OSPF neighbors won't come up"
date: 2027-01-11 06:00:00 -0600
categories: [Networking, Routing]
tags: [ospf, troubleshooting, cisco, ccnp]
---

## What an OSPF neighbor is

OSPF routers don't share routes with just anyone. Before two routers trade anything, they become neighbors by sending hello packets out their OSPF interfaces. Every hello carries a few settings, and the router on the other end compares them with its own. If they match, the two routers become neighbors and exchange their route databases. If they don't match, the hello gets dropped and nothing happens. There's usually no error on the console.

So when a neighbor won't come up, it's almost always because one of these hello settings doesn't match on the two ends of the link:

- **Subnet and mask:** both interfaces in the same subnet, with the same mask (on point-to-point links OSPF skips the mask check, but keep them the same anyway)
- **Area ID:** both sides in the same area
- **Hello and dead timers:** identical on both sides (10 and 40 seconds by default on Ethernet)
- **Authentication:** same type and same key
- **Area type:** if one side calls the area a stub, the other side has to as well

Two more mismatches let the hellos through but break things later, so they're sneakier:

- **MTU:** the routers see each other, but the database exchange stalls
- **Network type:** broadcast on one end and point-to-point on the other can come up FULL and still leave routes missing

And each router needs its own router ID. Two routers with the same ID won't form an adjacency.

## How you configure it

Here's a minimal working setup between two routers, R1 and R2, on 10.0.0.0/30. This is Cisco IOS syntax.

```text
! R1
interface GigabitEthernet0/0
 ip address 10.0.0.1 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
!
router ospf 1
 router-id 10.1.1.1
```

```text
! R2
interface GigabitEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 ip ospf network point-to-point
 ip ospf 1 area 0
!
router ospf 1
 router-id 10.2.2.2
```

Same subnet, same area, same network type, default timers on both, and a unique router ID on each. The router IDs don't have to be real addresses on the router; I use 10.1.1.1 and 10.2.2.2 here just so they're easy to tell apart. If you add authentication, add the same key on both sides.

If your IOS is older and doesn't take `ip ospf 1 area 0` on the interface, use a `network 10.0.0.0 0.0.0.3 area 0` line under `router ospf 1` instead. It does the same thing.

To confirm it worked:

```text
R1# show ip ospf neighbor

Neighbor ID     Pri   State           Dead Time   Address         Interface
10.2.2.2          0   FULL/  -        00:00:35    10.0.0.2        GigabitEthernet0/0
```

FULL is what you want. On a point-to-point link there's no DR, so the dash after FULL is normal.

## When to use this: the neighbor is missing or stuck

When `show ip ospf neighbor` comes back empty or stuck, compare the two ends. One command shows most of the list from above:

```text
R1# show ip ospf interface GigabitEthernet0/0
```

Run it on both routers and look at the address and mask, area, network type, the hello and dead timers, and whether authentication is on. Whatever is different is your problem.

A few quick ways to narrow it down:

- **No neighbor at all:** check that the interface is in OSPF (`show ip ospf interface brief`) and isn't passive (`show ip protocols` lists passive interfaces). Then check subnet, area, timers, and auth.
- **Stuck in EXSTART or EXCHANGE:** this is almost always an MTU mismatch. Hellos get through, but the database exchange doesn't. Fix the MTU, or use `ip ospf mtu-ignore` if the other side isn't yours.
- **Comes up FULL but routes look wrong:** check that the network type matches on both ends.

If the show commands don't explain it, `debug ip ospf adj` usually names the mismatch outright. Turn it off with `undebug all` when you're done.

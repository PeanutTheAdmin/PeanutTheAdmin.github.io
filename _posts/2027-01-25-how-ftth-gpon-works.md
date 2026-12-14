---
title: "How FTTH works: GPON from the OLT to the ONT"
date: 2027-01-25 06:00:00 -0600
categories: [Networking, Fiber]
tags: [ftth, gpon, olt, ont, fiber]
---

## What it is

Fiber to the home (FTTH) is how a lot of providers, including many electric co-ops and small rural ISPs, bring internet to houses today. This is a high-level look at how it works, from the provider's equipment to the box on the side of the house.

A lot of FTTH networks run GPON (Gigabit-capable Passive Optical Network). It has three main pieces:

- **OLT (optical line terminal):** the provider's equipment in a central office or hut. It connects to the rest of the network on one side and sends light out to customers on the other.
- **Splitter:** a small, unpowered device out in the field that takes one fiber and splits it into many, usually 32 or 64.
- **ONT (optical network terminal):** the box at the house that turns light back into Ethernet. The customer's router plugs into it.

```text
[OLT] ---- one fiber ---- [splitter] ---- one fiber per home ---- [ONT at each house]
```

"Passive" means nothing between the OLT and the house needs power. The splitter is just glass. That's a big part of why PON networks are cheap to build and maintain.

## How it fits together

One fiber from the OLT reaches the splitter, and the splitter feeds a few dozen homes. Everyone behind that splitter shares the same connection back to the OLT. For GPON that's about 2.5 Gbps down and 1.25 Gbps up, shared across all of those homes.

![GPON diagram: the OLT in the provider's central office connects over one feeder fiber to a 1:32 splitter, which feeds an ONT at each of 32 homes](/assets/images/gpon-overview.png)
_One OLT port and one feeder fiber shared by up to 32 homes through a passive splitter._

Traffic going out to the homes and traffic coming back use different colors (wavelengths) of light on the same strand, so they don't collide:

- **Downstream:** the OLT sends one signal, and the splitter copies it to every home. Each ONT keeps only the traffic meant for it, and GPON supports encrypting that downstream traffic so neighbors can't read each other's data.
- **Upstream:** the OLT gives each ONT its own time slots to talk in, so they take turns instead of talking over each other.

Customers don't configure anything on the ONT. The provider registers each ONT on the OLT, usually by its serial number, and assigns it a service plan. The OLT pushes those settings down to the ONT, and the customer just plugs in their router.

The physical side matters too. Every splitter, connector, and mile of fiber costs a little bit of light. If too much gets lost along the way, the ONT can't hear the OLT clearly and the connection drops or gets flaky. That's why a dirty or damaged connector somewhere in the path is a common cause of fiber problems.

## What it solves and when to use it

GPON solves a cost problem. Running a dedicated fiber from the provider to every single home takes a lot more fiber and a lot more powered equipment. With a PON, one fiber and one port on the OLT can serve dozens of homes, and there's nothing in the field that needs power. For a rural area where homes are spread out, that makes fiber a lot more affordable to build.

GPON is a good fit when:

- You're bringing fiber to homes and small businesses and want the lowest cost per home.
- Customers' needs fit in a shared connection split across a few dozen homes.
- You want outside equipment that doesn't need power.

It's not the right fit when:

- A customer needs guaranteed bandwidth that nobody else shares. They get a dedicated fiber instead.
- Demand is heading past what GPON can share. Newer versions like XGS-PON (10 Gbps both ways) can run on the same fiber, so many providers build with that or upgrade to it later.

Even if you never touch fiber yourself, it helps to know this is probably what sits behind a lot of home and small-business "fiber" service. Your connection may be shared with your neighbors at the splitter, and a dirty connector somewhere down the road can be the reason it's acting up.

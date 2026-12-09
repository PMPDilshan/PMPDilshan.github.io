*Originally published on [pmpdilshan.github.io](https://pmpdilshan.github.io/5g-nsa-vs-sa-rf-planning.html).*

Most 5G conversations start with the core network: Non-Standalone (NSA) uses the 4G core, Standalone (SA) uses a new 5G core. That's true, but for the people who plan the radio network, the more useful question is: **what changes in my day-to-day planning work?**

I'm an Engineer – Network Planning & Optimization at Mobitel, Sri Lanka, working across 2G, 3G, 4G and 5G. Here's how I think about NSA and SA from the radio side.

## A one-minute refresher

- **NSA (Option 3x):** the phone connects to LTE first. LTE is the **anchor**: it carries signalling and decides when to add a 5G NR leg (EN-DC, dual connectivity). 5G mostly adds data throughput.
- **SA (Option 2):** the phone attaches directly to 5G NR and a 5G core. NR carries signalling and user data on its own.

So in NSA, 5G is a **booster** on top of LTE. In SA, 5G is **the network**.

## 1. Coverage planning: from "hotspots" to "continuous"

In NSA, a user without NR coverage simply stays on LTE. That makes it acceptable to roll 5G out in **capacity hotspots** (city centres, campuses, malls) and let LTE fill the gaps.

In SA, an NR coverage hole is a real coverage hole for SA users (they fall back to LTE, with all the mobility events that brings). Planning shifts towards:

- **Continuous NR coverage** in the target area, not islands
- More attention to the **uplink link budget**, because uplink usually limits cell edge on mid-band TDD
- Using a **low-band NR layer** (or DSS) for coverage, with mid-band (for example n78) for capacity

## 2. The LTE anchor still matters in NSA

In NSA, a bad LTE anchor means bad 5G, even if the NR radio is excellent. In practice I check:

- **Anchor band selection:** which LTE layers are allowed to add NR legs
- **B1 threshold for NR addition:** too low and users get a weak NR leg that drops; too high and 5G is under-used
- **Neighbour relations between LTE and NR:** missing X2 or neighbour definitions mean NR is never added
- **LTE mobility:** frequent LTE handovers also tear down and re-add the NR leg

A lot of "5G problems" in NSA are LTE optimisation problems in disguise.

## 3. Capacity planning: count both layers

With NSA, traffic splits between LTE and NR. Capacity planning has to consider:

- How much traffic moves to NR (depends on device penetration and the B1 threshold)
- That **LTE still carries all control signalling** and the NR-incapable devices
- **TDD frame alignment** for mid-band NR, so neighbouring operators' cells don't interfere

With SA, NR carries everything, so dimensioning looks more like a full standalone network: control channels, paging, and the uplink become first-class concerns.

## 4. KPIs: different things to watch

| | NSA | SA |
|---|---|---|
| Accessibility | LTE attach + **SgNB addition success** | NR registration and PDU session setup |
| Retainability | **SgNB release / abnormal release rate** | NR drop rate |
| Mobility | LTE handover + NR leg change | NR-NR handover, NR-LTE fallback |
| Experience | NR DL throughput, time on NR | Throughput, latency, slice performance |

If you only watch DL throughput in NSA, you'll miss users who never get an NR leg at all.

## 5. What SA unlocks

SA is where the newer 5G capabilities live: **network slicing**, **lower latency**, better uplink options, and easier support for private and enterprise networks. That's why many operators plan NSA for a fast launch and SA for enterprise and advanced use cases.

## A practical takeaway

If you plan or optimise radio networks:

1. In **NSA**, optimise the **LTE anchor and NR addition** first. That's where most of the user experience is decided.
2. In **SA**, plan for **continuous NR coverage** and treat the **uplink** as the cell-edge limit.
3. In both, add NR-specific KPIs to your daily monitoring early, before customers find the problems for you.

5G doesn't replace RF fundamentals. It makes them matter more.

---

*Pathum Dilshan is an Engineer – Network Planning & Optimization at Mobitel, Sri Lanka, and an MSc Data Science & AI student at the University of Moratuwa. He writes about telecom, data and AI. Connect on [LinkedIn](https://www.linkedin.com/in/pathum-dilshan/) or visit [pmpdilshan.github.io](https://pmpdilshan.github.io/).*

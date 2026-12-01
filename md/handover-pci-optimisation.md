*Originally published on [pmpdilshan.github.io](https://pmpdilshan.github.io/handover-pci-optimisation.html).*

Dropped calls in a moving car, a video that freezes as you walk out of a mall: very often, the radio signal was fine. The **handover** failed.

As a network planning and optimisation engineer at Mobitel, I improved handover success by 12% in my optimisation areas through neighbour-list optimisation and PCI planning. Here's how I approach it, step by step.

## Why handovers fail

A handover moves a phone's connection from one cell to another without breaking it. It fails for a few common reasons:

- **Missing neighbours:** the target cell isn't in the source cell's neighbour list, so the phone can't be told to move there.
- **Wrong or stale neighbours:** the list includes cells that no longer make sense, often after new sites, swaps or re-azimuths.
- **PCI conflicts:** two nearby cells share a Physical Cell Identity, so the network can't tell which one the phone means.
- **Poorly tuned parameters:** handovers happen too early, too late, or bounce back and forth.

## Step 1: Audit neighbour relations with data

I start from statistics, not maps. Handover attempt and success counters per neighbour pair show:

- pairs with many attempts and a low success rate (problem relations),
- pairs that are never used (candidates for removal),
- strong cells that phones report but that aren't defined as neighbours (missing relations).

Automatic Neighbour Relations (ANR) helps, but it doesn't replace review. ANR can add unhelpful relations and miss ones a planner would expect, especially near vendor or cluster borders.

## Step 2: Find and fix PCI conflicts

LTE has 504 PCIs, so they must be reused. The rules that matter:

- **Collision:** two neighbouring cells with the same PCI. They must never share one.
- **Confusion:** a cell has two neighbours with the same PCI, so a handover can go to the wrong cell.
- **Mod 3 and mod 30 clashes:** nearby cells whose PCIs share these remainders interfere with reference signals and uplink, which degrades measurements and handover decisions.

I check every cell against its first- and second-tier neighbours and replan where needed. Areas that just had new sites or a vendor swap are the usual hotspots.

## Step 3: Tune handover parameters, carefully

For LTE intra-frequency handover, the main controls are the A3 offset, hysteresis and time-to-trigger. The aim is to hand over at the right moment:

- **Too late:** the phone drops before the handover completes. This is typical on highways and at fast-fading building edges.
- **Too early or too eager:** ping-pong between two cells, wasting signalling and hurting throughput.

I change one thing at a time, on a defined cluster, and compare against a baseline. Parameter changes affect every user in the area, so they deserve the same care as hardware changes.

## Step 4: Validate before and after

Every change gets a pre/post comparison over the same days of the week, covering:

- handover success rate (intra-frequency, inter-frequency, inter-RAT),
- drop rate and accessibility,
- throughput and traffic, to confirm nothing else got worse.

The same pre/post discipline applies when rolling out new LTE and VoLTE features.

## The result

Done systematically, this work improved handover success by 12% in the areas I optimised. Alongside it, wider optimisation across 250+ sites helped reduce the call drop rate by 15% and increase downlink throughput by 20%.

## What I'd tell a new RF engineer

1. Trust the counters first, then go to the map.
2. Clean neighbours and PCIs before touching parameters.
3. Change one thing at a time, and always measure before and after.
4. Watch the borders: new sites, swapped clusters and coverage edges cause most problems.

Handovers are invisible when they work, which is exactly the goal.

---

*Pathum Dilshan is an Engineer – Network Planning & Optimization at Mobitel, Sri Lanka, and an MSc Data Science & AI student at the University of Moratuwa. He writes about telecom, data and AI. Connect on [LinkedIn](https://www.linkedin.com/in/pathum-dilshan/) or visit [pmpdilshan.github.io](https://pmpdilshan.github.io/).*

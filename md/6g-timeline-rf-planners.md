*Originally published on [pmpdilshan.github.io](https://pmpdilshan.github.io/6g-timeline-rf-planners.html).*

For years "6G" meant whitepapers and terahertz demos. In 2026 that changed: 3GPP put dates on it. Ericsson summarised it plainly: the first 6G specifications will be available **early 2029**, and Ericsson expects first commercial systems around **2030**.

That is roughly one planning cycle away. Here is what has been decided, and what I think a radio planning team can do with it now.

## The timeline in one table

| Milestone | Date |
|---|---|
| Release 20 6G study work wraps up | Q1–Q2 2027 |
| 6G Work Item approved (Release 21 starts) | March 2027 |
| Physical-layer functional freeze | September 2028 |
| Protocol functional freeze | December 2028 |
| Final ASN.1 freeze | March 2029 |
| First commercial systems (Ericsson's estimate) | ~2030 |

*Sources: Qualcomm's Release 21 milestones post (June 2026) and Ericsson's 6G standardization blog (June 2026).*

## What the June 2026 RAN decisions actually fixed

A lot of the "what will 6G be?" debate narrowed at the June 2026 RAN plenary:

- **Waveforms:** CP-OFDM in the downlink; CP-OFDM and DFT-s-OFDM in the uplink. DFT-s-OFDM now supports uplink MIMO, with up to two layers. In 5G it was single-layer.
- **Bandwidth:** system bandwidth from 3 MHz to 400 MHz. In the ~7 GHz range, the network side supports up to 400 MHz, and devices up to 400 MHz downlink and 200 MHz uplink.
- **Coding:** the 5G channel codes are largely reused: LDPC for data and Polar for control, plus a new third LDPC base graph.
- **Architecture:** **standalone 6G only**, with no NSA-style aggregation with 5G and a point-to-point RAN–core interface.

The first two points are the radio planner's business. The last point is the one I'd underline.

## Why "standalone only" matters if you lived through 5G NSA

Most of the world launched 5G as NSA: an LTE anchor carried control, and NR was added as a secondary leg. Planners spent years on EN-DC anchor selection, B1 thresholds, SgNB addition failures and the question "is the problem in LTE or in NR?" (I wrote about this in [5G NSA vs SA: What Actually Changes for an RF Planner](https://pmpdilshan.github.io/5g-nsa-vs-sa-rf-planning.html).)

6G will not repeat that pattern. A 6G-only cell must stand on its own coverage. Its control channels, its uplink and its mobility all need to work at the cell edge without an anchor underneath.

That makes the **uplink budget** at the new band the first thing to model. Two-layer DFT-s-OFDM uplink MIMO helps, but it doesn't change the physics of a handset transmitting at about 23 dBm.

## The band question: ~7 GHz

Much of the early 6G conversation centres on the 7 GHz range, and some markets are already working nearby. The UAE launched commercial upper-6 GHz (n104, 6425–7125 MHz) for 5G-Advanced in 2026.

A quick sanity check shows why this is a planning problem and not just a spectrum win. Free-space path loss scales with 20·log10(f), so moving from 3.5 GHz to about 6.7 GHz costs roughly:

**20 · log10(6.7 / 3.5) ≈ 5.6 dB**

That is before higher building-penetration and foliage losses. Vendors answer with much larger antenna arrays: going from 64 to 256 transceivers adds about 10·log10(4) ≈ 6 dB of ideal array gain. On paper the two cancel. In practice, the uplink, indoor coverage and real-world beamforming efficiency decide whether a 3.5 GHz grid can be reused. *(These are illustrative, first-order numbers, not a substitute for a calibrated model.)*

## What a planning team can do in 2027, before the specs freeze

1. **Build a "7 GHz overlay" scenario on today's grid.** Use your existing site database, a calibrated propagation model, and a 5–8 dB penalty band vs 3.5 GHz. Find where co-siting works and where it doesn't. This is the cheapest insight you'll get.
2. **Re-measure uplink, not downlink.** Pull UL SINR and power-headroom distributions from current NR cells. Uplink-limited clusters today will be worse in a standalone, higher-band world.
3. **Treat AI as part of the RAN, not a project beside it.** Vendors are already shipping AI-driven beamforming and coverage prediction on live 5G. Learn to evaluate those claims (baselines, "up to" figures, per-cluster results). That evaluation skill will matter more than any single feature.
4. **Clean the data now.** Drive-test logs, PM counters, and site and antenna databases: 6G planning will lean on ML-assisted prediction, and those models are only as good as your inventory. (My take on automating that: [From Drive-Test Logs to Answers](https://pmpdilshan.github.io/drive-test-analysis-python.html).)
5. **Watch the open items.** 5G/6G carrier-sharing overhead and whether carrier aggregation is enough for migration were still being studied through September 2026. Those answers decide how gentle the 5G-to-6G transition is for your spectrum plan.

## The takeaway

6G is no longer a vision deck. It has a waveform, a bandwidth range, an architecture decision and a freeze date. For RF planners the message is quiet but clear: the hard parts will be **uplink, indoor coverage at ~7 GHz, and standalone mobility**. Teams that model those on their own grid in 2027 will walk into 2029 with answers instead of assumptions.

**References**
- Ericsson, "6G standardization: key milestones and RAN decisions," June 2026.
- Qualcomm OnQ, "6G standardization: Release 21 milestones," June 2026.
- The Fast Mode, "UAE Leads Global Telecom Evolution with Commercial U6GHz Launch," April 2026.

---

**Pathum Dilshan** is a Network Planning & Optimization Engineer at Mobitel and an MSc student in Data Science & AI at the University of Moratuwa. He writes about radio planning, Python automation and applied ML. [More writing →](https://pmpdilshan.github.io/)

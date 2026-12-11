*Originally published on [pmpdilshan.github.io](https://pmpdilshan.github.io/drive-test-analysis-python.html).*

A drive test produces a lot of data: thousands of samples per hour, each with location, serving cell, signal level, quality, throughput and events. Tools like Nemo Analyzer are excellent for looking at one drive in detail. The slow part is everything around it: **cleaning exports, comparing before and after, and writing the same summary every time.**

As a network planning and optimisation engineer at Mobitel, I use Python to automate that repetitive part. Here's the workflow, step by step.

## Step 1: Export once, in a consistent format

Export each drive to CSV with the same column set every time: timestamp, latitude, longitude, technology, serving cell ID / PCI, RSRP, RSRQ, SINR, DL/UL throughput, and events (call drops, handover failures, RRC failures).

A fixed export template is what makes everything downstream repeatable.

## Step 2: Load and clean with pandas

```python
import pandas as pd

df = pd.read_csv("drive_2026_12_10.csv", parse_dates=["time"])
df = df.dropna(subset=["lat", "lon"])                  # no GPS, no map
df = df[(df.rsrp_dbm > -140) & (df.rsrp_dbm < -40)]    # drop impossible values
df["route_km"] = df.distance_m.cumsum() / 1000
```

Typical clean-up: remove samples without GPS, drop out-of-range values, and align timestamps if UE and scanner logs come from different devices.

## Step 3: Bin the route

Raw samples over-weight places where the car was slow or stopped. Group samples into **50 m bins** (or a grid) and take the median per bin. Now a traffic jam doesn't look like a coverage problem.

## Step 4: Classify each bin

Simple, explainable rules beat a black box here:

| Condition | Likely issue |
|---|---|
| Low RSRP | Coverage hole |
| Good RSRP, low SINR | Interference or overshooting |
| Many strong cells within a few dB | Pilot pollution / no dominant server |
| Serving cell far away | Overshooting |
| Handover failure events | Missing neighbour, PCI conflict or parameters |

Each rule produces a label and a confidence, so the engineer sees *why* a bin was flagged.

## Step 5: Map it

A quick map with folium or kepler.gl, coloured by RSRP, SINR or issue label, is often the fastest way to explain a problem to a manager or a field team.

## Step 6: Compare before and after

For every optimisation change (tilt, power, neighbour list, PCI), the same route is driven again. The script joins both drives by bin and produces:

- Median and 10th-percentile RSRP / SINR, before vs after
- Throughput distribution, before vs after
- Count of drops and handover failures per 100 km

This turns "it looks better" into numbers that can go into a change report.

## Step 7: Generate the report automatically

The final step writes a short HTML or PDF summary: maps, KPI tables and the top 10 problem bins with suggested actions. What used to take an afternoon becomes a few minutes plus engineering review.

## What automation does not replace

The script finds **where** and **what**. The engineer still decides **why** and **what to change**, using site knowledge, planned works and counter data from the OSS. Drive tests also show only one route at one time, so I always cross-check with network counters before acting.

## Takeaway

If you analyse drive tests regularly:

1. Fix your export template
2. Bin before you analyse
3. Use transparent rules for issue labels
4. Automate the before/after comparison and the report

The time you save goes back into the part that actually needs an engineer: deciding the fix.

---

*Pathum Dilshan is an Engineer – Network Planning & Optimization at Mobitel, Sri Lanka, and an MSc Data Science & AI student at the University of Moratuwa. He writes about telecom, data and AI. Connect on [LinkedIn](https://www.linkedin.com/in/pathum-dilshan/) or visit [pmpdilshan.github.io](https://pmpdilshan.github.io/).*

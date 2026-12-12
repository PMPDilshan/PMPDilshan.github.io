*Originally published on [pmpdilshan.github.io](https://pmpdilshan.github.io/lte-5g-link-budget.html).*

"How far does this cell reach?" is one of the first questions in radio network planning, and the honest answer is: **it depends on the link budget.** A link budget adds up every gain and loss between the transmitter and the receiver to find the **maximum allowed path loss (MAPL)**. A propagation model then turns that into a distance.

Here's a worked example with illustrative numbers, the way I'd walk a new engineer through it.

## The idea in one line

**MAPL = Transmit power + gains − losses − margins − receiver sensitivity**

Everything is in dB or dBm, so it's just addition and subtraction.

## Worked example: LTE 1800 MHz uplink

The **uplink** usually limits cell edge, because a phone transmits far less power than a base station. So we start there. All values below are typical, illustrative figures.

| Item | Value |
|---|---|
| UE transmit power | +23 dBm |
| UE antenna gain | 0 dBi |
| Body loss | −3 dB |
| **EIRP** | **+20 dBm** |
| eNodeB antenna gain | +18 dBi |
| Feeder / jumper loss | −0.5 dB |
| eNodeB receiver sensitivity (for the target cell-edge rate) | −120 dBm |
| Interference margin | −2 dB |
| Shadow fading margin (for ~90% area coverage) | −8 dB |
| Building penetration loss (indoor target) | −15 dB |

**MAPL = 20 + 18 − 0.5 − 2 − 8 − 15 − (−120) = 132.5 dB**

## From path loss to distance

Plug MAPL into a propagation model for the environment (for example COST-231 Hata for macro cells, with the right correction for urban or suburban areas, antenna heights and frequency). With typical urban settings, 132.5 dB gives a cell range of **roughly 1 km** for indoor coverage.

Change one assumption and the answer moves a lot:

- Target **outdoor** users only (remove 15 dB penetration loss) → range grows to several kilometres
- Use a **lower band** (e.g. 900 MHz) → lower path loss for the same distance, so a larger cell
- Ask for **higher cell-edge throughput** → worse receiver sensitivity → smaller cell

That's why link budgets are always tied to a **service target**: what rate, indoors or outdoors, at what probability.

## What changes for 5G NR mid-band (e.g. 3.5 GHz)

- **Higher frequency** → more path loss and more building penetration loss
- **Massive MIMO beamforming** adds significant antenna gain, which recovers much of that loss
- **TDD** means the uplink only gets a share of the time, so uplink capacity at cell edge needs extra care
- In **NSA**, LTE can cover the edge while NR serves closer users; in **SA**, the NR uplink budget directly limits coverage

A common planning result: mid-band NR on existing LTE sites gives good coverage outdoors and near the site, with indoor edge coverage depending on beamforming gain and the uplink.

## Don't forget the downlink and capacity

The downlink budget usually has more headroom, but you still check it. And a link budget only says where a link **can** work, not how many users it can serve. Capacity planning (traffic per user, busy-hour load, PRB usage) decides how many sites you really need.

## Takeaway

1. Start with the **uplink**; it's usually the limit
2. Be explicit about **service targets and margins**; they move the result most
3. Use a propagation model **calibrated with drive-test data** for your area
4. Validate with **coverage and capacity** together

A link budget is a simple spreadsheet, but it holds every assumption behind your network design. Make those assumptions visible.

---

*Pathum Dilshan is an Engineer – Network Planning & Optimization at Mobitel, Sri Lanka, and an MSc Data Science & AI student at the University of Moratuwa. He writes about telecom, data and AI. Connect on [LinkedIn](https://www.linkedin.com/in/pathum-dilshan/) or visit [pmpdilshan.github.io](https://pmpdilshan.github.io/).*

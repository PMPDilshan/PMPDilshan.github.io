*Originally published on [pmpdilshan.github.io](https://pmpdilshan.github.io/reading-ai-ran-claims.html).*

On 11 December 2026, Ericsson announced that its AI RAN is "live and operational right now in commercial deployments". It says the software runs at more than 60,000 sites in commercial customer networks. The release lists gains including:

- Up to 25 percent higher downlink throughput
- Up to 15 percent improvement in spectral efficiency
- Up to 2x more high-traffic users supported through AI-managed beamforming
- 90–95 percent coverage prediction accuracy
- Up to five times more accurate user positioning

This is real progress, and it's not unique to one vendor. AI inside the RAN is moving from trials to software features you can switch on. NVIDIA's 2026 telecom survey found that **autonomous networks** were the top AI use case for return on investment (cited by 50% of respondents). It also found **89%** expect AI budgets to rise next year.

So these numbers will land on a lot of desks. If you work in radio planning or optimization, someone will ask you: *"Can we get 25%?"*

Here is how I read a claim like this before it goes into a business case. None of it is cynicism. It's the same discipline we'd apply to any feature trial.

## 1. "Up to" is the top of a distribution, not the expected value

"Up to 25%" tells you the best observed outcome, not the typical one. The useful questions are: what was the **median** gain across sites, and what share of sites saw **no** gain?

I learned this the hard way in a very different setting. Training reinforcement learning agents across five random seeds, one algorithm's average looked great. But it was being carried by one or two lucky runs. ([I wrote that up here.](https://medium.com/@pmpdilshan/i-built-three-reinforcement-learning-agents-the-improved-ones-lost-9be147431c34)) Networks behave the same way. Gains are rarely uniform across clusters.

## 2. Which cells, at which load?

AI-managed beamforming and scheduling help most where there is something to optimise: **busy cells with many users and spatial diversity**. A lightly loaded rural cell has little contention to win back.

Before estimating impact, split your network by busy-hour PRB utilisation and active users per cell. Apply any vendor gain only to the slice that resembles the trial.

## 3. Throughput gain vs. spectral efficiency: don't double count

"Higher downlink throughput" and "better spectral efficiency" are related, but they aren't additive. A throughput gain can come from better efficiency, from better scheduling of the same efficiency, or from a different traffic mix during the trial window.

Ask which KPI definition was used: cell-level or user-level, busy hour or 24 hours, and averaged or percentile.

## 4. What was the baseline, and was there a control group?

The strongest feature trials have:

- a **pre/post** window long enough to cover weekly seasonality, and
- a **control cluster** with similar load where the feature stayed off, to absorb network-wide changes such as new handsets, traffic growth or parameter campaigns.

Without a control group, a 10% improvement over two weeks can easily be a holiday traffic dip.

## 5. "Coverage prediction accuracy": accurate compared to what?

90–95% accuracy is a strong figure, but accuracy needs a definition. Is it the share of bins where predicted RSRP falls within ±X dB of measured? What bin size? Which test set: the same area the model learned from, or new sites?

For planners, the most useful version is: *how does the AI prediction compare with our calibrated propagation model on the same drive-test data?* That's a test you can run yourself.

## A simple way to turn a headline into a plan

1. **Segment** your cells: high, medium and low load, plus urban and suburban.
2. **Pilot** in one high-load cluster, with a matched control cluster.
3. **Measure** user-level percentiles (10th, 50th, 90th throughput), not only cell averages.
4. **Report** the distribution: median gain, share of cells improved, share degraded.
5. **Scale** using the gain observed in *your* segments, not the headline.

## The takeaway

AI-RAN is no longer a slide. It is software running on live sites, and that is exactly why the evaluation matters. The engineers who will be most valuable over the next few years aren't the ones who can recite a vendor's best number. They can run a clean pilot and tell leadership what the network *will* deliver.

**Sources:** Ericsson press release, "Ericsson AI RAN: live and delivering tangible benefits in multiple regions," 11 December 2026 (PR Newswire); NVIDIA, "State of AI in Telecommunications" survey blog, February 2026.

---

**Pathum Dilshan** is a Network Planning & Optimization Engineer at Mobitel and an MSc student in Data Science & AI at the University of Moratuwa. He writes about radio planning, Python automation and applied ML. [More writing →](https://pmpdilshan.github.io/)

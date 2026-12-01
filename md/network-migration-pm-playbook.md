*Originally published on [pmpdilshan.github.io](https://pmpdilshan.github.io/network-migration-pm-playbook.html).*

I've written before about the [technical lessons](https://pmpdilshan.github.io/vendor-swap-lessons.html) from swapping more than 500 live cell sites from Huawei to ZTE in the Gampaha area. This post covers the other half: how you **run** a project like that.

Engineering talent rarely sinks a migration. Coordination failures do: a field team at the wrong site, a vendor working from an old plan, nobody sure whether tonight's cluster is a go. The project went ahead with minimum service downtime, and most of that came from disciplined project habits.

## 1. Define "done" before you define the plan

Every site needs clear acceptance criteria before work starts:

- Which KPIs are compared (drop rate, accessibility, handover success, throughput, traffic)?
- Against which baseline, and over how many days?
- What counts as "within tolerance", and who signs off?

Without this, "done" turns into an argument. With it, every site has a clear exit.

## 2. Break the scope into repeatable units

Five hundred sites is not one project. It's a series of small, identical projects. Grouping sites into geographic clusters gave us:

- a repeatable rhythm of prepare, swap, verify and close,
- fewer boundaries between old and new vendor equipment,
- a fresh lessons-learned loop after every cluster.

The first clusters are slow. That's fine, because each one should make the next faster.

## 3. Make ownership explicit

A migration runs across at least five groups: field teams, two vendors, project management, planning and optimisation, and operations. For every activity, one name should answer "who owns this?". A simple RACI (responsible, accountable, consulted, informed) table settles most disputes before they start.

## 4. Use go/no-go gates, not hope

Before each cluster cutover, run a short checklist:

- Site data, parameters and neighbour plans ready and reviewed
- Field teams and vendor engineers confirmed for the window
- Rollback plan agreed
- Monitoring in place for the first 72 hours

If any item is red, the cluster waits. Delaying one night costs far less than a degraded network for a week.

## 5. Run a risk log you actually read

The risks that hurt are usually known in advance: border areas between vendors, high-traffic sites, special events, weather during field work. Write them down, give each an owner and a mitigation, and review the log in every coordination meeting. A risk log nobody opens is just paperwork.

## 6. Communicate on a fixed rhythm

The most valuable messages were also the simplest:

- **Before the window:** what's changing tonight, where, and who to call.
- **After the window:** what went live, what's being watched, and any open issues.
- **Weekly:** progress against plan, KPI trends, top risks and decisions needed.

Stakeholders stop chasing you for updates when the updates arrive on time.

## 7. Automate the status, not just the network

Tracking hundreds of sites by hand doesn't scale. Automated KPI reporting (I built Python and Apache Airflow pipelines that process more than 10 million KPI records a day) meant cluster health was visible every morning without anyone compiling spreadsheets. When the data comes for free, meetings can focus on decisions.

## The takeaway

Big infrastructure projects succeed for the same reasons small ones do: clear criteria, clear owners, clear gates and clear communication. Technical skill gets a site swapped. Project discipline gets 500 of them swapped without customers noticing.

I later formalised these habits with a project management certificate, but the swap taught them first.

---

*Pathum Dilshan is an Engineer – Network Planning & Optimization at Mobitel, Sri Lanka, and an MSc Data Science & AI student at the University of Moratuwa. He writes about telecom, data and AI. Connect on [LinkedIn](https://www.linkedin.com/in/pathum-dilshan/) or visit [pmpdilshan.github.io](https://pmpdilshan.github.io/).*

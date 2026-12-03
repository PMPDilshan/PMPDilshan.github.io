*Originally published on [pmpdilshan.github.io](https://pmpdilshan.github.io/ai-agents-operations.html).*

Every operations team is being told AI agents will change how they work. Some of that is true. A lot of it skips the unglamorous part that makes agents useful: clean, reliable data.

I work on a live 2G/3G/4G/5G network at Mobitel and build data tools for it, including Python and Apache Airflow pipelines that process more than 10 million KPI records a day. I'm also studying for an MSc in Data Science & AI. Here's my practical view of where LLM agents fit in operations.

## First, what's an "agent"?

An AI agent is a large language model that can **take steps**, not just answer. It reads a request, decides which tool to call (a database query, a script, an API, a document search), looks at the result and continues until the task is done.

That makes agents powerful for work that is repetitive, multi-step and rule-based but too varied for a single script.

## Where agents help

**1. Turning data into a first draft of insight.**
An agent connected to a KPI database can answer "Which clusters degraded after last night's change, and by how much?" by writing the query, running it and summarising the result. The engineer still decides what to do, but starts from a draft instead of a blank spreadsheet.

**2. Triage and context gathering.**
When an alarm fires, an agent can pull the cell's recent KPIs, recent parameter changes, nearby site alarms and similar past tickets in one step. That cuts the first 20 minutes of every investigation.

**3. Documentation and reporting.**
Daily summaries, change records, standard operating procedures and handover notes between shifts follow patterns. Agents draft them well. Humans review and approve.

**4. Glue work between systems.**
Copying data from one tool into another, reformatting reports and checking that a change matches the plan are exactly the jobs agents automate cheaply.

## Where they don't (yet)

**1. Making changes to a live network on their own.**
A wrong parameter can affect thousands of users. Agents can propose changes and prepare the files, but approval and execution should stay with engineers, behind proper change control.

**2. Fixing bad data.**
An agent on top of inconsistent counters produces confident, wrong answers. If KPI definitions differ across vendors or time (a problem I study in my MSc research on drift-aware anomaly detection), the agent inherits that confusion.

**3. Replacing domain judgement.**
Knowing that a stadium event explains a traffic spike, or that a swapped cluster needs a few days to settle, is context the model doesn't have unless someone gives it.

## The foundation comes first

The order that works:

1. **Reliable pipelines.** Automated, scheduled data collection and cleaning (in my case Python, SQL and Airflow).
2. **Good metrics and baselines.** Per-cell "normal" behaviour, so anomalies mean something.
3. **Narrow agents with clear tools.** Start with read-only tasks such as querying, summarising and drafting.
4. **Human approval for actions.** Expand the agent's scope only as trust is earned.

Teams that skip steps 1 and 2 end up with an impressive demo and an unreliable tool.

## What changes for engineers

Agents won't replace operations engineers. They will change what a good one looks like: someone who understands the network, can design the data underneath it, and can tell an agent exactly what to do and check its work.

That combination of domain knowledge, data engineering and AI fluency is the reason I moved from pure RF work into data and AI. I think it is where operations is heading.

---

*Pathum Dilshan is an Engineer – Network Planning & Optimization at Mobitel, Sri Lanka, and an MSc Data Science & AI student at the University of Moratuwa. He writes about telecom, data and AI. Connect on [LinkedIn](https://www.linkedin.com/in/pathum-dilshan/) or visit [pmpdilshan.github.io](https://pmpdilshan.github.io/).*

# <img src="assets/portfolio-masthead.jpg" width="1500" alt="Ishani Talukder">

[Portfolio](https://arni1596.github.io/) · [LinkedIn](https://www.linkedin.com/in/ishani-talukder-3b555a207/)

I got interested in engineering through Project Lead The Way. I still like figuring out how a system works, whether I’m tracing a discrepancy in CRM records or tuning the light on a rendered ocean.

As a Business Analysis Intern at Salesforce, I help clarify requirements, investigate CRM data with SOQL and Excel, and support user acceptance testing. I work with business and engineering teams to follow up on issues and explore how AI can assist sales operations.

## Business systems & decision intelligence

I focus on requirements, CRM data integrity, user acceptance testing and explainable automation. These independent projects demonstrate the workflow from business rules to evidence, separate from my Salesforce employment.

| Project | Evidence |
| :--- | :--- |
| [Bellhaven CRM reconciliation](https://arni1596.github.io/projects/bellhaven/) | 25 approved sandbox CRM operations; 127 accounts in later read-back; 24 in-memory tests; financial-integrity safeguards; documented incident and unresolved exception. [Repository](https://github.com/arni1596/bellhaven-crm-reconciliation) |
| [Operational Risk & Readiness](https://github.com/arni1596/operational-risk-intelligence) | Synthetic signals, explainable prioritization, separate readiness controls, sensitivity analysis, deterministic decision traces and regression tests. |
| [Policy-driven Calendar Orchestration](https://arni1596.github.io/projects/calendar/) | Mock calendar, explicit scheduling rules, conflict filtering, dry-run previews and traceable recommendations. [Python source](https://github.com/arni1596/agent-calendar-orchestration-poc) |

Bellhaven's implementation was AI-assisted; my contribution was review, approval decisions, evidence validation and escalation of exceptions. The projects are simulations or independent demonstrations, not Salesforce production systems.

## Between Worlds

Anime, digital art, and interior design shaped the way I composed Between Worlds. I built six browser environments, from a simulated ocean to a real-time mountain lake. The spectral wave lab exposes wind, wave period, foam, and resolution so the surface can be investigated while it runs.

[Public exhibit](https://arni1596.github.io/projects/between-worlds/) · The masthead uses the exhibit’s Milky Way panorama by [ESO/S. Brunier](https://www.eso.org/public/images/eso0932a/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), cropped for this layout. The full simulation is held for redistribution clearance.

<a href="https://arni1596.github.io/projects/between-worlds/"><img src="assets/between-worlds-surface.jpg" width="1500" alt="Moonlight across a simulated ocean in Between Worlds"></a>

| Passage | Universe |
| :--- | :--- |
| <a href="https://arni1596.github.io/projects/between-worlds/"><img src="assets/between-worlds-passage.jpg" width="455" alt="The Passage, with astronomical dust and stars"></a> | <a href="https://arni1596.github.io/projects/between-worlds/"><img src="assets/between-worlds-universe.jpg" width="455" alt="The Universe environment, showing a galaxy"></a> |

## Observation and systems

| PARALLAX | Ishani OS |
| :--- | :--- |
| <a href="https://arni1596.github.io/projects/parallax/"><img src="assets/parallax-plate.jpg" width="455" alt="PARALLAX observation plate showing the infrared spiral galaxy M101, SPHEREx channel 102"></a> | <a href="https://arni1596.github.io/projects/ishani-os/"><img src="assets/ishani-os-cover.jpg" width="455" alt="Ishani OS Command Center with sample tasks and a recoverable task workflow"></a> |
| [Observation plate](https://arni1596.github.io/projects/parallax/) | [Case study](https://arni1596.github.io/projects/ishani-os/) |

**PARALLAX.** I worked on scientific validation and release integration for Team DIBZ. The viewer checks observation metadata and blocks comparisons when wavelength compatibility or alignment is unverified. [Validation tests](https://github.com/arni1596/DIBZ-PARALLAX-2026/blob/release/rc2-collaboration/tests/investigation.test.mjs) · M101, channel 102, SPHEREx Team / NASA–IPAC IRSA. [Release attribution](https://github.com/arni1596/DIBZ-PARALLAX-2026/blob/release/rc2-collaboration/release/ATTRIBUTION.md)

**Ishani OS.** I built a Flask and SQLite app for tasks, decisions, weekly reviews, and recoverable deletions. I also built a separate Python CLI for Markdown project checkpoints and source tracking. [Flask source](https://github.com/arni1596/ishani-os)

### Agent Calendar Orchestration

<a href="https://arni1596.github.io/projects/calendar/"><img src="assets/calendar-decision-cover.jpg" width="1500" alt="Calendar dry run from 9 AM to a first available 2:30 PM for a 45-minute meeting with five hours of notice, Chicago time"></a>

I built a Python scheduling proof of concept that explains how notice, lunch, and calendar conflicts affect a recommendation. The portfolio runs the original rules on demand in a browser worker. In the pictured synthetic run, a 45-minute meeting with five hours of notice returns 2:30 PM Chicago time. The browser matched all 18 reference decision traces.

[Run the scheduling demo](https://arni1596.github.io/projects/calendar/) · [Original dry-run capture](assets/calendar-dry-run.png) · [Python rules](https://github.com/arni1596/agent-calendar-orchestration-poc/blob/main/src/orchestration/rules.py)

## Analytics projects

I chose the business questions and the evidence each project should show. I used AI tools to help build, test, and document the analyses.

**[Revenue & Customer Intelligence](https://github.com/arni1596/revenue-customer-intelligence)**

How much do duplicate-looking lines change reported sales? I reconstructed the Online Retail II analysis in PostgreSQL and Excel. The scoped net value is £19.45 million. Collapsing exact matches lowered it by £431,716.87. The report keeps both treatments visible and explains the source limits.

**[GTM Intelligence & Funnel Diagnostics](https://github.com/arni1596/gtm-intelligence-funnel-diagnostics)**

Where would I look first when a team has less capacity than its queue needs? The replay uses 12,000 synthetic leads, not a Salesforce measurement. At 25% capacity, 1,195 leads stay open, and five sellers hold 57.1% of that backlog. The scenarios and SLA rules are in SQL.

**[AI Quality & Operational Reliability](https://github.com/arni1596/ai-quality-operational-reliability)**

What happens when policy misses are tracked across batches? On synthetic messages, recall falls from 71.4% in holdout to 50% in monitoring. Both miss the 85% rollout gate. The repository includes the labeled cases, error analysis, and regression tests.

## Education and experience

- **College of DuPage** · Associate in Arts studies. I also participated in [Argonne’s Intro to HPC bootcamp](https://intro-hpc-bootcamp.alcf.anl.gov/program/people/ishani-talukder).
- **August 2026 · Salesforce** · Joined as a Business Analysis Intern.
- University of Illinois Springfield’s B.S. in Management Information Systems program

**Credentials** · Certified ScrumMaster (Scrum Alliance), Microsoft Office Specialist in Excel (Associate) and Access (Expert), Google Project Management Career Certificate, and Salesforce Agentblazer Champion.

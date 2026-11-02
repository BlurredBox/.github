# BlurredBox

**Governance for production ML systems: know when a model is going wrong, and keep every response under your control.**

Most ML monitoring tools stop at a dashboard. BlurredBox AGD watches deployed models, raises the changes that deserve attention, routes them to the people who own the decision, and keeps a full record of what was seen and done. Our long-term goal is predictive governance: warning before a model degrades, and acting within policy limits the customer sets.

---

## What AGD does today

| Part | What it does |
| --- | --- |
| **Drift detection** | Compares each window of a model's inputs and scores with a reference using several statistical tests, per feature and across features, and alerts when the change is significant |
| **Alerting and escalation** | Routes each alert by role and team, lets operators escalate to the right group, and records acknowledgements and responses |
| **Operator desktop app** | macOS, Windows and Linux app that delivers alerts as they happen, with the context behind them |
| **Edge agent** | Runs inside the customer's network, reads from their data sources and sends only signed, minimised measurements out over mutual TLS |
| **Policy and access control** | Role-based access, group policy as version-controlled configuration, and two-person approval for changes to protected parts of the system |
| **SDKs** | Python, Java, C#, C++ and Rust clients |

Customer actions stay with the customer: AGD alerts and records; any automated response runs through systems the customer owns.

## What we are building next

Predictive governance: forecasting model degradation before standard metrics breach, and policy-bound automated responses, including rollback to a known-good model version.

## Recognition and programs

- **Top 10 finalist**, Seaside Startup Summit
- **Plug and Play** pre-accelerator program (current)
- **1st place**, NUACA / LISS24 Erasmus+ competition
- **2nd place internationally**, LISS24, Tbilisi

## Read more

- [Predictive Rollback: An Architecture for Autonomous Governance of Production ML Systems](https://kesablyanharut.medium.com/predictive-rollback-an-architecture-for-autonomous-governance-of-production-ml-systems-d8f39f24751e)
- [Zero-Latency Governance: How We Built a Self-Healing ML Pipeline](https://kesablyanharut.medium.com/zero-latency-governance-how-we-built-a-self-healing-ai-pipeline-e618520f417a)
- [Architecting Autonomy: The CLI-First Stack Behind Our 24/7 Agents](https://kesablyanharut.medium.com/architecting-autonomy-the-cli-first-stack-powering-our-24-7-ai-agents-c629964d7cc0)

## Team

- **[Harutyun Kesablyan](https://github.com/Harut200)**, Co-founder and Chief AI Engineer: model development, data, evaluation and governance
- **[Arameh Haghverdian](https://github.com/arameh64)**, Co-founder and Chief Low-Level Engineer: platform engineering, infrastructure and systems integration

Based in Yerevan, Armenia.

---

The BlurredBox core platform is closed source and lives in private repositories in this organization. For an open-source sample of our engineering, see [SagaMind](https://github.com/BlurredBox/SagaMind), a formally verified, transaction-safe multi-agent runtime.

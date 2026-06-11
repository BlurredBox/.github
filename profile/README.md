# BlurredBox AGD

**Rollback-first governance for production ML systems.**

Every ML monitoring tool on the market is a smoke alarm: it detects failure and tells a human. BlurredBox is the sprinkler system — it predicts model degradation *before* metrics breach, and autonomously rolls back to a known-good state in milliseconds. No dashboard vigil. No 3 AM page. No bad predictions reaching your users.

---

## How it works

| Layer | What it does |
| --- | --- |
| **GRU Failure Predictor** | A recurrent network watches a 64-timestep window of system telemetry and forecasts failure probability before it manifests |
| **PSI Drift Forecaster** | Tracks per-feature distribution shift against the training baseline — and extrapolates the trajectory, not just the threshold |
| **Calibration Layer** | Temperature scaling makes failure probabilities trustworthy enough to act on autonomously |
| **C Enforcement Daemon** | A compiled daemon outside the Python failure domain executes rollback over ZeroMQ — **sub-5 ms decision latency** |
| **Governance DSL** | Risk policies as declarative, auditable, version-controlled code |

A model is only as trustworthy as your ability to instantly un-deploy it.

## Traction

- 🥇 **1st place** — NUACA / LISS24 Erasmus+ competition
- 🥈 **2nd internationally** — LISS24, Tbilisi
- **153,000+ lines** of Python, C, JavaScript, and shell — built by two founders, zero outside capital

## Read more

- 📖 [Predictive Rollback: An Architecture for Autonomous Governance of Production ML Systems](https://kesablyanharut.medium.com/predictive-rollback-an-architecture-for-autonomous-governance-of-production-ml-systems-d8f39f24751e)
- ⚡ [Zero-Latency Governance: How We Built a Self-Healing ML Pipeline](https://kesablyanharut.medium.com/zero-latency-governance-how-we-built-a-self-healing-ai-pipeline-e618520f417a)
- 🛠️ [Architecting Autonomy: The CLI-First Stack Behind Our 24/7 Agents](https://kesablyanharut.medium.com/architecting-autonomy-the-cli-first-stack-powering-our-24-7-ai-agents-c629964d7cc0)

## Team

- **[Harutyun Kesablyan](https://github.com/Harut200)** — Co-founder · Product & AI Integration
- **[Arameh Haghverdian](https://github.com/arameh64)** — Co-founder · Infrastructure, Backend & DevOps

Based in Yerevan, Armenia 🇦🇲

---

> ℹ️ The BlurredBox core platform is closed-source and lives in private repositories within this organization. For an open-source sample of our engineering approach, see [SagaMind](https://github.com/Harut200/SagaMind) — a formally verified, transaction-safe multi-agent runtime.

**Interested in a pilot?** We work with early-stage teams running ML in production. Reach out via [Medium](https://kesablyanharut.medium.com) or open a discussion.

# Cohort syllabus — 16 weeks, Live + Self-paced

**Batch size:** up to 15 · **Live:** 3 hrs/week · **Self-study:** 4–6 hrs/week · **Pods:** 4–5 learners each

## How a week works

About **7–9 hours a week: 3 hours live with your batch, 4–6 hours of self-study at your own pace.**

| Block | Live or self-study | Time | What happens |
|---|---|---|---|
| Before the sessions | Self-study | ~1 hr | Short notes and curated videos, so live time goes on judgment rather than definitions |
| Session A | **Live** | 90 min | Concepts and architecture (predict-then-reveal, trade-offs), then a design exercise in your pod |
| Session B | **Live** | 90 min | Build and design review, then a **failure clinic**: a production incident revealed in stages |
| After the sessions | Self-study | 3–5 hrs | The week's labs (in the order the module's README lists them), the weekly quiz (about 20 minutes), and every second week a capstone milestone |

Batches with three 60-minute sessions cover the same blocks across three days.

**The load isn't the same every week.** Milestone weeks (2, 4, 6 …) are heavier; weeks 15–16 add game days and your defense. A heavy week isn't falling behind.

**Coding assistants change where your time goes, not how much thinking you do.** Once you've learned spec-driven development ([glossary](../glossary.md); M01-L9 introduces it, and we run a free bootcamp on it; dates are posted in the [community](https://learn.sanjaynegi.in/l/adff39aacd)), you'll use a coding assistant to write much of the implementation, and the hands-on part of self-study gets noticeably shorter. Specs, evaluations, code review and debugging stay yours, and that's where most of this program's self-study goes. Plan for the full hours until you've seen your own pace.

**Code is still your responsibility.** You'll design more and type less, but you must be able to read, review, debug and defend every line you submit: design reviews and the defense test exactly that. If Python isn't yet comfortable for you, work through sessions 01–08 of the [Python to AI Engineering Bridge](https://github.com/sanjaynegi-ai/python-ai-engineering-bridge) at your own pace, ideally before you start P2. It's written for experienced engineers coming from other languages, so it skips the basics you already know. (Sessions 09–16 cover LLM frameworks and RAG, which this program teaches in M03–M04; you can leave those.)

## Pre-work (2–3 weeks, about 8–12 hours each for P1 and P2, with readiness checks)

| Module | Focus | Readiness check (not scored) |
|---|---|---|
| P1 Infra bootcamp | Docker, GitHub Actions, Terraform on AWS, Kubernetes basics (on a local kind cluster) | Write a production-grade Dockerfile and Kubernetes manifests; the grader deploys them and checks `/health` end to end |
| P2 ML foundations | Baselines, macro and per-language metrics, word vs character features, leakage, time-based evaluation | The leakage trap: find why a "98% accurate" model fails in production, and report the honest number |

Capstone milestone `ms0`: your capstone repository with CI green and its skeleton deployed to AWS. Aim to finish the readiness checks and `ms0` by the end of week 2; anything still open is reviewed together in the week 2 sessions. [START-HERE.md](../START-HERE.md) shows the order.

## Weeks 1–16

| Weeks | Module | Key topics | Capstone milestone |
|---|---|---|---|
| 1–2 | **M01** LLM internals & AI problem framing | The FDE role; tokenization and cost; attention, context and KV cache; why outputs are non-deterministic; why hallucination is structural; coding agents and reviewing their work; open and local models | `ms1` Problem brief + solution-ladder justification |
| 3–4 | **M02** ML vs GenAI baselines & cost modelling | Same task three ways (classical ML, prompted LLM, small fine-tuned model); total cost of ownership; automate-or-not scorecard | `ms2` Baseline comparison report |
| 5–6 | **M03** Retrieval & RAG done right | Chunking, embeddings, hybrid search, re-ranking, permission-aware retrieval, retrieval metrics, index lifecycle; when not to use RAG | `ms3` Retrieval with measured recall |
| 7–8 | **M04** Evals, structured outputs, tools & agents | Eval suites and statistics; calibrating LLM judges; harness engineering; agentic RAG and memory; durable state and human approval; multi-agent trade-offs | `ms4` Eval suite + one agent/tool feature |
| 9–10 | **M05** LLMOps: CI/CD, IaC, serving | Versioning prompts/models/indexes; eval-gated CI; canary and rollback; hosted vs self-hosted serving; AI gateways | `ms5` Deployed with IaC and eval-gated CI/CD |
| 11–12 | **M06** Observability, guardrails, security, cost | Tracing with OpenTelemetry; AI SLOs; guardrails; prompt injection and excessive agency; caching, routing and latency | `ms6` Tracing, SLOs, guardrails, threat model |
| 13–14 | **M07** Post-production: drift, online evals, SRE for AI | Silent failure detection; online evals; provider risk; runbooks, incident command, postmortems | `ms7` Online evals, drift alerts, runbooks |
| 15–16 | **M08** FDE in practice, game days & defense | Discovery and scoping; design docs; enterprise integration; incident communication; **game days** on your own system; capstone defense | `ms8` Defense + postmortems |

## The capstone

You build **one system** across all 16 weeks. Pick from approved problem domains, or bring a sanitised problem from your own work. Every capstone must compare at least one classical ML or rules-based approach against an LLM approach.

In weeks 15–16 we inject faults into your running system without warning. You detect them with your own monitoring, communicate with the "client", fix them and write a postmortem.

## Assessment

See [assessments/policy.md](../assessments/policy.md) for weights and certification rules.

## The handbook

*Earn Its Place*, the companion book, follows one production system from first idea to hand-over in 21 chapters, with one-page quick-revision notes and a reference part. Read each part after its module, at your own pace: it's never required for a deadline.

## After the course: the Guild

Twelve months of fortnightly sessions (about 26 in the year): production incident teardowns, architecture reviews, quarterly radar briefings and project demos. You'll continue with your pod and pick an alumni project track.

---

**Want to join a cohort?** Batches, timings and fees are on the [program page](https://sanjaynegi.in/programs/?utm_source=github&utm_medium=course-hub&utm_campaign=syllabus).

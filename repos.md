# Repository map

All course code lives in the [`deep-skills-network`](https://github.com/deep-skills-network) GitHub organization. Each repository is small enough to clone and finish in a sitting or a week. There is deliberately no single giant repo.

## Your browsing path

If you're enrolled, these are the repositories you'll use, in the order you'll need them. Your own copies are created for you after you accept the GitHub invitation (see "How learner access works" below). To accept your invitations, find these repositories and clone them on Windows or Mac, follow [Opening your private repositories](setup/private-repo-access.md).

| Step | Repo | What it's for | Access |
|---|---|---|---|
| 1 | `course-hub` (this repo) | Start here: [START-HERE](START-HERE.md), the [syllabus](syllabus/README.md), [setup](setup/prerequisites.md) and [policies](assessments/policy.md) | Public |
| 2 | Your cohort hub, `<cohort>-hub` | Every week in one place: pre-reads before the sessions, notes after them, the week's quiz and the labs to do. Shared by every batch of your cohort | Private, enrolled learners |
| 3 | `p1-<cohort>-<your-username>` | Pre-work P1, infra bootcamp: Docker, CI, Terraform on AWS, Kubernetes, and the P1 readiness check | Private, your own copy |
| 4 | `p2-<cohort>-<your-username>` | Pre-work P2, ML foundations: classical baselines, honest metrics, leakage, and the P2 readiness check | Private, your own copy |
| 5 | `capstone-<cohort>-<your-username>` | The one system you build across all 16 weeks: `ms0` during pre-work, then a milestone every two weeks | Private, your own copy |
| 6 | `m01-<cohort>-<your-username>`, then `m02-…` to `m08-…` | One repo per module, with its lessons, labs and handouts: M01 in weeks 1–2, M02 in weeks 3–4, and so on. Each module's copy is created when the module is released | Private, your own copy |
| 7 | [`knowledge-assistant-build`](https://github.com/deep-skills-network/knowledge-assistant-build) | The Enterprise Knowledge Assistant build course: turn a deliberately broken RAG app into a production-ready one by fixing 201 real production problems, one chapter at a time. Use it alongside M03 (RAG); you work in your own private fork of it | Private, enrolled learners |
| 8 | [`ai-engineering-handbook`](https://github.com/deep-skills-network/ai-engineering-handbook) | *Earn Its Place*, the companion book. Read each part after its module | Private, enrolled learners |
| 9 | [`kesari-logistics-build`](https://github.com/deep-skills-network/kesari-logistics-build) | Optional hands-on build companion to the handbook; ungraded | Private, enrolled learners |
| 10 | [`rag-design-track`](https://github.com/deep-skills-network/rag-design-track) | The design half of M03: 18 short chapters that take a bank assistant from one large prompt to a design you can defend, one component at a time. Ungraded; use it alongside M03 | Private, enrolled learners |

`<cohort>` is the ID your invitation shows and `<your-username>` is your GitHub username. For example, `asha-dev` in cohort `cohort-2027-01` has a cohort hub called `cohort-2027-01-hub` and does M01 in `m01-cohort-2027-01-asha-dev`.

**Submitting:** in your own copies, open one pull request per lab or milestone and add the label `submit`; the grader posts your result as a comment on the pull request ([how submitting works](setup/troubleshooting.md#submitting-and-getting-graded)).

Self-paced learners use the same path without step 2: the pre-reads are the module repository's `lessons/` and `handouts/`, and the quizzes are under **COURSES** on the learning platform.

## Every repository

How to read the table:
- **A name with a link exists; a name without one is planned.** The cohort hub is the exception: it exists, but its name depends on your cohort.
- **`**` means private.** Until you have access you'll see GitHub's ordinary "page not found".
- **Your cohort hub, the handbook, `kesari-logistics-build`, `knowledge-assistant-build` and `rag-design-track` you read directly**, through your cohort team (for `knowledge-assistant-build`, you then work in a private fork). For every other learner repository, enrolling gives you **your own private copy**, not the template linked here (see [what enrolled learners get](README.md#what-enrolled-learners-get) and "How learner access works" below).
- `shared-toolkit`, the masterclass demo and the OpenAI Agents SDK course are public: anyone can read, run and install them.

[Register for the course →](https://sanjaynegi.in/programs/)

| Repository | Purpose | Visibility | Status |
|---|---|---|---|
| `course-hub` (this repo) | Program overview, syllabus, setup, radar, case library | Public | Live |
| `<cohort>-hub`, for example `cohort-2027-01-hub` `**` | Your cohort's weekly pre-reads, session notes, quizzes and labs list, shared by all its batches. One per cohort | Learners | Live |
| [`prework-infra-bootcamp`](https://github.com/deep-skills-network/prework-infra-bootcamp)`**` | P1: Docker, GitHub Actions, Terraform on AWS, Kubernetes (kind); four practice labs and the P1 readiness check | Learners | Live |
| [`prework-ml-foundations`](https://github.com/deep-skills-network/prework-ml-foundations)`**` | P2: classical ML baselines, per-language metrics, leakage; two practice labs and the P2 readiness check | Learners | Live |
| [`m01-llm-internals-and-framing`](https://github.com/deep-skills-network/m01-llm-internals-and-framing)`**` | M01: ten self-study lessons, four labs, handouts, incident replays, session outlines | Learners | Live |
| [`m02-ml-vs-genai-baselines`](https://github.com/deep-skills-network/m02-ml-vs-genai-baselines)`**` | M02: eight self-study lessons, three labs, handouts, incident replays, session outlines | Learners | Live |
| [`m03-rag-done-right`](https://github.com/deep-skills-network/m03-rag-done-right)`**` | M03: ten self-study lessons, three labs, handouts, incident replays, a design case, session outlines | Learners | Live |
| [`m04-evals-and-agents`](https://github.com/deep-skills-network/m04-evals-and-agents)`**` | M04: nine self-study lessons, five labs, handouts, incident replays, a design case, session outlines | Learners | Live |
| [`m05-llmops-cicd`](https://github.com/deep-skills-network/m05-llmops-cicd)`**` | M05: nine self-study lessons, four labs, handouts, incident replays, a design case, session outlines | Learners | Live |
| [`m06-observability-guardrails`](https://github.com/deep-skills-network/m06-observability-guardrails)`**` | M06: nine self-study lessons, four labs, handouts, incident replays, a design case, session outlines | Learners | Live |
| [`m07-drift-and-online-evals`](https://github.com/deep-skills-network/m07-drift-and-online-evals)`**` | M07: nine self-study lessons, four labs, handouts, case studies, a design case, session outlines | Learners | Live |
| [`m08-fde-in-practice`](https://github.com/deep-skills-network/m08-fde-in-practice)`**` | M08: nine self-study lessons, four labs, handouts, case studies, a design case, session outlines | Learners | Live |
| [`ai-engineering-handbook`](https://github.com/deep-skills-network/ai-engineering-handbook)`**` | The companion book, *Earn Its Place*: 21 chapters, quick-revision notes and a reference part, complete (v1.0); session notes added as each cohort runs. Read it directly; no copy needed | Learners | Live |
| [`knowledge-assistant-build`](https://github.com/deep-skills-network/knowledge-assistant-build)`**` | The Enterprise Knowledge Assistant build course: a working internal RAG assistant that starts deliberately broken, and 201 chapters that each find and fix one real production problem (access control, injection defences, caching, streaming, privacy, cost tracking, incident drills), all tested and tagged `rag-001` to `rag-201`. Runs locally with no paid API keys | Learners | Live |
| [`rag-design-track`](https://github.com/deep-skills-network/rag-design-track)`**` | RAG design track for M03: 18 chapters, each adding one component only after showing the failure that needs it, with a harder design review question in the first 17. Read it directly; no copy needed. Ungraded | Learners | Live |
| [`kesari-logistics-build`](https://github.com/deep-skills-network/kesari-logistics-build)`**` | Hands-on build companion to the handbook: build a production-grade RAG + multi-agent system from a greenfield project, one version at a time, matching the handbook's chapters. Self-directed and ungraded — no sessions, no grading, no deadline | Learners | Live |
| [`capstone-template`](https://github.com/deep-skills-network/capstone-template)`**` | Template your capstone repository is created from; you tag milestones `ms0`–`ms8` as you reach them | Learners | Live |
| [`shared-toolkit`](https://github.com/deep-skills-network/shared-toolkit) | Reusable eval harness, tracing setup, Terraform modules, fault-injection library, practice fault packs, quiz exporter | Public | Live |
| [`masterclass-why-ai-demos-fail`](https://github.com/deep-skills-network/masterclass-why-ai-demos-fail) | Masterclass demo: four production failures of a RAG assistant and the controls that fix them, with a learner guide and exercises | Public | Live |
| [`openai-agents-sdk`](https://github.com/deep-skills-network/openai-agents-sdk) | Self-paced course: build, evaluate, secure and deploy an agentic research assistant with the OpenAI Agents SDK, comparing six workflow patterns, with autograded exercises and eval gates in CI. Deploys to Vercel today; authentication and an AWS deployment are planned | Public | Live |

Instructor-only repositories (solutions, graded quizzes, hidden tests and game-day scenarios) also exist and are private.

## What's inside a module repository

```
mNN-<slug>/
├── README.md          # objectives, prerequisites, time and cost estimates, video links
├── .devcontainer/     # one-click environment (Codespaces or local)
├── lessons/           # self-study lessons: predict, learn, try it at ₹0, check yourself
├── labs/              # one self-contained folder per lab: starting code + instructions
├── notes/             # session notes and slide outlines
├── handouts/          # cheat sheets and one-pagers
├── practice/          # ungraded practice questions with answers
├── case-studies/      # incident replays: telemetry + brief
├── replay/            # recorded traffic for generating realistic telemetry
├── tests/             # public autograder tests (instant feedback)
├── config/models.yaml # provider and model in one place, with a local fallback
└── .github/workflows/ # feedback on every push, including a secret scan
```

Each lab folder has its own starting point, so you can start any lab even if you got stuck on the previous one. Reference solutions are released automatically after each deadline. Graded quizzes run in the learning platform, not in these repositories.

## How learner access works

- **Your repositories are created for you.** When you enrol (cohort) or buy a course (self-paced), we create your own private copies inside the `deep-skills-network` organization: one for each pre-work and module repository, plus your capstone. Each is named with a short prefix (`p1`, `p2`, `m01` to `m08`, `capstone`), then your cohort ID and your GitHub username, such as `m01-cohort-2027-01-asha-dev`. You get write access; there's nothing to fork or set up.
- **You submit by pull request.** Open one pull request per lab or milestone, and add the label `submit`. A lab's pull request should change files in that lab's folder only. Put a one-line note on any significant AI assistance in the description. [How submitting works](setup/troubleshooting.md#submitting-and-getting-graded).
- **Feedback is instant; grading is automatic.** Public tests run on every push so you can see how you're doing. The official grade comes from a separate grader that also runs hidden tests; the result is posted as a comment on your pull request, usually within an hour, and recorded in the learning platform.
- **What you keep.** After the course you may copy your capstone to your own account and make it public for your portfolio. Lab repositories stay private so solutions don't circulate.
- **Cohort learners** keep read access to the module repositories through the Guild, the 12-month alumni program. **Self-paced learners** keep access to the courses they've bought.

The capstone template deploys to **AWS** (Lambda + ECR, built with Terraform, region `ap-south-1`); use your own AWS account with a budget alert.

We don't use GitHub Classroom, which GitHub shut down in August 2026. Templates, teams and Actions-based grading do the same job with standard GitHub features, and repository creation is automated for you.

**Private repos open only for registered learners.** If one shows GitHub's 404 page, follow [Opening your private repositories](setup/private-repo-access.md): it covers accepting both kinds of GitHub invitation, finding your repositories and cloning them on Windows or Mac. Still stuck? Write to support@sanjaynegi.in.

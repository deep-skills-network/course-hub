# Repository map

All course code lives in the [`deep-skills-network`](https://github.com/deep-skills-network) GitHub organization. Each repository is small enough to clone and finish in a sitting or a week. There is deliberately no single giant repo.

How to read the table:
- **A name with a link exists; a name without one is planned.**
- **`**` means private.** Until you have access you'll see GitHub's ordinary "page not found".
- **The handbook and `kesari-logistics-build` you read directly**, through your cohort team. For every other learner repository, enrolling gives you **your own private copy**, not the template linked here (see [what enrolled learners get](README.md#what-enrolled-learners-get) and "How learner access works" below).
- `shared-toolkit`, the masterclass demo and the OpenAI Agents SDK course are public: anyone can read, run and install them.

[Register for the course →](https://sanjaynegi.in/programs/)

| Repository | Purpose | Visibility | Status |
|---|---|---|---|
| `course-hub` (this repo) | Program overview, syllabus, setup, radar, case library | Public | Live |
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

- **Your repositories are created for you.** When you enrol (cohort) or buy a course (self-paced), we create your own private copies inside the `deep-skills-network` organization: one for each pre-work and module repository, plus your capstone, named `<course-repo>-<cohort>-<your-github-username>`. You get write access; there's nothing to fork or set up.
- **You submit by pull request.** Open one pull request per lab or milestone, and add the label `submit`. A lab's pull request should change files in that lab's folder only. Put a one-line note on any significant AI assistance in the description. [How submitting works](setup/troubleshooting.md#submitting-and-getting-graded).
- **Feedback is instant; grading is automatic.** Public tests run on every push so you can see how you're doing. The official grade comes from a separate grader that also runs hidden tests; the result is posted as a comment on your pull request, usually within an hour, and recorded in the learning platform.
- **What you keep.** After the course you may copy your capstone to your own account and make it public for your portfolio. Lab repositories stay private so solutions don't circulate.
- **Cohort learners** keep read access to the module repositories through the Guild, the 12-month alumni program. **Self-paced learners** keep access to the courses they've bought.

The capstone template deploys to **AWS** (Lambda + ECR, built with Terraform, region `ap-south-1`); use your own AWS account with a budget alert.

We don't use GitHub Classroom, which GitHub shut down in August 2026. Templates, teams and Actions-based grading do the same job with standard GitHub features, and repository creation is automated for you.

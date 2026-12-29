# Start here

Welcome to the AI Engineering & FDE Program. This page is your guide for the whole program: what to do first, how pre-work and each week work, and where to get help. It takes about 10 minutes to read; keep it bookmarked.

*Not enrolled yet? You're welcome to read on; [here's what enrolled learners get](README.md#what-enrolled-learners-get).*

> This program is built for experienced engineers, in small batches. By the end you'll be able to walk into a client, scope an AI problem, pick the cheapest approach that works, deploy it reproducibly, prove it works with evaluations, notice when it degrades, and lead the response when it does.
> — Sanjay Negi, your mentor

## Your first 30 minutes
1. **Sign in to the learning platform.** Go to [sanjaynegi.in](https://sanjaynegi.in) and click **Login** at the top right; it opens the learning platform in a new tab. Sign in with the phone number you enrolled with and the one-time code you receive. Bookmark sanjaynegi.in: it's your way in every time. (Direct link, if you ever need it: [learn.sanjaynegi.in](https://learn.sanjaynegi.in).)
2. **Check what you can see.** Your live sessions and their Zoom links are under **WORKSHOPS**; the program, recordings and quizzes are under **COURSES**.
3. **Join your batch's WhatsApp group.** You'll be added after enrolment. Announcements are posted there and on the learning platform.
4. **Send your GitHub username** in the WhatsApp group, then **accept the email invitations** on GitHub: one to join the `deep-skills-network` organization, and one for each repository you're given. Your private repositories are created for you after that. [Opening your private repositories](setup/private-repo-access.md) walks you through it.

That's all you need to do today. Everything else on this page you can do at your own pace.

## If you're learning self-paced
The self-paced courses (SP1–SP4) aren't open yet: [they're coming soon](syllabus/self-paced-sp1-sp4.md). This order is for anyone who has access to the repositories and works through them alone, without live sessions or a pod. Everything is graded automatically, so you never wait for anyone. Do the steps in order:

| Step | What you do | You're done when |
|---|---|---|
| 1 | Setup: read [Before week 1](#before-week-1-pre-work-and-setup) below and work through the [prerequisites](setup/prerequisites.md) | A lab repository opens in a dev container and a local model answers a prompt (the [checklist](setup/prerequisites.md#before-week-1-checklist)) |
| 2 | The **diagnostic quiz** under COURSES | You've submitted it |
| 3 | P1 in `prework-infra-bootcamp` | The grader comments **Passed** on your `p1-gate` pull request |
| 4 | P2 in `prework-ml-foundations` | The grader comments **Passed** on your `p2-gate` pull request |
| 5 | Capstone `ms0`, in your capstone repository | CI is green and your deployed `/health` URL answers `ok` |
| 6 | Each module in turn (M01, then M02, …): follow the **self-paced order** section in the module repository's README | Every lab's pull request has a **Passed** comment, and you've taken the module's quizzes under COURSES |
| 7 | After each module, its capstone milestone (`ms1` after M01, `ms2` after M02, …) | The milestone's checks are green and your pull request description has your self-review |

- **Your pace, not the calendar.** The weekly table, live sessions and Sunday deadlines further down are for cohort learners. Block fixed time in your calendar instead: about 7–9 hours a week.
- **No pod?** Where a step asks for a pod-mate's review, write a short self-review in your pull request description instead; each repository says what to cover. The [assessment policy](assessments/policy.md#fully-self-paced-each-of-sp1sp4) has the self-paced rules.
- **Modules are released as they're ready.** M01 and M02 are available now; the rest follow. Click **Watch** on this repository to hear about updates: the [repository map](repos.md) changes when a module is released, and its repository then appears in the `deep-skills-network` organization's repository list.
- **Stuck?** Go down the list in [If you're stuck](setup/troubleshooting.md). You can finish every lab on your own.
- **Optional, any time:** the handbook (read each part after its module) and `kesari-logistics-build` (an ungraded hands-on build), both described in [Where things live](#where-things-live).

## Words you'll see
| Term | Meaning |
|---|---|
| **Cohort** | Everyone who starts the program together. Your cohort runs for 16 weeks |
| **Batch** | Your group within the cohort, with its own live session times (up to 15 people). You stay in one batch throughout |
| **Pod** | A small group of 4–5 learners in your batch who review each other's work and keep each other going |
| **Module (M01–M08)** | One two-week block of the program, with its own lab repository |
| **Pre-work (P1, P2)** | Two short preparation courses before week 1: **P1** infrastructure (Docker, CI, Terraform on AWS, Kubernetes) and **P2** ML foundations (baselines and honest evaluation) |
| **Readiness check** | The final lab of P1 and of P2 (the `p1-gate` and `p2-gate` folders). It shows you, and us, that you're ready for week 1. You get the grader's feedback on it, but it isn't part of your score |
| **Capstone** | One AI system you build step by step across the whole program, deploy to AWS, and present at the end. It's the centerpiece of your portfolio |
| **Milestone (`ms0`–`ms8`)** | A checkpoint in your capstone, roughly every two weeks. `ms0` sets up the repository and deploys a first skeleton |
| **Failure clinic** | A live session segment where we diagnose a realistic production failure together |
| **Game day** | Near the end: faults are injected into your own running system, and you detect and fix them |
| **Guild** | Twelve months after the program: fortnightly group sessions on architecture, incidents and new patterns |

The [glossary](glossary.md) has the technical terms.

## Where things live
| Place | What you do there |
|---|---|
| **The learning platform** (via [sanjaynegi.in](https://sanjaynegi.in) → **Login**) | **WORKSHOPS:** live sessions and Zoom links. **COURSES:** recordings, the week's videos and notes, quizzes, and forms such as extensions |
| **Your batch's WhatsApp group** | Announcements, questions, and arranging office hours |
| **GitHub** (`deep-skills-network` organization) | Your labs and your capstone, in **your own private repositories**. You open pull requests there and receive feedback |
| **Your cohort hub** (`<cohort>-hub` on GitHub) | Each week's pre-reads, session notes, quiz and labs to do, in one place for every batch of your cohort |
| **This repository** (`course-hub`) | The syllabus, setup guides, policies, glossary, technology radar and case library |
| **The RAG build course** (`knowledge-assistant-build` on GitHub) | Turn a deliberately broken RAG assistant into a production-ready one by fixing 201 real production problems, one chapter at a time, in your own private fork. Use it alongside M03 |
| **The handbook** (`ai-engineering-handbook` on GitHub) | *Earn Its Place*, the companion book: 21 chapters following one system from first idea to hand-over, one-page quick-revision notes, a reference part, and session notes added as the cohort runs. The whole book is available now; read each part after its module, at your own pace. Click **Watch** on the repository to hear about corrections and new session notes |

Your private repositories are named with a short prefix, your cohort ID and your GitHub username; for example, `m01-cohort-2027-01-asha-dev`, where `cohort-2027-01` is the ID your invitation shows. Find them in your GitHub invitations, or in the `deep-skills-network` organization's repository list once you've accepted. [Opening your private repositories](setup/private-repo-access.md) shows you, step by step on Windows or Mac, how to accept your invitations, find these repositories and clone them. The [browsing path](repos.md#your-browsing-path) lists every repository you'll use, in order, and which ones are private.

## How we support you
- **A small batch and a pod.** You're never working alone.
- **Questions, any time.** Ask in your batch's WhatsApp group or on the learning platform. Someone in your pod, or your mentor, will help.
- **Help yourself first.** Every lab has hints and a troubleshooting table, and [If you're stuck](setup/troubleshooting.md) covers the rest. You can finish every lab on your own.
- **Office hours.** Your batch agrees the timing with your mentor.
- **Fast feedback.** Lab feedback runs on every push, and submissions are graded automatically, usually within 4 hours.
- **Recordings for life.** Every live session is recorded and stays available to you under COURSES.
- **The Guild.** Twelve months of continued sessions after the program.

## Before week 1: pre-work and setup
**Why:** week 1 starts straight on AI engineering, and your capstone is deployed with the same tools. Pre-work makes sure your tools and foundations are ready, so the live sessions can go deeper. You don't need prior ML, Docker, Kubernetes or Terraform experience: the labs teach them step by step.

### Is your Python ready?
You'll use coding assistants throughout the program, but you must still be able to read, review and debug every line you submit. If Python isn't yet comfortable, work through sessions 01–08 of the [Python to AI Engineering Bridge](https://github.com/sanjaynegi-ai/python-ai-engineering-bridge) at your own pace, ideally before you start P2. It's written for experienced engineers coming from other languages.

### Setup (about 1 hour)
1. Read [setup/prerequisites.md](setup/prerequisites.md): accounts, machine and tools. Every lab also opens in a ready-made **dev container** (a pre-configured development environment in VS Code or GitHub Codespaces), so you install very little yourself.
2. Read [setup/api-keys-and-costs.md](setup/api-keys-and-costs.md): how to keep spending near ₹0.
3. Create an **AWS account** with a billing alert. Your capstone deploys to AWS, and light course use normally stays within the free tier. Step by step, including signing in the AWS CLI: the "Set up AWS once" section of lab P1.3's README in `prework-infra-bootcamp` (about 20 minutes).
4. Read the [assessment policy](assessments/policy.md): how grading, extensions and the use of AI tools work.
5. Skim [If you're stuck](setup/troubleshooting.md): how submitting works, and what to do when something doesn't work.

### Pre-work (do these in order, in your own repositories)
| Order | Repository | What you do | You're done when | Time |
|---|---|---|---|---|
| 0 | Learning platform → COURSES | The **diagnostic quiz**: 30 questions, not scored. Take it before you start P1, so the comparison at the end is honest. You take it again at the end, so you can see how far you've come | You've submitted it | About 30 minutes |
| 1 | `prework-infra-bootcamp` (**P1**) | Labs P1.1–P1.4, then the P1 readiness check | The grader comments **Passed** on your `p1-gate` pull request | 8–12 hours |
| 2 | `prework-ml-foundations` (**P2**) | Labs P2.1–P2.2, then the P2 readiness check, which is about spotting a model that only *looks* accurate | The grader comments **Passed** on your `p2-gate` pull request | 8–12 hours |
| 3 | Your capstone repository | Follow its README to set it up and deploy its skeleton: milestone **`ms0`** | CI is green and your deployed `/health` URL answers `ok` | A few hours |

Each repository's README tells you how to open it and which lab comes first.

**About timing.** Aim to finish pre-work by the **end of week 2**; your cohort's exact date is on the learning platform. It overlaps the start of the program on purpose, because pre-work spans the year-end holidays. If you haven't finished by then, that's fine: keep going, mention it in your WhatsApp group, and we'll review pre-work together in the week 2 sessions and plan any remaining steps with you. Working on your own? When the grader says **Not yet**, use the lab's checklist, hints and troubleshooting table, push a fix and it's graded again; there's no limit on attempts. The readiness checks and `ms0` aren't part of your score. We recommend completing them because your capstone uses exactly these skills.

## Every week (7–9 hours: 3 live, 4–6 self-study)
| When | Where | What |
|---|---|---|
| Before your first session of the week (self-study) | Learning platform → COURSES | Read the week's short notes and curated videos; answer the check questions |
| Your batch's live sessions (**live**, 3 hours) | Learning platform → WORKSHOPS (Zoom) | Concepts, design exercises and a failure clinic, with your pod. Recordings appear under COURSES |
| During the week (self-study) | Your module's lab repository on GitHub | Do the week's labs, in the order the module's README lists them, with one pull request per lab. Public tests run on every push, so you get feedback as you work |
| During the week | Learning platform → COURSES | Take the weekly quiz: two attempts, best counts, explanations as soon as you submit |
| Every two weeks | Your capstone repository | Open the milestone pull request (`ms1`–`ms8`); a member of your pod reviews it |
| Sunday 23:59 IST after the week | — | The week's labs, quiz and any milestone are due |

**Submitting a lab or milestone:** do each lab on its own branch and open a pull request into your repository's `main`. Add the label `submit`, and add one line in the description about any significant AI help. The course grader checks every 4 hours, runs the official tests, including hidden ones on inputs you haven't seen, and posts your result as a comment. Two rules catch people out:
- **One lab per pull request.** The grader works out which lab you submitted from the files you changed, so a pull request that changes two lab folders isn't graded, and no comment tells you so.
- **To resubmit, push a fix to the same pull request.** It's graded again at the new commit; you don't need to re-add the label. You can do this until the deadline.

When a lab has passed, merge its pull request and start the next lab from `main`. The full rules, and what to do if no comment arrives, are in [If you're stuck](setup/troubleshooting.md#submitting-and-getting-graded).

**If you fall behind:**
- You have **one no-questions-asked one-week extension** to use during the program, on any lab, quiz or milestone. Use the form under COURSES.
- If you miss a session, watch the recording under COURSES, then do the session's exercises from the module repository's `notes/` and `case-studies/` folders. Post any question in the WhatsApp group.
- If a deadline passes, you'll get a friendly reminder and a check-in from your pod. That's support, not a penalty.

## Weeks 15–16: game day and capstone defense
A **game day** on your own deployed system, then your **capstone defense**: a recorded client pitch, then live Q&A and a short incident. See the [syllabus](syllabus/cohort-16-week.md).

## After the program: the Guild
Twelve months of fortnightly group sessions, about 26 in all, with architecture reviews, incident teardowns, technology radar briefings and demos. You may also copy your capstone to your own GitHub account and make it public for your portfolio.

## Keep handy
[Syllabus](syllabus/README.md) · [If you're stuck](setup/troubleshooting.md) · [Glossary](glossary.md) · [Repository map](repos.md) · [Technology radar](radar/README.md) · [Case library](case-library/README.md)

---

### Reading this before enrolling?
Everything on this page is open, so you can see exactly how the program runs. What's behind the enrolment is the part that does the teaching: [see what enrolled learners get](README.md#what-enrolled-learners-get), then [check batches and timings](https://sanjaynegi.in/programs/?utm_source=github&utm_medium=course-hub&utm_campaign=start-here).

Not ready for a cohort? A self-paced version (SP1–SP4) is coming soon. Until it opens, [join the free community](https://learn.sanjaynegi.in/l/adff39aacd) for free bootcamps and early access.

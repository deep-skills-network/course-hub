# Prerequisites

## Skills you should already have
- Comfortable writing Python (functions, classes, virtual environments, packages). Coming from Java, C#, JavaScript or another language? Work through sessions 01–08 of the [Python to AI Engineering Bridge](https://github.com/sanjaynegi-ai/python-ai-engineering-bridge) at your own pace: it's written for experienced engineers and skips what you already know.
- Everyday Git: branches, pull requests, resolving simple conflicts.
- You have deployed a web service or API before, in any language.
- Basic command line and HTTP/REST.

You do **not** need prior ML, Docker, Kubernetes or Terraform experience. The pre-work modules (P1, P2) cover them, and each ends with a readiness check so you know you're ready.

## Accounts
| Account | Why | Notes |
|---|---|---|
| GitHub | All course code, labs and autograding | You'll be added to your cohort's team in the `deep-skills-network` org. Send us your GitHub username. |
| AWS | Deploying your capstone (container on Lambda, region `ap-south-1`) | Light course use usually stays within the free tier; check current free-tier terms. Set a billing alert on day one (the capstone template also creates one). |
| At least one LLM API provider | Labs that need a frontier model | Optional for many labs, thanks to local models. See [API keys and costs](api-keys-and-costs.md). |

## Machine
- **Recommended:** 16 GB RAM, a recent multi-core CPU, 30 GB free disk. This runs small open models locally (roughly 3–8B parameters, quantised).
- **Lower-spec machine?** Every lab ships with a dev container that runs in GitHub Codespaces or locally in VS Code. Codespaces includes a monthly free usage quota for personal accounts; check GitHub's current limits.
- A GPU is **not** required. Labs that need one use a short, capped cloud session.

## Tools to install
| Tool | Purpose |
|---|---|
| Git | Version control |
| VS Code (or another editor with dev container support) | Opening labs in a ready-made environment |
| Docker Desktop, Podman, or Rancher Desktop | Running containers and dev containers locally |
| [uv](https://docs.astral.sh/uv/) | Running labs outside the container. It installs the right Python (3.13) and each repo's locked dependencies with `uv sync` |
| Ollama (or another local model runner) | Free local-model path for labs. See "Local models" below |
| Terraform, `kubectl`, kind, AWS CLI | Introduced in P1; installed inside the dev container too |

The dev container in each lab repository includes everything a lab needs, so local installs are a convenience, not a requirement.

## Local models
The labs run on small local models through Ollama, at ₹0. Install [Ollama](https://ollama.com/download), start it, and pull the models that the module repositories' `config/models.yaml` names (about 2.5 GB in all):

```bash
ollama pull llama3.2:1b     # M01 and M02: the local LLM
ollama pull bge-m3          # M02: the embedding model
```

The name you pull must match `model` (or `embed_model`) in that repository's `config/models.yaml` exactly; if you change it there, pull that one instead. Check it with `ollama list`. Each module's README says how the code reaches Ollama from its dev container.

The hosted path (an API key in `COURSE_API_KEY`, with the calls capped in `config/models.yaml`) is an optional comparison in some labs, not a replacement for the local model: the M01 and M02 labs that call a model run on the local one either way. Set a hard spending limit with your provider before you create the key ([API keys and costs](api-keys-and-costs.md)).

## Before week 1 checklist
- [ ] GitHub username sent; invitation to the cohort team accepted
- [ ] A lab repository opens in a dev container (locally or in Codespaces)
- [ ] A local model answers a prompt via Ollama, **or** an API key is set up with a spending limit
- [ ] AWS account created with a billing alert
- [ ] P1 and P2 started (aim to finish them and `ms0` by the end of week 2)

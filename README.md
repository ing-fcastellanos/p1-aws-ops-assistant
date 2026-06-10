# AWS Ops Assistant

> A command-line conversational assistant that answers natural-language questions about your AWS infrastructure by calling real AWS APIs through Claude **tool use**.

[![CI](https://github.com/ing-fcastellanos/p1-aws-ops-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/ing-fcastellanos/p1-aws-ops-assistant/actions)

Ask things like:

- *"Which EC2 instances don't have an EBS snapshot from the last 7 days?"*
- *"What's the status of the production RDS instance?"*
- *"Any high-severity GuardDuty findings this week?"*
- *"What's my month-to-date spend by service?"*

…and get answers backed by live, **read-only** calls to your AWS account.

---

## Why this project

This is **Phase 1 of a deliberate journey into AI Engineering**. It's built on a domain I already know well (AWS + `boto3`) so that ~100% of the learning effort goes into the AI layer rather than the domain.

It's intentionally built **directly on the Anthropic SDK — no frameworks** (no LangChain, etc.). The goal is to deeply understand the primitives an AI engineer works with every day:

`messages` · `system` prompts · tokens & context window · streaming · **tool use loop** · structured outputs · error handling & retries · prompt caching · cost control · model selection.

It's also a **public learning log**: each concept is a GitHub issue, each issue ships as a PR, and every PR explains the concept in my own words (Feynman technique). The repo doubles as a portfolio piece.

---

## Architecture

```
┌──────────┐     ┌──────────────────┐     ┌───────────────┐
│ CLI      │────▶│ Agent loop       │────▶│ Anthropic API │
│ (Typer)  │◀────│ (conversation +  │◀────│ (Claude)      │
└──────────┘     │  tool dispatch)  │     └───────────────┘
                 │        │         │
                 │        ▼         │
                 │  ┌─────────────┐ │
                 │  │ AWS tools   │─┼──▶ boto3 (read-only)
                 │  └─────────────┘ │
                 └──────────────────┘
```

The core is the **agentic tool-use loop**: Claude decides which tool(s) to call, the loop executes the matching `boto3` handlers, returns the results as `tool_result` blocks, and repeats until Claude produces a final answer.

### Stack

| Concern | Choice |
|---|---|
| Language | Python 3.12+ |
| Packaging / env | [`uv`](https://docs.astral.sh/uv/) |
| LLM | [`anthropic`](https://docs.claude.com) SDK (Claude) |
| AWS | `boto3` (read-only) |
| CLI / output | `typer` + `rich` |
| Tests / lint / CI | `pytest` · `ruff` · GitHub Actions |

---

## AWS tools exposed (v1, read-only)

| Tool | What it does | boto3 call |
|---|---|---|
| `list_ec2_instances` | List instances with state, type, tags | `ec2.describe_instances` |
| `check_snapshot_coverage` | EBS snapshot coverage per instance (age of latest snapshot) | `ec2.describe_snapshots` |
| `get_rds_status` | RDS instances: engine, status, auth config | `rds.describe_db_instances` |
| `list_guardduty_findings` | Recent GuardDuty findings, severity-filtered | `guardduty.list_findings` |
| `get_cost_summary` | Month-to-date cost by service | `ce.get_cost_and_usage` |

**Read-only by design.** v1 performs no writes/mutations against AWS, so it's safe to point at real accounts. Access is scoped via a least-privilege IAM policy, and tool outputs are redacted so no secret values ever reach the model or the terminal.

---

## Getting started

> ⚠️ Early in development — milestones are tracked in [Issues](https://github.com/ing-fcastellanos/p1-aws-ops-assistant/issues) and [Milestones](https://github.com/ing-fcastellanos/p1-aws-ops-assistant/milestones). Setup steps below firm up as M1 lands.

### Prerequisites
- Python 3.12+ and [`uv`](https://docs.astral.sh/uv/)
- An Anthropic API key
- AWS credentials configured via a standard profile or environment (read-only is enough)

### Setup
```bash
git clone https://github.com/ing-fcastellanos/p1-aws-ops-assistant.git
cd p1-aws-ops-assistant

uv sync                      # install dependencies

cp .env.example .env         # then fill in your values
# ANTHROPIC_API_KEY=...
# AWS_PROFILE=...            # or rely on the default credential chain
```

### Run
```bash
uv run aws-ops-assistant     # starts the interactive REPL
```

---

## Roadmap (milestones)

The project is structured as five learning milestones. Each milestone closes with: passing tests, a 5-question self-quiz, and a `docs/learnings/mX.md` write-up.

| Milestone | Focus | Key concepts |
|---|---|---|
| **M1** | Setup + first API call | project scaffolding, CI, messages, system prompts, tokens, context window |
| **M2** | Multi-turn conversation + streaming | conversation state, streaming, history trimming |
| **M3** ⭐ | Tool use with `boto3` (core) | JSON-Schema tool definitions, the tool-use loop, parallel calls, error recovery, IAM + redaction |
| **M4** | Structured outputs + robustness | reliable JSON, retries/backoff, pagination, graceful degradation |
| **M5** | Caching, cost control & polish | prompt caching, per-session cost tracking, model comparison, final docs |

Full breakdown lives in [`SPEC.md`](SPEC.md).

---

## Working agreement (methodology)

This repo follows a spec-driven, learning-first workflow:

1. **Spec first** — scope is defined in [`SPEC.md`](SPEC.md) before any code.
2. **One branch + PR per issue.** Each PR description explains the concept in my own words (Feynman). If I can't explain it, the issue isn't done.
3. **Claude as tutor, not author.** In Phase 1 I write the code; Claude is used to explain, review, quiz, and debug *with* me — not for me.
4. **Validation at every milestone** — automated tests + a self-administered quiz + a learnings doc.
5. **Primary source of truth:** the official Anthropic docs ([docs.claude.com](https://docs.claude.com)).

---

## Definition of done

- [ ] All 5 tools working against a real AWS account with a read-only IAM policy.
- [ ] Test suite green in CI.
- [ ] README with architecture and a demo.
- [ ] 5 learning docs (`docs/learnings/m1..m5.md`).
- [ ] I can explain the entire tool-use loop on a whiteboard, without notes.

---

## License

TBD.

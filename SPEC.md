# AWS Ops Assistant — Project Spec

> Phase 1 learning project: a CLI assistant that answers questions about your AWS infrastructure using Claude + tool use.

## 1. Overview

A command-line conversational assistant that lets you ask natural-language questions about your AWS account ("which EC2 instances don't have recent EBS snapshots?", "what's the status of the production RDS instance?") and answers by calling real AWS APIs through tool use.

**Why this project:** it covers every core LLM engineering concept (messages, system prompts, tool use loop, structured outputs, streaming, error handling, caching, cost control) on top of a domain you already master (AWS + boto3), so 100% of the learning effort goes to the AI layer.

## 2. Goals

- Learn the Anthropic API in depth, working directly with the SDK (no frameworks).
- Build a correct, robust agentic tool-use loop from scratch.
- Practice production habits from day 1: tests, error handling, cost awareness, security.
- Produce a portfolio-quality public repo with a verifiable learning trail.

## 3. Non-Goals

- No write/mutation operations against AWS in v1 (read-only by design).
- No web UI (CLI only; a UI could be a Phase 2+ extension).
- No RAG, no fine-tuning, no multi-agent orchestration (those come in later phases).
- No framework (LangChain, etc.) — raw SDK on purpose.

## 4. Architecture

```
┌──────────┐     ┌─────────────────┐     ┌──────────────┐
│ CLI      │────▶│ Agent loop       │────▶│ Anthropic API │
│ (Typer)  │◀────│ (conversation +  │◀────│ (Claude)      │
└──────────┘     │  tool dispatch)  │     └──────────────┘
                 │        │         │
                 │        ▼         │
                 │  ┌────────────┐  │
                 │  │ AWS tools   │──┼──▶ boto3 (read-only)
                 │  └────────────┘  │
                 └──────────────────┘
```

- **Language/stack:** Python 3.12+, `uv`, `anthropic` SDK, `boto3`, `typer` (CLI), `rich` (output), `pytest`.
- **Config:** AWS credentials via standard profile/env (never hardcoded). Anthropic API key via env var.
- **Security:** dedicated IAM role/policy with read-only permissions scoped to the services below. Tool outputs must never include secret values (Secrets Manager: names/metadata only).

## 5. AWS Tools to Expose (v1)

| Tool | What it does | boto3 |
|---|---|---|
| `list_ec2_instances` | List instances with state, type, tags | `ec2.describe_instances` |
| `check_snapshot_coverage` | EBS snapshot coverage per instance (age of latest snapshot) | `ec2.describe_snapshots` |
| `get_rds_status` | RDS instances: engine, status, auth config | `rds.describe_db_instances` |
| `list_guardduty_findings` | Recent GuardDuty findings, severity-filtered | `guardduty.list_findings` |
| `get_cost_summary` | Month-to-date cost by service | `ce.get_cost_and_usage` |

## 6. Milestones & Issues

### M1 — Setup + first API call
Learning goals: messages format, roles, system prompts, tokens, max_tokens.
- [ ] #1 Repo scaffolding: uv project, lint (ruff), pytest, CI (GitHub Actions)
- [ ] #2 First call: send a prompt, print the response; experiment with system prompts
- [ ] #3 Token counting + understanding context window limits
- **Validation:** explain in the PR what a system prompt changes vs. a user message, and what happens when you exceed max_tokens.

### M2 — Multi-turn conversation + streaming
Learning goals: conversation state, streaming responses.
- [ ] #4 REPL loop that maintains conversation history
- [ ] #5 Streaming output to the terminal
- [ ] #6 History trimming strategy (what happens in long conversations?)
- **Validation:** explain why the full history is re-sent every turn and its cost implication.

### M3 — Tool use with boto3 (core milestone)
Learning goals: tool definitions (JSON Schema), the tool-use loop, parallel tool calls.
- [ ] #7 Define the 5 tools with JSON Schema + implement boto3 handlers
- [ ] #8 Implement the agent loop: stop_reason == "tool_use" → execute → return tool_result → repeat
- [ ] #9 Handle parallel tool calls and tool errors (return errors as tool_result, let the model recover)
- [ ] #10 Read-only IAM policy + redaction layer for sensitive output
- **Validation:** quiz on the loop mechanics; demo: "which instances lack snapshots from the last 7 days?"

### M4 — Structured outputs + robustness
Learning goals: getting reliable JSON, retries, timeouts, graceful degradation.
- [ ] #11 `--json` mode: structured report output (e.g., snapshot coverage report)
- [ ] #12 Retry/backoff for API errors (rate limits, overloaded)
- [ ] #13 Edge cases: empty AWS responses, pagination, throttling from AWS side
- **Validation:** kill the network mid-call; the CLI must fail gracefully.

### M5 — Caching, cost control & polish
Learning goals: prompt caching, cost measurement, model selection.
- [ ] #14 Prompt caching for the system prompt + tool definitions; measure savings
- [ ] #15 Per-session cost tracking (input/output tokens → USD), printed on exit
- [ ] #16 Model comparison: run the same tasks on Haiku vs. Sonnet; document quality/cost tradeoff
- [ ] #17 README final: architecture, demo GIF, learnings index
- **Validation:** a written cost analysis: what does a typical session cost and why.

## 7. Working Agreement (methodology)

- One branch + PR per issue; PR description explains the concept in your own words (Feynman).
- Claude acts as tutor/reviewer, not author: you write the code in this project.
- Close each milestone with: passing tests + 5-question quiz + `docs/learnings/mX.md`.
- Primary source: official Anthropic docs (docs.claude.com).

## 8. Definition of Done (project)

- All 5 tools working against a real AWS account with read-only IAM.
- Test suite green in CI.
- README in English with architecture and demo.
- 5 learning docs written.
- You can explain the entire tool-use loop on a whiteboard without notes.

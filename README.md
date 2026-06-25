# Agentic Development — Agents & Automation

This repository contains agent prompt templates, GitHub Actions workflows, and governance docs to run and manage a set of development agents (triage, PR authoring, CI assistant, security assistant, release notes, monitoring, merge assistant, audit logger).

Quick start

1. Add secrets to the repository (see docs/agent-setup.md). Defaults the workflows expect names: AGENT_OPENAI_API_KEY, AGENT_QWEN_URL, AGENT_QWEN_KEY.
2. The default workflows will run agents on-demand (workflow_dispatch) and for issue/PR events in draft-only mode.
3. Review docs/agent-policy.md to set auto-merge rules and least-privilege scopes.

Files created
- .github/agents/*.md — prompt templates for each agent
- .github/agents/run_agent.py — lightweight runner invoked by GitHub Actions
- .github/workflows/agent-runner.yml — workflow to execute agents
- docs/* — setup and policy docs
- .github/PULL_REQUEST_TEMPLATE.md and .github/ISSUE_TEMPLATE/agent_issue.md

If you want different secret names, auto-merge rules, or to use a branch workflow instead, tell me and I will adjust.

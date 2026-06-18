# n8n Security Automation

Self-hosted N8N security automation workflows with local LLM inference — demonstrating agentic reconnaissance, threat intelligence pipelines, and AI-native automation architecture.

[![N8N](https://img.shields.io/badge/N8N-Self--hosted-orange)](https://n8n.io)
[![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-blue)](https://ollama.ai)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## Overview

Two production-ready automation workflows built in N8N that combine external API orchestration, data merging/filtering, and local AI inference to deliver actionable security intelligence — with zero cloud LLM costs and full data sovereignty.

**Stack**: N8N (self-hosted) · Ollama (local LLMs) · REST APIs · JavaScript code nodes · SQLite persistence

---

## Architecture

```
┌─────────────────────┐     ┌─────────────────────┐
│  Bug Bounty Recon   │     │  Daily Security     │
│      Agent          │     │     Briefing        │
└──────────┬──────────┘     └──────────┬──────────┘
           │                           │
    ┌──────▼──────┐              ┌─────▼─────┐
    │ CRT.sh API  │              │  RSS Feed │
    │ HackerTarget│              │  Parsers  │
    └──────┬──────┘              └─────┬─────┘
           │                           │
    ┌──────▼──────┐              ┌─────▼─────┐
    │  Deduplicate│              │ Collect & │
    │   & Filter  │              │  Merge    │
    └──────┬──────┘              └─────┬─────┘
           │                           │
    ┌──────▼──────┐              ┌─────▼─────┐
    │  Quality    │              │  Ollama   │
    │    Gate     │              │ Summarize │
    └──────┬──────┘              └─────┬─────┘
           │                           │
    ┌──────▼──────┐              ┌─────▼─────┐
    │   Ollama    │              │   JSON    │
    │   Analyze   │              │  Output   │
    └──────┬──────┘              └───────────┘
           │
    ┌──────▼──────┐
    │   Output    │
    │   JSON      │
    └─────────────┘
```

---

## Workflow 1: Bug Bounty Recon Agent

### What it does
Accepts a target domain → queries **CRT.sh** and **HackerTarget** in parallel → deduplicates and filters subdomain results → gates on data quality (skips LLM call if zero results) → sends to local Ollama for attack-surface analysis → outputs structured JSON with risk scoring and recommended next steps.

### Design Decisions
- **Parallel HTTP fetching** with per-source error handling (rate limits or outages don't kill the flow)
- **Quality gate**: IF node checks `count > 0` before burning LLM tokens on empty data
- **Structured prompt engineering**: Forces Ollama to return valid JSON with `interesting_targets`, `tech_stack_guesses`, `risk_score`, `next_steps`
- **Branching logic**: Clean "no results" path vs. "analyze" path — both converge to a standardized output node

### Output Schema
```json
{
  "summary": "Recon complete for example.com",
  "subdomains_found": 42,
  "ai_analysis_raw": "{...}",
  "timestamp": "2026-06-15T12:34:56.789Z"
}
```

---

## Workflow 2: Daily Security Briefing

### What it does
Runs on a 24-hour schedule → fetches 5 security RSS feeds → validates each HTTP response → parses XML items → merges all feeds into a single collection → deduplicates and counts → sends combined corpus to Ollama for thematic summarization → saves JSON briefing to local disk.

### Feeds
| Source | URL |
|--------|-----|
| HackerOne Disclosed | `https://hackerone.com/hacktivity/rss?filter=type:disclosed` |
| PortSwigger Research | `https://portswigger.net/research/rss` |
| NVD Recent | `https://nvd.nist.gov/feeds/xml/cve/misc/nvd-rss.xml` |
| BugTraq | `http://seclists.org/rss/bugtraq.rss` |
| Krebs on Security | `https://krebsonsecurity.com/feed/` |

### Design Decisions
- **Feed health validation**: IF node filters on `statusCode === 200` — dead feeds are skipped, live feeds still deliver a briefing
- **Collect-then-summarize architecture**: Merge node aggregates all items *before* the LLM call, enabling cross-feed theme detection
- **Local file persistence**: Briefings saved as timestamped JSON to `~/.n8n/briefings/` — no cloud storage dependency
- **Scalable item limits**: Each feed capped at 5 items, total briefing bounded to prevent token overflow

---

## Setup

### Prerequisites
- [N8N](https://docs.n8n.io/hosting/installation/npm/) (self-hosted, npm install)
- [Ollama](https://ollama.ai/download) running locally on `localhost:11434`
- At least one model pulled: `ollama pull qwen3:8b` or `ollama pull deepseek-r1:latest`

### Installation
```bash
# 1. Start N8N
n8n start

# 2. Import workflows
n8n import:workflow --input=workflows/bug-bounty-recon-agent.json
n8n import:workflow --input=workflows/daily-security-briefing.json

# 3. Configure Ollama credential in N8N UI:
#    Settings → Credentials → New → Ollama API
#    Base URL: http://localhost:11434
#    Model: qwen3:8b

# 4. Test each workflow in the editor
```

---

## Screenshots

*(Add canvas screenshots here showing the node graphs)*

| Bug Bounty Recon Agent | Daily Security Briefing |
|:---:|:---:|
| *(recon canvas)* | *(briefing canvas)* |

---

## Why This Matters

This project demonstrates:
- **API orchestration**: Parallel external calls with error resilience
- **Fault-tolerant design**: Graceful degradation when sources fail
- **AI-native architecture**: Local LLM inference for zero-cost, zero-latency AI
- **Data engineering**: Merge-then-analyze patterns over naive per-item processing
- **Automation mindset**: Scheduled execution, structured output, actionable artifacts

---

## License

MIT

# Agent Skills for Small Business

> **AI agent skills that run a real business.** Not demos. Not toy projects.

This repository contains the AI agent skill library that powers **Say Yeah Coffee** — a real coffee shop in Beijing's 北小河公园. Since 2025, these skills have been producing actual commercial posters, WeChat articles, social media content, and operational decisions.

**Why this matters:** Most AI agent projects live in demo-land. This one ships. Every skill here is battle-tested against real-world constraints: Chinese social media platforms, offline printing requirements, budget-limited API costs, and a business that can't afford AI hallucinations that look real.

---

## What's Inside

| Skill | What It Does | Real Use Case |
|-------|-------------|---------------|
| `coffee-poster-design` | Commercial poster & course ad design | Barista training recruitment posters |
| `xiaohongshu-content` | 小红书 copy + image pair generation | Coffee shop marketing content |
| `wechat-oa-manager` | WeChat Official Account article pipeline | 公众号 publishing workflow |
| `cron-topic-monitor` | Automated topic monitoring + alerting | Industry trends, competitor tracking |
| `agent-cost-optimizer` | Multi-model cost routing + cache benchmarks | $0.0127 for 20-turn coding session |
| `office-document-agent` | Read/write Word/Excel/PPT via AI | Price lists, inventory, reports |
| `llm-council` | 5-agent debate framework for high-stakes decisions | Business strategy validation |
| `china-deploy-toolkit` | WSL + Docker + scraping under GFW | Mirror setup, anti-bot bypass |

---

## The Numbers

These aren't synthetic benchmarks. They're production data from running a coffee shop with AI agents:

| Metric | Value |
|--------|-------|
| Skills in active use | 8 core + 70+ utilities |
| AI coding session cost (Reasonix + DeepSeek prefix-cache) | **$0.013 for 20 turns** (94.7% cache hit) |
| Social media posts generated | 50+ published on 小红书/公众号 |
| Commercial posters designed | 30+ printed and distributed |
| Models used | DeepSeek V4-Pro, GPT-5.5, Claude Opus |

---

## Quick Start

Each skill is a standalone Markdown file that any AI coding agent (Claude Code, Codex, Cursor, Hermes) can load and execute.

```bash
git clone https://github.com/chensitrone/agent-skills-small-biz.git
```

**Using with Codex:**
```
/codex skill load skills/coffee-poster-design.md
"Design a barista training course poster for WeChat"
```

**Using with Claude Code:**
```
> Load skills/coffee-poster-design.md
> Design a recruitment poster for Say Yeah Coffee's summer barista course
```

---

## Why This Project Qualifies for OSS Support

1. **Ecosystem-critical role:** Bridges AI agent infrastructure with physical small business operations — a category almost entirely absent from open source.

2. **China-specific deployment knowledge:** WSL configuration, DeepSeek API optimization, GFW workarounds, and WeChat ecosystem integration — critical for the world's largest developer market.

3. **Production-proven cost models:** Real cost benchmarking data (94.7% cache hit at $0.013/session) directly contributes to making AI agents accessible to budget-constrained small businesses worldwide.

4. **180,000+ coffee shops in China alone** could theoretically benefit from agent-assisted operations. This project proves the model works.

---

## License

MIT — use it, fork it, run your own coffee shop with it.

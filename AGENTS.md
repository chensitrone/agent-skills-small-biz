# AGENTS.md — Agent Skills for Small Business

AI coding agents working on this repo should follow these rules.

## Context

This is a library of AI agent skills that power a real coffee shop (Say Yeah Coffee, Beijing). Skills are Markdown files consumed by AI coding agents (Claude Code, Codex, Cursor, Hermes).

## Principles

1. **Production-first.** Every skill here ships. No demo-only content.
2. **Chinese + English.** Primary market is China. Skills support both languages.
3. **Cost-aware.** Include cost estimates and model recommendations where relevant.
4. **No secrets.** Never commit API keys, phone numbers, or credentials.

## File Structure

```
skills/
  coffee-poster-design.md    — Commercial poster & recruitment ad design
  xiaohongshu-content.md     — 小红书 social media content generation
  wechat-oa-manager.md       — WeChat Official Account article pipeline
  cron-topic-monitor.md      — Automated topic monitoring & alerting
  agent-cost-optimizer.md    — Multi-model cost routing & caching strategy
  office-document-agent.md   — Word/Excel/PPT processing via AI
  llm-council.md             — 5-agent debate framework for decisions
  china-deploy-toolkit.md    — WSL + Docker + scraping under GFW
```

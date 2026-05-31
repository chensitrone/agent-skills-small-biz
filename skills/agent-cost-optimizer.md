---
name: agent-cost-optimization
description: Optimize Hermes/agent token spend and model routing by inspecting usage, moving routine work to cheaper models, and reserving premium models for high-leverage tasks.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [hermes, cost, tokens, model-routing, budget, profiles, cron]
---

# Agent Cost Optimization

Use this skill when the user says token usage, API spend, provider cost, or intermediary/中转站 costs are too high, or asks whether the model/team/profile ladder can be optimized.

## Core principle

Do not optimize blindly. First identify where tokens are going, then move routine/high-volume work to cheap-capable models and keep expensive models as escalation paths.

For Chen's current preference, DeepSeek V4-class models are the default cost-saving tier, while premium GPT/Claude-style models should be used only for hard judgment, final review, architecture, or failure recovery.

## Workflow

1. **Inspect live configuration**
   - Read active profile `config.yaml` and root/profile configs.
   - Check main `model`, `delegation`, `auxiliary`, `compression`, and any cron model overrides.
   - Scrub API keys before reporting.

2. **Inspect recent usage**
   - Run `hermes insights --days 7` and, when relevant, `hermes -p <profile> insights --days 7`.
   - Look for:
     - model token share;
     - platform share, especially gateway/WeChat long sessions;
     - tool hotspots such as `vision_analyze`, browser, web extraction, skill loads;
     - notable long sessions.

3. **Identify high-cost task classes**
   - Image/poster work often burns tokens through repeated prompt iteration, vision QA, long design skills, and tool loops.
   - Cron jobs can silently spend premium-model tokens if they inherit the expensive default model.
   - Long gateway conversations can become the dominant cost due to preserved context and repeated tool outputs.

4. **Apply low-risk routing changes**
   - Make the daily/default chat model a cheaper strong model, e.g. `deepseek-v4-pro`.
   - Use `deepseek-v4-flash` for rough drafts, batch summaries, simple monitoring, and low-stakes cron work.
   - Reserve expensive models (`gpt-*`, Claude Opus/Sonnet, etc.) for:
     - final commercial review;
     - hard architecture decisions;
     - difficult debugging after cheaper models fail;
     - high-stakes visual/business judgment.
   - Set explicit model overrides on recurring cron jobs so they do not inherit a premium default.

5. **Optimize poster/image workflows**
   - First finalize copy and layout strategy with a cheap text model.
   - Generate only 1-2 image variants before reviewing.
   - Run vision QA once near the end for concrete checks: exact text, phone, prices, address, face/identity, mobile readability.
   - Avoid multi-round premium-model + vision loops unless the artifact is commercially important.

6. **Verify**
   - Re-run config display to confirm active model/provider.
   - For gateway sessions, remind user that config changes may need `/restart` or a fresh session to take effect.
   - Re-run insights after 1-3 days to confirm token shift.

## Cron update pitfall

When using cron update tools/CLI, avoid sending empty fields that may clear prompt/name/skills/deliver settings. If updating only the model, preserve the schedule and check the resulting job. If the job loses metadata, immediately restore:

- name;
- prompt;
- skills;
- deliver target;
- enabled toolsets;
- schedule;
- model/provider override.

## Reporting format for Chen

Keep it concise and practical:

1. conclusion first: where the cost is going;
2. numbers: total tokens, model share, platform share;
3. action already taken;
4. recommended ladder;
5. restart/follow-up step.

Avoid abstract model benchmarks unless they change the routing decision.

## Related reference

See `references/hermes-budget-triage.md` for a session-derived example of diagnosing high token usage and moving the default route from a premium intermediary model to DeepSeek V4 Pro.

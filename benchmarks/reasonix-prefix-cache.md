# DeepSeek Prefix-Cache Cost Analysis — Production Benchmark

Test date: 2026-05-31
Project: ListGenius (Next.js 16 + Supabase + DeepSeek)
Model: deepseek-v4-pro, editMode: review

## Test 1: Single-file edit (footer links)

| Metric | Value |
|--------|-------|
| Task | Add Privacy Policy / Terms links to landing page footer |
| Turns | 5 |
| Cache hit | 67,072 tokens |
| Cache miss | 13,435 tokens |
| Output | 733 tokens |
| **Hit rate** | **83.3%** |
| **Cost** | **$0.0068** |
| Est. no-cache | ~$0.036 |
| **Savings** | **~81%** |

Result: ✅ Correct SEARCH/REPLACE, no full-file rewrite, proper `<a>` vs `<Link>` choice.
Pitfall: First attempt failed — user didn't know `/apply` was required in review mode.

## Test 2: Multi-file batch (3 tasks)

| Metric | Value |
|--------|-------|
| Tasks | Footer→layout.tsx, 404 page (new), dashboard email display |
| Turns (this run) | 15 |
| Cache hit | 253,568 tokens |
| Cache miss | 4,429 tokens |
| Output | 3,321 tokens |
| **Hit rate** | **~98.3%** |
| **Cost (this run)** | **$0.0059** |
| Est. no-cache | ~$0.11 |
| **Savings** | **~94.6%** |

Result: ✅ All 3 tasks correct, no collateral damage, new file created at correct path.

## Full session aggregate

| Metric | Value |
|--------|-------|
| Total turns | 20 |
| Total cache hit | 320,640 tokens |
| Total cache miss | 17,864 tokens |
| Total output | 4,054 tokens |
| **Hit rate** | **94.7%** |
| **Total cost** | **$0.0127** |
| Est. no-cache total | ~$0.15 |
| **Overall savings** | **~91.6%** |

## Key insights

1. **Hit rate climbs with session length.** 83% → 98% as the session grew from 5 to 20 turns.
2. **Multi-file tasks are fine.** Reasonix navigated 3 distinct tasks (edit + create + edit) without confusion.
3. **`editMode: review` is the #1 UX pitfall.** The agent proposes correct edits but silently waits for `/apply`. New users need to be taught this flow.
4. **Cost is effectively noise-level.** $0.013 for 20 turns of real coding work. The DeepSeek API bill for this session is below the minimum billing threshold.
5. **Not a Hermes replacement.** Reasonix is terminal-only, coding-only. Hermes remains the multi-platform coordinator.

## When to use Reasonix vs Hermes

| Scenario | Tool |
|----------|------|
| Interactive coding session, long session, same project | Reasonix |
| Quick one-shot code edits from WeChat | Hermes (via misc profile) |
| Multi-project, cron jobs, messaging, general agent | Hermes |
| Cost-sensitive coding (tight budget) | Reasonix |
| Need multi-model fallback (OpenAI/Claude) | Hermes |

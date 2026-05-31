---
name: content-creator
description: "Create marketing copy, social media posts, blog articles, and promotional content in Chinese across platforms (WeChat, 小红书, 抖音, 朋友圈)."
version: 1.0.0
author: Hermes Agent
## 🚨 红灯自检（Agent 执行后必答）

每次使用本 skill 完成后，自问以下 3 题。任一答案为「否」= skill 未生效，需立即修正：

1. 产出是否避开了所有高风险黑名单？（是/否）
2. 是否在任何环节触发了失败模式？（是/否）
3. 产出是否符合「可信商业物料」标准？（是/否）


---

# Content Creator

Generate platform-optimized content for Chinese social media and marketing channels. Covers copywriting, headlines, and full posts.

Reference: `references/real-person-course-poster-shoot-brief.md` gives a reusable shot list and poster structure for real-person course/service posters.
Reference: `references/local-coffee-shop-growth-test.md` captures Chen's local coffee-shop growth test pattern: activity execution pack + Xiaohongshu exposure + soft training enrollment + in-store feedback loop.
Reference: `references/xiaohongshu-real-photo-rescue-workflow.md` captures the Image 2 workflow for turning imperfect real café photos into a Xiaohongshu-ready publishing package while preserving authentic place identity.

## When to use

- Writing social media posts (朋友圈, 小红书, 抖音, 公众号)
- Creating marketing/sales copy
- Drafting announcements or product descriptions
- Writing blog articles or newsletters

## ⚠️ 高风险行动黑名单

以下行为绝对禁止。违规则产出不可发布或破坏品牌信任。

1. **禁止编造数据/案例/证言** — 不可虚构「某用户反馈」「数据显示」「据统计」。所有引用必须有真实来源。
2. **禁止制造虚假紧迫感** — 不可写「最后 3 小时」「仅剩 2 个名额」除非真实限量。假紧迫感损害长期信任。
3. **禁止使用 AI 套话八股** — 不可用「在当今时代」「综上所述」「值得注意的是」「想必大家都有」。这些词直接暴露 AI 来源。
4. **禁止聊天痕迹泄漏** — 不可将「我们刚才讨论的」「如你所知」「前面提到的」带进公开发布内容。
5. **禁止小红书使用违禁词** — 不可写「最好」「第一」「国家级」「最XX」无证据支撑。平台审查会限流或删帖。
6. **禁止招生海报使用非真人讲师** — 若推销陈思彤/Say Yeah Coffee 课程，必须用真实照片或不出现人像。不可虚构 AI 讲师。
7. **禁止一张海报塞所有信息** — 画面过载=廉价=不可读。每张海报最多三层信息：标题→卖点→联系方式。

## Platform-specific formats

### 朋友圈 (WeChat Moments)
- 140-280 chars, informal/personal tone
- Use emoji sparingly (2-4 per post)
- Start with a hook or question
- Include a clear CTA if promoting
- Line breaks every 2-3 sentences

### 小红书 (RED/Xiaohongshu)
- Title: 20 chars max, include keywords + emoji
- Body: scannable, bullet points preferred
- 3-5 hashtags at end
- Friendly, authentic tone
- Add "收藏" and "点赞" CTAs subtly

### 抖音 (Douyin)
- Caption: 50-100 chars
- First line = hook
- Use trending hashtags
- Conversational, energetic tone

### 公众号 (WeChat Official Account)
- Title: 15-25 chars, curiosity-driven
- Structure: hook → body → summary → CTA
- Subheads every 3-4 paragraphs
- 800-2000 words typical

## Content formula: PAS (Problem-Agitate-Solution)

1. **Problem**: State the pain point
2. **Agitate**: Amplify why it matters
3. **Solution**: Present your offering

## Content formula: AIDA (Attention-Interest-Desire-Action)

1. **Attention**: Hook in first line
2. **Interest**: Build curiosity
3. **Desire**: Show benefits
4. **Action**: Clear CTA

## Tone guidelines

| Channel | Tone | Formality | Emoji |
|---------|------|-----------|-------|
| 朋友圈 | Personal, warm | Low | 2-4 |
| 小红书 | Authentic, helpful | Low-Med | 3-5 |
| 抖音 | Energetic, bold | Low | 2-3 |
| 公众号 | Professional, insightful | Med-High | 0-2 |
| 促销文案 | Urgent, benefit-driven | Med | 3-5 |

## AI image/poster generation workflow

When the task is to create marketing posters with AI image tools, choose the workflow by commercial risk:

1. **Text-heavy posters**: prefer deterministic layout (HTML/Pillow/SVG) for exact copy, or use AI only for background/style. AI image generation may preserve visual style but can rewrite, drop, or hallucinate text during edits.
2. **Real-person course/service posters**: use the real photo as the primary asset. If doing style transfer, treat it as a secondary "brand/art" variant; keep a photo-real version available for trust.
3. **Multi-image reference editing**: if the image API changes the whole layout instead of local edits, compress references and retry once; if it still rewrites the design, stop and switch to manual layout/compositing rather than chasing prompts.
4. **Always run visual QA** before delivery: check recognizability of the real person, exact phone/address, prices, course names, table content, and whether CTA/contact remains readable on mobile.

Pitfall: Global style transfer can make a poster look more premium while reducing "this is really me" trust. For招生, do not let style polish override recognizability.



Workflow:
1. Clarify the use case: is this for招生/获客, brand atmosphere, or decoration? For招生, authenticity outranks style.
2. If the poster implies a specific teacher/instructor, use the real person's photo as the anchor. Do **not** keep iterating on AI-generated people that merely resemble the user; a non-real instructor image damages trust.
3. If current photos are weak, stop image-generation iteration and request/plan a minimal shoot:
   - teacher identity shot: half-body, front or 45°, face clear, looking at camera, coffee bar/training background;
   - action shot: hand brew/latte art/extraction, 45° side angle, face still visible;
   - venue/training scene: bar, machines, tools, or mock students practicing.
4. Build the poster around: real person + real venue + clear offer + price + CTA/contact. Style (vintage, premium, etc.) is secondary.
5. For coffee-course posters specifically, preserve: course names/prices, duration, real-store training claim, phone, address, and instructor identity.

Pitfall: “Good-looking AI poster” can be commercially wrong. If the user's scenario is selling a course taught by themselves, an AI face that is not recognizably them is not acceptable even if the design looks polished.

## Anti-patterns (avoid)

- ❌ AI-sounding phrases: "在当今时代", "综上所述", "值得注意的是"
- ❌ Fake urgency: "最后3小时", "仅剩2个名额" (unless true)
- ❌ Template openings: "大家好我是...", "今天给大家分享..."
- ❌ Over-promising: "保证月入过万", "100%有效"
- ❌ Keyword stuffing in 小红书
- ❌ Walls of text on 朋友圈
- ❌ 公关稿语气 — 不堆概念，不制造虚假紧迫感
- ❌ 聊天痕迹 — 不把\"我们刚才讨论的\"\"如你所知\"带进公开内容
- ❌ 模板文 — 不用\"想必大家都有这样的困扰...\"式万能开头

## Tone preferences for Chinese social media

Per SOUL.md collaboration principles, all public-facing content must:
- Read like a real person wrote it, not a PR department
- Avoid concept-stuffing and manufactured urgency
- Not carry internal discussion tone into public content
- Not retain chat traces ("刚才", "如你所说")
- Not use unverified facts as established truth

## 🪜 失败模式与恢复树

每种失败模式遵循：**症状识别 → 根因判断 → 恢复步骤 1 → 恢复步骤 2 → 何时放弃此路径**。

### 1. 内容被平台限流/删除

- **症状**：小红书笔记发出后阅读量 < 50，或提示「内容违规」
- **根因**：包含违禁词（最好/第一/国家级/最XX），或图片含敏感元素
- **恢复 1**：逐字排查标题和正文，替换所有违禁词为安全替代词（「很好」「优质」「业内认可」）
- **恢复 2**：删除重发，隔 1 小时，换封面图——部分限流是针对图片的
- **放弃标志**：3 次重发均限流 → 内容本身涉敏，放弃此选题

### 2. 朋友圈文案零互动

- **症状**：朋友圈发出 2 小时后零赞零评
- **根因**：文案太长/太像广告/缺少个人感
- **恢复 1**：缩到 140 字以内，去掉所有促销话术，换成个人故事或观察
- **恢复 2**：配真实照片而非设计图，朋友圈算法和读者都对真实照片互动率更高
- **放弃标志**：连续 5 条零互动 → 发布频率过高或内容与朋友圈关系不匹配

### 3. AI 味被读者识别

- **症状**：评论/私信中说「这是 AI 写的吧」「好机器人」
- **根因**：出现了 AI 套话（在当今时代/综上所述/值得注意的是）或段落结构过于整齐
- **恢复 1**：加载 `humanizer` skill 全文重写，重点去掉过渡词、八股句式、完美三段式结构
- **恢复 2**：插入一条具体的个人经历或一个不完美的细节（不完整句子、口语化转折）
- **放弃标志**：humanizer 后仍被识别 → 内容类型不适合纯 AI 辅助，需要真人作者深度介入

### 4. 招生文案零转化

- **症状**：海报/文案发出后无人私信咨询课程
- **根因**：信息层级混乱（读者看不清价格/时间/地点）或信任信号缺失（无真人讲师）
- **恢复 1**：重构信息层级——价格和上课地点放在视觉中心，不是藏在底角
- **恢复 2**：换上真实讲师照片/培训现场照片，删掉 AI 生成的场景图
- **放弃标志**：换照片+调层级后仍零转化 → 可能不是文案问题，是价格/课程定位/渠道问题

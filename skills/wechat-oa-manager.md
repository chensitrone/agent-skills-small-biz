---
name: wechat-official-account
description: "Create and manage WeChat Official Account (公众号) content: articles, cover images, content strategy, and cold-start growth tactics."
version: 1.0.0
author: Hermes Agent
## 🚨 红灯自检（Agent 执行后必答）

每次使用本 skill 完成后，自问以下 3 题。任一答案为「否」= skill 未生效，需立即修正：

1. 产出是否避开了所有高风险黑名单？（是/否）
2. 是否在任何环节触发了失败模式？（是/否）
3. 产出是否符合「可信商业物料」标准？（是/否）


---

# WeChat Official Account (公众号)

Create professional WeChat Official Account articles with proper formatting, cover images, and growth strategy. Covers both content creation and account operations.

## When to use

- Writing a 公众号 article
- Creating a cover image for 公众号
- Planning content calendar
- Cold-starting a new 公众号 (新号从零起步)
- Automating daily/weekly content from existing data sources (e.g., cron info monitor)

## ⚠️ 高风险行动黑名单

以下行为绝对禁止。违规则产出不可发布或破坏账号信任。

1. **禁止跳过人工审校直接发布** — AI 生成的草稿必须经人工过目确认。事实错误、敏感词、语气不当的代价远大于省下的几分钟。
2. **禁止使用 watermark 图库照片** — 封面图和小图会放大水印，直接暴露非原创。用 AI 生成或自己拍摄。
3. **禁止使用 Markdown 表格** — 公众号编辑器不支持 Markdown 表格渲染。用纯文本列表或图片代替。
4. **禁止在严肃文章中使用动图** — 行业分析、深度文章中的 GIF 破坏专业感。
5. **禁止标题超过 25 字** — 折叠显示只露出前 13-15 字，超长标题=无效标题。
6. **禁止使用「minimalist / geometric / clean design」生成封面图** — 这些 prompt 产生 7-8/10 AI 感，用户已明确拒绝。必须用纪实摄影风格。
7. **禁止发布后改动封面图** — 公众号不支持替换已发布封面。发布前必须确认封面无误。
8. **禁止草稿存放超过 24 小时** — 编辑器会丢失长时间未操作的草稿内容。写完即发或导出备份。

## Article Structure

### Title (标题)
- **15-25 chars** — 公众号折叠显示，前 13 字决定点击率
- Use curiosity gap: promise value without giving everything away
- Numbers work: "3个", "2026年", "每天"
- Bad: "今日咖啡行业资讯汇总" / Good: "库迪涨价了，9.9元咖啡时代正式终结"

### Opening (开头)
- First 3 lines visible in feed preview — must hook
- Options: surprising fact, question, contradiction, story
- Don't waste first line on "大家好我是XX"

### Body (正文)
- Subheads (副标题) every 3-4 paragraphs
- Paragraphs: 2-4 sentences max, leave blank lines
- Bold key phrases for scanability
- 800-2000 words for depth, 300-600 for quick reads
- Include data/citations to build credibility

### Ending (结尾)
- Summary (可选)
- CTA: "关注获取每日早报" / "转发给需要的朋友"
- QR code / follow guide

## Cover Image (封面图)

- Size: 900×383 px (2.35:1 ratio)
- Small cover (朋友圈转发显示): 200×200 px crop from center
- Use gpt-image-2 or Pillow to generate
- Keep text in center 200×200 area (朋友圈缩略图可见区域)
- Dark/contrast backgrounds perform better

### ⚠️ 降 AI 感是硬需求

**默认的干净/几何风格 prompt 会产生 7-8/10 的 AI 感，用户明确拒绝。** 必须用纪实摄影/纪录片风格 prompt。

| 技巧 | 效果 | prompt 关键词 |
|------|------|-------------|
| 指定相机/镜头 | 增加真实感 | "shot on Fujifilm X-T5 23mm f2" / "Sony A7III 50mm" / "iPhone without filters" |
| 加入不完美 | 破「完美构图」 | "slightly underexposed", "natural lens flare", "motion blur on hands" |
| 纪实风格 | 去摆拍感 | "documentary style", "photojournalism", "unposed", "candid" |
| 生活化元素 | 增加烟火气 | "coffee stains on table", "crumbs", "folded receipt", "weathered hands" |
| 禁用词汇 | 避免 AI 默认审美 | 不要 "minimalist", "geometric", "clean design", "modern professional" |

### 已验证的封面图 prompt（AI 感约 4-5/10）

```
A real photograph of a busy coffee shop counter during morning rush, 
barista hands working espresso machine, steam rising, natural window light, 
shot on Fujifilm X-T5, 23mm f2, unposed, documentary style, 
slight motion blur on hands, authentic cafe chaos
```

详细 prompt 库见 `references/image-prompts.md`。
验证工作流见 `references/image-prompts.md`（含 Kimi Vision 自评方法）。

## Formatting Rules

### ✅ DO
- 16-18px font for body
- #333-#555 text color
- 1.75x line height
- 2em paragraph spacing
- Single emoji as bullet points
- Bold for emphasis (not all-caps)

### ❌ DON'T
- Multiple font sizes in one article
- Background colors on text
- More than 3 colors
- Animated GIFs in serious articles
- Watermarked stock photos
- Markdown tables (公众号编辑器不支持)

## Content Types

| Type | Frequency | Length | Best for |
|------|-----------|--------|----------|
| 日报/早报 | Daily | 300-600字 | 情报推送 |
| 深度分析 | Weekly | 1500-2500字 | 建立专业形象 |
| 榜单/盘点 | Weekly | 500-1000字 | 传播裂变 |
| 教程/指南 | Biweekly | 1000-2000字 | 沉淀粉丝 |
| 行业评论 | Weekly | 800-1200字 | 观点输出 |

## 从零冷启动 (0→500粉丝)

### Phase 1: 内容库存 (Week 1-2)
- 写 5-7 篇高质量文章，不急着推广
- 每篇聚焦一个具体问题（不是泛泛而谈）
- 公众号名字 + 简介改到满意

### Phase 2: 种子用户 (Week 3-4)
- 朋友圈发文章截图 + 引导关注
- 在相关微信群分享（不要硬推，回答问题时自然引用你的文章）
- 知乎/小红书回答相关问题时，文末引导关注公众号
- 目标：前 100 粉丝

### Phase 3: 内容飞轮 (Month 2+)
- 固定更新节奏（如每周二/四/六更新）
- 文章末尾引导转发
- 互推（找同量级公众号互相推荐）
- 搜一搜优化（标题含关键词，内容原创度高）

### 现实预期 (Realistic Timeline)

| Timeline | Followers | Method |
|----------|-----------|--------|
| Month 1 | 0-100 | 朋友圈 + 群分享 |
| Month 3 | 100-500 | 平台引流 + 口碑 |
| Month 6 | 500-2000 | 搜一搜 + 互推 |
| Year 1 | 2000-5000 | 内容复利 |

**关键认知：** 公众号不是流量平台，是信任平台。100 个精准粉丝 > 1000 个路人。慢是正常的。

## 自动化工作流

For daily content (e.g., coffee morning brief):

```
Cron Job (资讯采集) → Skill Pipeline (格式化) → 
→ 公众号文章草稿 → 人工审校 → 发布
```

The cron-info-monitor skill output can be fed into a 公众号-formatted article with:
- Expanded sections (not just bullet points)
- Context/background added
- Cover image auto-generated
- CTA footer appended

## 排版工具推荐

- **订阅号助手 App**: 手机端发布
- **135编辑器 / 秀米**: 富文本排版
- **Markdown Here**: 用 Markdown 写，一键转换
- **公众号后台**: 原生编辑器

## 🪜 失败模式与恢复树

每种失败模式遵循：**症状识别 → 根因判断 → 恢复步骤 1 → 恢复步骤 2 → 何时放弃此路径**。

### 1. 低打开率（标题失败）

- **症状**：文章发出 24 小时打开率 <5%，朋友圈转发极少
- **根因**：标题太泛/太长/无好奇心缺口，或推送时间不对
- **恢复 1**：检查标题是否符合「前 13 字决定点击」原则。对照 Bad/Good 案例重写标题——必须有具体数字或反常识结论
- **恢复 2**：改推送时间到早 8:00-8:30 或晚 20:00-21:00（公众号打开高峰）
- **放弃标志**：同一主题 3 篇均低打开 → 选题方向可能不匹配目标读者，换选题

### 2. 低读完率（开头失败）

- **症状**：打开率高但读完率 <30%，大量读者在前 3 行流失
- **根因**：开头写了「大家好我是XX」或泛泛背景介绍，没有钩子
- **恢复 1**：删除前 3 行，换成 surprise fact / 矛盾 / 故事。测试 3 个版本的开头
- **恢复 2**：全文缩到 600 字以内，段落压到 2-3 句，增加副标题密度
- **放弃标志**：读者仍流失 → 正文信息密度不足或与标题承诺不匹配

### 3. AI 味太重（风格失败）

- **症状**：读者反馈「像 AI 写的」「太丝滑」，转发/收藏率低
- **根因**：结构化八股（首先/其次/综上所述）、零停顿零瑕疵、数据罗列无观点
- **恢复 1**：加载 `humanizer` skill 全文重写——去过渡词、加口语化断句、插入个人经验
- **恢复 2**：删掉 20% 的内容（挑最「正确但无用」的段落），留白给读者思考空间
- **放弃标志**：humanizer 后仍 AI 味 → 需要真人作者注入观点，AI 无法替代

### 4. 封面图像 AI 模板（视觉失败）

- **症状**：封面图看起来像 Canva 模板或 AI 默认审美，AI 感 7-8/10
- **根因**：prompt 中包含了「minimalist / geometric / clean design / modern professional」
- **恢复 1**：切换到纪实摄影 prompt 模板——指定相机型号、镜头光圈、纪录片风格、自然瑕疵
- **恢复 2**：若纪实仍偏干净 → 加入「slightly underexposed, natural lens flare, coffee stains, weathered hands」
- **放弃标志**：3 代仍 AI 味 → 用真实照片作底图，AI 仅做局部调色/加文字

### 5. 发布后发现问题（操作失败）

- **症状**：发布后发现标题错字、封面不对、内容有误
- **根因**：跳过人工审校，或草稿存放超 24 小时导致编辑器丢失内容
- **恢复 1**：标题可改 3 个字以内——只改最致命的错字
- **恢复 2**：内容错误 → 发布「更正声明」短文，在原文评论区置顶更正
- **恢复 3**：封面图无法替换 → 接受损失，下次发布前强制确认封面
- **放弃标志**：错误严重到必须撤回 → 删除原文，重写后重新发布，并在新文中坦诚说明撤回原因

### 6. 无留言互动（互动失败）

- **症状**：文章发出后零留言、零「在看」、零转发
- **根因**：新号无留言功能（2018 年后注册）+ 内容没有引发讨论的钩子
- **恢复 1**：在「阅读原文」挂一个问卷/讨论链接，替代留言功能
- **恢复 2**：文末加开放式问题引导读者在朋友圈转发时附言
- **放弃标志**：连续 5 篇零互动 → 内容选题可能太窄或太浅，重新定位目标读者

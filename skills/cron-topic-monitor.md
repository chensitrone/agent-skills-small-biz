---
name: cron-info-monitor
description: 搭建 cron 定时情报监控 bot — 发现数据源、配置 cron job、设计推送 prompt、格式化输出。适用于自媒体热点监控、竞品追踪、行业动态等场景。
## 🚨 红灯自检（Agent 执行后必答）

每次使用本 skill 完成后，自问以下 3 题。任一答案为「否」= skill 未生效，需立即修正：

1. 产出是否避开了所有高风险黑名单？（是/否）
2. 是否在任何环节触发了失败模式？（是/否）
3. 产出是否符合「可信商业物料」标准？（是/否）


---

# Cron 情报监控 Bot

用 cron job + web 工具搭建自动化信息监控和推送服务。

## 触发条件

- 用户要搭建每日/定时信息推送
- 用户要监控热点话题、竞品动态、行业新闻
- 用户需要"xxx早报""xxx日报"类自动化服务

## ⚠️ 高风险行动黑名单

以下行为绝对禁止。违规则 bot 输出无效或损害用户信任。

1. **禁止编造或篡改采集数据** — 数据源挂了就标注「数据暂未获取」，不可杜撰。bot 的信用=数据的准确性。
2. **禁止推送未格式化的原始数据** — 所有输出必须经过 content-creator 风格规范处理。禁止 Markdown 表格、AI 八股句、公关稿语气。
3. **禁止修改 config.yaml 后声称「改好了」而不重启 gateway** — cron scheduler 跑在 gateway 进程里，改配置不重启=白改。
4. **禁止在用户抗拒时继续施压推广** — 朋友圈/私聊推广的触发条件是用户点头。被拒绝就换渠道，尊重社交判断。
5. **禁止创建没有 `enabled_toolsets` 限额的 cron job** — 情报类 job 只需 `["web", "terminal"]`。全量工具集是安全风险。
6. **禁止不验证就跑 cron job** — 每次创建或修改后必须 `cronjob action=run` 手动触发一次，看输出结果再确认。

## 数据源发现

### 优先用聚合平台

[tophub.today](https://tophub.today) 聚合了国内主流平台热榜，比直接爬各平台更稳定：

| 平台 | URL | 说明 |
|------|-----|------|
| 微博热搜 | `https://tophub.today/n/KqndgxeLl9` | TOP50 + 热度值 |
| 抖音热榜 | `https://tophub.today/n/K7GdaMgdQy` | TOP50 + 热度值 |
| 抖音总榜 | `https://tophub.today/n/DpQvNABoNE` | 全类目 |
| 头条热榜 | tophub.today 有对应页面 | 待验证具体 URL |
| 百度热搜 | tophub.today 有对应页面 | 待验证具体 URL |

### 验证步骤

1. 用 `web_extract` 抓取候选数据源，确认返回的数据结构、字段、更新时间
2. 如果数据源不稳定（返回空/超时），换备选源
3. 优先选择有具体数值（热度值、排名）的源，方便 AI 做判断

### 对于没有实时榜单的数据源

小红书、知乎等无公开实时榜单，改用 `web_search` 定期搜索：
- 搜索 "平台名 热门话题 日期"
- 搜索 "平台名 新规 算法 变化"
- 结果作为补充，不保证完整性

## Cron Job 配置

### 基本模板

```yaml
action: create
name: "服务名称"
schedule: "0 8 * * *"        # cron 表达式
repeat: forever
deliver: origin               # 推送回对话来源
enabled_toolsets: ["web", "terminal"]  # 最小权限
```

### Schedule 常用值

- `0 8 * * *` — 每天早上 8:00
- `0 8,18 * * *` — 每天 8:00 和 18:00
- `0 8 * * 1` — 每周一早 8:00
- `0 8 1 * *` — 每月 1 号早 8:00

## Prompt 设计原则

### 必须包含的内容

1. **明确的数据源和抓取步骤**（URL、提取范围、失败处理）
2. **输出格式规范**（分块、emoji、列表、字数限制）
3. **失败降级策略**（某个源挂了怎么办）
4. **禁止编造数据**（重要！）

### 输出格式注意事项

微信环境：
- ❌ 不用 Markdown 表格（微信不支持）
- ✅ 用 emoji + 分行列表
- ✅ 简洁，一屏能看完
- ✅ 中文，口语化但不啰嗦

### 降级策略模板

```
如果某个数据源抓取失败，标注"数据暂未获取"并仅输出成功获取的部分。
不要编造数据。
```

## 验证与迭代

1. 创建后用 `cronjob action=run` 手动触发一次，立即看效果
2. 根据首次输出调整格式、数据范围、推送时间
3. 稳定后不再频繁修改

## 故障排查

### 多个 cron job 同时报 error

当 `cronjob action=list` 显示大量 job 的 `last_status: error`（尤其是没有 model override、`model: null` 的 job），优先检查模型配置：

```bash
hermes config show | grep -A5 "Model:"
```

**最常见根因：`config.yaml` 里 `model.name` 和 `model.base_url` 不匹配。**

例如：
- ❌ `name: gpt-5.5` + `base_url: https://api.deepseek.com` → DeepSeek 不认识 `gpt-5.5`，API 返回 4xx
- ✅ `name: deepseek-v4-pro` + `base_url: https://api.deepseek.com` → 正确

### 验证 API 是否通

直接用 curl 测试，排除 Hermes 层面的问题：

```bash
curl -s -X POST https://api.deepseek.com/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $API_KEY" \
  -d '{"model":"deepseek-v4-pro","messages":[{"role":"user","content":"say ok"}],"max_tokens":10}'
```

### 配置修改后生效

修改 `config.yaml` 后，cron scheduler 运行在 gateway 进程内，**必须重启 gateway** 才能加载新配置：

```bash
hermes gateway restart    # systemd/launchd 安装模式
# 或手动杀进程重启（WSL foreground 模式）
```

重启后 `cronjob action=run <job_id>` 手动触发验证。

### 区分模型错误和推送错误

- `last_status: error` 但 `last_delivery_error: null` → 大概率是 API/模型问题
- `last_delivery_error` 有内容（如 DNS 解析失败）→ 网络/推送渠道问题，模型可能正常

## Skill 驱动模式（推荐替代 raw prompt）

**核心理念：** 一次跑通 → 沉淀为 Skill → 换行业成本近零。不要让 cron prompt 成为写死的一坨文字。

### Cron Job 引用 Skill

取代 raw prompt，让 cron job 加载 Skill：

```yaml
# cronjob 配置要点
skills: ["cron-info-monitor", "content-creator"]   # 加载 Skill，不写 raw prompt
prompt: "使用 cron-info-monitor 技能生成今日早报。步骤：1.采集 2.存档 3.深度提取 4.格式化 5.存档成品。"
```

Skill 引用后，prompt 只需描述**今天要干什么、以什么顺序**，具体怎么做由 Skill 定义。

### 五阶段流水线

```
信息采集 (web_search) 
  → 原文存档 (write raw → data/{project}/raw/日期.md)
  → 深度提取 (web_extract 挖 1-2 篇原文)
  → 格式化输出 (引用 content-creator 风格规范)
  → 成品存档 (write final → data/{project}/reports/日期.md)
```

**存档的价值：**
- 历史数据可以做趋势分析
- 可以生成周报/月报（聚合 raw 数据）
- 万一推送失败，数据不丢
- 方便以后回溯「那天早报写了什么」

### 数据目录约定

```
~/.hermes/profiles/misc/data/
├── {project}/
│   ├── raw/          # 原始抓取数据（每天一份）
│   └── reports/      # 格式化成品（每天一份）
```

## 辅助内容生成

### content-creator 集成

推送内容必须像真人写的，不用 AI 腔。引用 `content-creator` skill 可确保：
- 禁用公关稿语气（不堆概念、不制造虚假紧迫感）
- 禁用模板文（"大家好我是...""想必大家都有..."）
- 禁用 AI 痕迹（"综上所述""值得注意的是""在当今时代"）
- 每条标注信息来源

### MCP 工具扩展监控能力

已安装的 MCP 可以增强情报监控：

| MCP | 用途 | 场景 |
|-----|------|------|
| bibigpt/video-summarizer | 视频内容摘要 | 抖音/小红书/B站视频趋势分析 |
| hamid-vakilzadeh/mcpsemanticscholar | 学术论文搜索 | 行业研究、技术趋势论文 |
| ajtruex/mcp-obsidian-streamable-http | 笔记管理 | 早报存档到 Obsidian |

MCP 安装方式：`echo "n" | npx -y @smithery/cli@latest mcp add <server> --client claude`，
然后在 config.yaml 的 `mcp_servers` 下配置 HTTP endpoint。

## 行业选择：先匹配现有渠道，再搭产品

**核心原则：产品方向必须匹配用户已有的社交网络，而不是先造产品再建渠道。**

- 先问用户微信好友/群聊主要集中在哪个行业
- 如果用户选的行业和实际人脉不匹配，立刻指出并要求重新选择
- 示例：用户想做"自媒体人情报"，但微信好友全是咖啡行业 → 应该做咖啡情报而不是自媒体

## 推广渠道选择（重要：先问用户能否接受）

Bot 搭建完成后，**先确认用户对自己社交圈的感受，再推荐渠道**。不要默认推私聊。

### 渠道判断

| 渠道 | 适用场景 | 不适用场景 |
|------|---------|-----------|
| 私聊 1v1 | 关系铁、不怕被拒绝 | 用户觉得"廉价/像推销" |
| 朋友圈分享 | 需要体面分发，保持专业形象 | 用户朋友圈里没目标人群 |
| 社群渗透 | 已经在相关微信群 | 进群需要审核/观察期 |
| 小红书内容 | 想长期积累精准粉丝 | 起步慢，需要持续创作 |

### 朋友圈推广策略（私聊的替代方案）

当用户拒绝私聊时，推荐朋友圈路径：
1. 用户自己收到早报 → 挑选有价值的内容 → 发朋友圈「分享行业信息」
2. 文案定位为「专业分享」而非「产品推销」
3. 感兴趣的人会主动扣 1，自然筛选精准用户
4. 拉群后统一推送，体面且可持续

### 朋友圈话术模板

```
☕ 今日咖啡行业速报

📈 [核心新闻一句话]
💰 [行情关键数据]
🔥 [趋势亮点]

每天自动汇集，省掉刷资讯的时间。感兴趣的朋友扣 1，拉你进早报群。
```

### 定价策略

| 阶段 | 价格 | 目的 |
|------|------|------|
| 第一周 | 免费 | 种子用户测试反馈 |
| 第二周起 | 19.9/月 | 验证付费意愿 |
| 稳定后 | 29.9/月 或 199/年 | 正式定价 |

定价低于一杯咖啡 — 决策成本近零。
不给长篇介绍 — 目标人群很忙，两行内说清价值。

### 执行提示

- 给出话术后，加一句明确指令："现在打开微信，发给 X 个人。5 分钟的事。"
- **但如果用户表示抗拒（觉得廉价、太晚不想发等），不要继续施压。** 切换渠道或让用户自己先测试。
- 尊重用户的社交判断——他们比 AI 更清楚自己的圈子

## 参考文件

- `references/coffee-bot-prompt.md` — 咖啡行业情报 bot 完整 prompt 模板 + 数据源
- `references/sales-copy-template.md` — 推广话术模板 + 定价策略
- `references/mcp-enrichment.md` — MCP 工具接入情报监控的模式和 API 配置
- `references/vision-qa.md` — Kimi Vision 自评图片 AI 感的方法和 prompt 模板
- `references/ai-monetization-case-radar.md` — AI赚钱案例雷达：优先搜集别人如何用 Hermes/Claude Code/Codex/AI Agent 赚钱、报价、交付、SOP，而不是泛泛工具资讯
- `references/vertical-pain-discovery.md` — 垂直痛点发掘器：当普通情报/案例还不够时，改为搜索具体、高频、可付费、可验证的垂直痛点，并按痛感/频率/付费/渠道/AI可解/验证难度评分
- `references/personal-hermes-workflow-system.md` — 陈思彤个人 Hermes 3-5 工作流系统：机会/痛点发掘、知识决策 Wiki、内容分发、项目实验推进、每周业务复盘；用于把 cron 从单个项目任务升级成个人操作系统

## 垂直痛点发掘器：比情报更靠近生意

当用户指出“情报不那么值钱”“这些想法不够痛点”“顾客画像对了但还要继续挖痛点”时，不要继续输出普通服务创意。应切换为 **垂直痛点发掘器**。

核心顺序：

```text
痛点发掘 → 筛选评分 → 一周验证 → 再决定是否做 Agent
```

每个候选必须具体到：谁痛、什么场景痛、现在怎么解决、为什么愿意付费、AI 能做什么 60 分低配版、如何一周验证。

评分维度：痛感强度、发生频率、付费意愿、用户渠道匹配、AI 可解决度、一周验证难度。优先高痛感/高频/高付费/高渠道/高AI可解/低验证难度。

不要把“行业早报/资讯推送/内容生成”当作产品本身；它们只是发现痛点、生成内容、触发跟进或辅助决策的原料。详细模板见 `references/vertical-pain-discovery.md`。

## 案例雷达：探索阶段优先找“别人怎么赚钱”

当用户还没有明确方向、想用 AI Agent 赚钱时，情报监控不能只推产品新闻。应切换成 **AI赚钱案例雷达**：优先搜索真实案例、可复制 SOP、报价方式、获客方式、交付物，而不是“某工具发布了新功能”。

### 核心输出变化

从：

```text
今天有什么新东西？
```

改成：

```text
别人怎么用 AI Agent / Claude Code / Codex / Hermes 赚钱？
我们能不能复制一个低配版本？
```

每条候选必须包含：

- 案例/知识点：别人是怎么做的
- 可复制模式：能否迁移成用户的小方向
- 对用户的启发：结合 Hermes / Claude Code / Codex / Canva / 微信 bot / 现有人脉
- 判断：入库 / 观察 / 忽略

### 价值判断

高价值资料具备：客户是谁、痛点是什么、交付物是什么、怎么收费、怎么获客、能否一周内做低配验证。

是工具资讯或技术炫技，除非能转化成可卖服务，否则标记为「观察」或「忽略」。

## 🪜 失败模式与恢复树

每种失败模式遵循：**症状识别 → 根因判断 → 恢复步骤 1 → 恢复步骤 2 → 何时放弃此路径**。

### 1. 数据源全部挂掉

- **症状**：cron 运行后返回「数据暂未获取」「无结果」，连续 2 天以上
- **根因**：数据源 URL 变更、反爬升级、或源站宕机
- **恢复 1**：`web_extract` 逐个测试备选源，用 `cronjob action=run` 手动验证
- **恢复 2**：用 `web_search` 搜「主题 今日热点」作为临时降级方案，标注「手动搜索补充」
- **放弃标志**：同一数据源连续 3 天不可用 → 从数据源列表中移除此源，寻找替代

### 2. 输出 AI 味太重被用户反馈

- **症状**：用户说「像是 AI 写的」「太官方」
- **根因**：prompt 中没有强制加载 content-creator 和 humanizer skill，或未做风格规范
- **恢复 1**：确保 cron job 的 `skills` 字段包含 `["cron-info-monitor", "content-creator"]`，prompt 中声明「用 content-creator 的风格规范输出」
- **恢复 2**：手动跑一次 `cronjob action=run` 看输出，如果仍有 AI 味 → 重新设计 prompt，加入具体风格约束
- **放弃标志**：humanizer+content-creator 双重加载后仍 AI 味 → 行业内容太标准化，考虑换更小众/垂直的数据源

### 3. 推送无人响应/零互动

- **症状**：连续 1 周推送，无人回复、无人扣 1、无人转发
- **根因**：推送内容与目标用户需求不匹配，或推送渠道选错
- **恢复 1**：向用户确认「推送内容对你有用吗？你朋友圈的人会对哪条感兴趣？」调整选题方向
- **恢复 2**：换推送形式——纯文字变图文卡片、日报变周报、群发变精选
- **放弃标志**：调整方向和形式后仍零互动 → 行业太小众或无付费意愿，考虑切换行业

### 4. 卡片图生成失败

- **症状**：Pillow 字体找不到、gpt-image-2 渲染文字错乱、生成超时
- **根因**：字体未安装、API 限制、prompt 太长
- **恢复 1**：字体问题 → `apt list --installed | grep font` 确认中文字体，缺则安装 `fonts-noto-cjk`
- **恢复 2**：gpt-image-2 失败 → 降级到方案 A（Pillow 纯代码生成），输出纯文字+emoji 简洁版
- **放弃标志**：两种方案都失败 → 当天推送纯文字版本，标注「图文卡片暂停」

### 5. 模型/API 报错（已在故障排查覆盖，此处标注升级路径）

- 若「故障排查」章节的标准流程（验证 API→重启 gateway→手动触发）均无效
- **升级**：检查 `config.yaml` 的 `model.name` 是否在对应 `base_url` 的 provider 支持列表中
- **最终确认**：curl 直接测试 API，区分是配置问题还是 API 本身宕了

### 陈思彤默认探索方向

当前默认优先方向是：**垂直行业情报 bot + 微信推送 + 内容草稿 + 月费订阅/服务包**。

原因：Hermes 已具备 cron、web search、skills、memory、WeChat delivery；用户有咖啡行业身份和 Say Yeah Coffee 场景，适合先 dogfood，再复制给其他本地商家/教培/自媒体人。

详细模式见 `references/ai-monetization-case-radar.md`。

## 已部署的 Bot

| 名称 | Job ID | 驱动 | 用途 |
|------|--------|------|------|
| 咖啡行业每日情报早报 | 51f257c5dbe5 | cron-info-monitor + content-creator | 五阶段流水线：采集→存档→深度提取→格式化→成品存档，每日 8:00 |

Bot 升级记录：v1 raw prompt → v2 Skill 驱动 + 数据存档 + content-creator 输出规范。

### 图文卡片生成

纯文字输出不适合发朋友圈和小红书。需要图文卡片时，有三种方案：

#### 方案 A：Pillow 纯代码生成（可靠）

Pillow (PIL) Python 库。检查是否安装：

```bash
python3 -c "from PIL import Image; print('OK')" || pip install Pillow
```

模板脚本位于 `templates/coffee_card.py`。生成 1080×1350（4:5 小红书比例）PNG 卡片图。

使用方式：
```bash
python3 coffee_card.py "标题" "行业大事内容" "行情内容" "趋势内容" "活动内容" [输出路径]
```

#### 方案 B：gpt-image-2 底图 + Pillow 文字叠加（日报小卡片首选）

当有 OPENAI_API_KEY 并配置了支持 image generation 的 provider 时：

1. 用 gpt-image-2 生成一张无文字的精美底图
2. 用 Pillow 打开该底图，叠加准确的中文文字

**详细参数与陷阱：** 参见 `references/card-compositing-pitfalls.md`（遮罩强度、字体颜色、内容精炼、检查清单）。

#### 方案 C：gpt-image-2 直接出图（复杂海报/多文字场景）★

gpt-image-2（2026年4月发布）**中文渲染准确率 90%+**，旧认知"AI 生图不能渲染中文"已过时。

**适用：** 培训海报、促销单页、品牌宣传品等含大量中文的复杂排版——直接一次生成，无需 Pillow 合成。
**不适用：** 日报小卡片（需精确匹配数据）——仍用方案 B。

**五槽提示词公式**（必须用换行分隔各槽）：Scene / Subject / Important details / Use case / Constraints。
把要渲染的中文文字直接写在 prompt 里。

**完整模板和成功案例：** 参见 `references/gpt-image-2-poster-prompt.md`。

#### 中文字体检测

脚本会自动搜索系统字体目录。WSL Ubuntu 需要 Noto CJK 或 WQY 字体：

```bash
# 确保中文字体可用
apt list --installed 2>/dev/null | grep -E 'font.*(noto|cjk|wqy)'
# 如果没有，安装：
sudo apt install fonts-noto-cjk -y
```

### 自动化串联

文字 cron（job 1）输出后，可创建第二个 cron（job 2）用 `context_from` 获取 job 1 输出并调脚本生成卡片图。当前版本中卡片图需手动触发，自动化串联待后续实现。

## 扩展方向

同一套模式可复用于：
- 电商竞品价格监控
- 行业政策变化追踪
- 币圈舆情监控
- 关键词提及告警
- 多源信息聚合日报
- **任何用户有现成人脉的垂直行业**（推广话术随 bot 一起交付）

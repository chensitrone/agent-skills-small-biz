---
name: commercial-poster-design
description: Design polished commercial posters,招生海报, activity graphics, course ads, social covers, and image-generation prompts with high-end visual direction.
version: 1.0.0
author: Hermes Agent
metadata:
  hermes:
    tags: [poster, advertising, visual-design, image-generation, gpt-image, chinese-typography, course-marketing]
    related_skills: [poster-design-generation, qiaomu-mondo-poster-design, claude-design, frontend-design, content-creator]
---

# Commercial Poster Design

Use this skill when the user asks for:
- 招生海报 / 课程海报 / 活动海报 / 咖啡培训海报
- 朋友圈宣传图 / 小红书封面 / 公众号封面 / 长图介绍页
- movie-style posters, magazine feature pages, brand campaign visuals
- prompts for GPT Image 2 / image generation models

The goal is not to make a decorative graphic. The goal is to create a **credible commercial object**: something that looks like a real brand, training school, event organizer, publication, or campaign would publish.

## ⚠️ 高风险行动黑名单

以下行为绝对禁止。违规则产出不可商用或破坏用户信任。

1. **禁止凭空生成讲师人像** — 不可创建不存在的人物面孔作为课程讲师/代言人。若用户真实照片不可用，改用咖啡静物、吧台氛围、手部操作、真实 logo、typography 组合。不虚构人物。
2. **禁止信任 AI 生成的商用文字** — 电话、地址、价格、课程名称、二维码内容在生成后必须用 Pillow 或 HTML 精确覆盖。不可直接使用 AI 渲染的文字作最终交付。
3. **禁止用 Pillow 手绘复杂商业海报** — 圆角矩形、矢量图标、等宽卡片、扁平色块产生的是线框图/原型感，不是可投放的商用海报。遇到这种情况立即换 GPT Image 2 或 Canva。
4. **禁止满版深色/牛皮纸底色做打印稿** — 屏幕上的牛皮纸底色在普通打印店会印成墨黑色块。交付打印的必须同时提供白底版本。
5. **禁止连续重试不改策略** — 同一 prompt 生成 3 次仍不满意，说明方向错了。必须换工具或重构 prompt，不可继续撞墙。
6. **禁止跳过商业文字验证** — 每张海报生成后逐字核对电话、地址、价格、课程名。未验证的只能标注「底图/方向稿」，不可标注「可商用/可印刷」。
7. **禁止在人物替换中强求完美人脸一致** — 若参考照片质量差（模糊、多角度、遮挡），AI 无法保持人脸一致。此时放弃人像替换，改用无人物场景方案。
8. **禁止为求全而堆砌** — 海报评判标准是「是否像真实品牌会发的物料」，不是「塞了多少信息」。画面过载=廉价。

## Hard lesson: do not hand-draw serious posters with Pillow

For complex posters, do **not** manually assemble vector shapes, icons, rounded cards, and Chinese text with Pillow unless the deliverable is explicitly a simple utility card.

Why: hand-coded posters often look like cheap templates or children’s vector art. They lack photographic lighting, professional typography, commercial composition, and real design taste.

Preferred paths:
1. **GPT Image 2 / high-end image model** — for complete visual direction, Chinese text, commercial poster taste, realistic photos, cinematic posters, magazine pages.
2. **HTML/CSS / frontend-design** — for layout-heavy designs, landing pages, explainers, or when text must be exact and editable.
3. **Open Design** (nexu-io/open-design) — local UI/CLI for live HTML/CSS artifacts, social cards, and design exploration with Hermes ACP as the runtime. Use for deterministic exact-text cards with browser screenshot export. See `references/open-design-workflow.md` for setup and prompt templates.
4. **Pillow** — only for reliable text overlay, simple cards, badges, thumbnails, or final repair after a strong visual exists.

## User-specific warning: trust-based招生海报

For Chen Sitong / Say Yeah Coffee / coffee training ads:
- If the poster sells a course taught by the user, the teacher’s credibility matters.
- Do **not** invent a generic AI coffee teacher or any face that does not look like the user.
- Use the user’s real photo/real likeness when the teacher is central.
- If no suitable real photo is available, use premium coffee still-life, bar/counter atmosphere, tools, hands, logo, typography, and course information — but do not fake the person.
- Person consistency is a known hard limit for AI image generation: broad cues may survive (glasses, suit, pose), but facial identity often drifts. Do not keep spending generations trying to force perfect likeness from cluttered snapshots.
- For final deliverables with phone/address/prices, prefer Canva/Figma/HTML-style deterministic editable text layers. Use AI images as background/material only, then manually repair or overlay exact Chinese text.

- After image generation, never trust AI-rendered commercial text. Manually verify and, if needed, overlay/repair key facts with Pillow/HTML/PS: phone, address, prices, course names, duration, CTA, and bottom selling point.
- A design is not “commercial-ready” until contact information and prices are exact and readable on a phone screen.
- If no suitable real photo is available, use premium coffee still-life, bar/counter atmosphere, tools, hands, logo, typography, and course information — but do not fake the person.

## Say Yeah Coffee print-friendly poster notes

When making ordinary-print-shop versions for Say Yeah Coffee, especially coffee training招生海报, see `references/sayyeah-a3-white-training-poster.md`. Key lesson: if a flattened kraft/vintage raster poster will print too dark, do **not** keep forcing background removal or auto line-art conversion. Rebuild as a white, low-ink, menu-style course poster with big typography, right-aligned prices, large phone/address, and a restrained real logo stamp.

## GPT Image 2 workflow

GPT Image 2 should receive a structured creative brief, not a pile of keywords.

> **⚠️ 备用路径：** 当 `image_generate` 工具因缺 FAL_KEY 不可用时，用 curl 直连 `OPENAI_BASE_URL/images/generations` 端点。已验证可用。详见 `references/gpt-image-2-direct-api-workaround.md`。

### 1. Lock the information first
For factual or commercial graphics, provide fixed facts to the image model. Do not rely on the image model to research or infer facts.

Collect:
- Brand name and logo notes
- Main headline
- Subtitle / hook
- Course/event/product details
- Price, time, location, phone, CTA
- Required aspect ratio and platform
- Must-avoid items: fake faces, wrong Chinese text, clutter, cheap template look

### 2. Choose one design direction
Do not mix too many styles. Pick one:
- cinematic realistic招生海报
- premium magazine editorial
- real-life high-quality event poster
- coffee still-life luxury ad
- Mondo / screen-print retro poster
- minimal brand campaign
- documentary photographer style

### 3. Prompt in layers
Use this structure:

```text
为[品牌/活动/课程]设计一张[媒介类型]，[比例/尺寸]。

画面主体：[one strong focal point]
构图：[subject proportion, negative space, visual path, where text lives]
光线与质感：[natural light / film still / paper texture / photographic realism]
色彩：[controlled palette]
文字层级：[exact Chinese copy, hierarchy, typography style]
商业气质：[credible, high-end, real event poster, not template]
限制：[no fake faces, no乱码, preserve likeness if using real photo, avoid clutter]
```

### 4. Use proven phrasing
Useful phrases from GPT Image 2 examples:
- “像真实生活中能看到的高品质活动宣传物料”
- “文字和视觉有设计关系，不是简单罗列”
- “大量留白，有呼吸感，不要把元素塞满”
- “主体只占画面下方三分之一 / 中央单一视觉焦点”
- “光线是清晨冷调柔光 / 温暖窗边自然光 / 胶片质感”
- “标题、副标题、课程模块、价格、地址电话层级清晰，像专业设计师排版”
- “photorealism / 照片写实主义” for realistic scenes
- “commercial campaign poster, production-ready, premium brand advertising”

### 5. Verify and iterate
After generation:
- Inspect all Chinese text manually.
- Check whether it looks like a real commercial object, not an AI demo.
- Check hierarchy: headline first, offer second, proof/details third, CTA last.
- Check phone-screen readability.
- If the user says it looks cheap, do not defend it. Diagnose composition, type, hierarchy, realism, and commercial credibility, then change the method.

## Canva / Codex++ production workflow

For business posters with Chinese text and real contact details, prefer this production split:

1. Use AI / GPT Image 2 for visual exploration, mood, background, non-critical assets, and rough composition.
2. Use the user's real photo directly when trust and personal identity matter; do not force image models to redraw the face if likeness is critical.
3. Use Canva as the final deterministic layout layer for Chinese text, prices, phone numbers, addresses, QR codes, and reusable templates.
4. If Codex++ Canva plugin is available, use it to create/adapt an editable Canva design from a structured brief, then manually verify all text before publishing.

This workflow is mandatory when the poster contains critical contact information, because GPT Image 2 will often garble or redraw text, lose contact info, or average out real-person identity. Canva is the delivery layer; AI image generation is the concept/assets layer.

## Poster Image Editing (Person Replacement & Composite Repair)

Use this workflow when the user asks to modify an **existing** poster/image rather than design from scratch: 人物替换, 换脸/换人物, 保留版式, 修图, 海报局部重绘, or compositing a reference subject into a target layout.

### Core rule

AI image edits are **visual composites**, not final production files. They can blend people, lighting, and atmosphere well, but they may redraw small text, phone numbers, addresses, prices, and Chinese typography. Always verify and repair critical text before saying the poster is ready to use.

For real local-business social photos (店面、吧台、饮品、小红书素材), use a lighter standard: preserve the true venue/product identity and let AI rescue crop, tone, clutter, and negative space. The goal is a believable improved photo, not a fictional better shop.

### Workflow

1. **Identify source roles clearly:** target/base image (layout, text, brand, contact info to preserve) and reference image (person/product/style identity to transfer).
2. **Use a focused edit prompt** — replace ONLY the central person/product; preserve the target poster layout and text; list critical strings explicitly (phone, address, prices, course names, brand); do not redesign the poster or invent new text.
3. **If the first edit fails:** downscale inputs, convert to PNG/JPEG consistently, retry with a shorter prompt and medium/high quality.
4. **Visual QA after every generation:** is the replaced subject natural in scale, angle, lighting, and texture? Did the model preserve the original poster structure? Are all Chinese characters readable? Are prices, phone, and address exact?
5. **Production repair step:** if the visual composite is good but text is damaged, use it as a background only and overlay critical text deterministically with Pillow or HTML/CSS. Never rely on AI-regenerated phone/address/price text for final commercial use.
6. **Final response must distinguish:** "可作为底图/方向对了" vs. "可直接商用/可发朋友圈/可印刷".

### Prompt pattern

```
Edit image 1 as the target poster. Keep image 1 unchanged except [specific region].
Replace [region] with [subject] from image 2.
Preserve all target poster text and layout exactly where possible: [list exact Chinese text, phone, address, prices].
Match scale, pose, lighting, shadows, color grade, paper texture, and print grain.
Do not redesign the poster. Do not change course information. Do not invent text. Avoid garbled Chinese.
```

See `references/gpt-image-2-person-replacement-qa.md` and `references/local-business-social-photo-rescue.md` for session-derived case notes.


- One clear focal point exists.
- The design has hierarchy and tension; not every module has equal weight.
- There is intentional negative space.
- Typography matches the genre and brand.
- It avoids clipart/cartoonish icons unless explicitly requested.
- It looks like a real ad/event poster/course poster that could be published.
- Chinese text is legible and accurate.
- For course sales, trust and credibility are visible.

## Café menu redesign lesson

For real café menus, do **not** over-interpret “American vintage” as sunburst rays, thick western borders, corner ornaments, or fake distressed badges. That often reads as a cheap template rather than a commercial coffee menu.

Preferred workflow:
1. Preserve the source menu’s functional strengths first: category logic, bilingual text, right-aligned prices, and negative space.
2. Use GPT Image 2 only for visual direction and taste exploration. Do not trust it for final menu items, prices, or exact Chinese.
3. Rebuild the final PDF with deterministic layout code/HTML using extracted real text and prices.
4. Use the user’s real logo asset; if the logo is raster on white, crop/remove the white background carefully instead of redrawing a fake badge.
6. For Say Yeah Coffee, the corrected direction is “高级极简 + 轻复古”: warm ivory/kraft paper, fine rules, dark espresso typography, restrained real logo, calm two-column layout — not a poster and not a Canva-style retro template.
7. For print-shop safety, do not use full-page simulated kraft-paper fills on menus/cards unless the user explicitly wants that look and accepts muddy output risk. Local printers can render the digital kraft color as dark/black. Prefer white/warm-ivory background for white stock or no-fill/transparent layout for real kraft paper; preserve dark espresso text, burgundy/olive accents, prices, borders, and real logo. If a PDF is already rasterized one-image-per-page, repair by rendering pages, replacing light warm kraft pixels with white, and rebuilding the PDF. See `references/sayyeah-print-safe-menu-backgrounds.md`.
8. **Physical print feedback overrides screen preview.** When Chen reports that a printed Say Yeah menu/poster has “字体和 logo 有点小”, do not defend the screen design. Produce a print-legibility revision: enlarge the real logo and all primary typography, reduce decorative/meta text, tighten margins only if needed, and verify at the actual target size. For menu-family materials, the real menu reference uses a small-but-visible top/right logo and strong category titles; on A3 course posters, prioritize phone/course/price readability over design-label text.
9. For Say Yeah coffee training posters specifically, do **not** try to salvage a dark kraft/vintage flattened poster by aggressive background removal or automatic line-art filters. That produced white hands, dirty edges, overly dark prints, and joke-like stick-figure/engraving results. If the user needs A3 white-background print output, rebuild the layout on white/ivory stock with the user's real coffee-operation photo as the main visual and deterministic text overlays. See `references/sayyeah-a3-white-training-poster-print-workflow.md`.

See `references/sayyeah-menu-redesign-workflow.md`, `references/sayyeah-kraft-menu-refinement.md`, and `references/sayyeah-kraft-menu-v9-v10.md` for the session-derived details.

## Print Prepress: Making Designs Print-Shop-Safe

Use this when a PDF/menu/poster that looks good on screen will print too dark, muddy, or expensive at a local print shop. The common case is a full-page kraft-paper/beige/textured background that prints as a large dark ink block on ordinary laser/inkjet printers.

**Core principle:** Do not treat "looks like kraft paper" as print-safe. Produce a white-background print variant while preserving text, prices, borders, logos, and brand accent colors.

### Workflow

1. **Inspect the PDF structure first:** use PyMuPDF to check page count, page size, text extractability, and whether pages are raster images (textlen == 0 and one image per page = raster PDF).
2. **Render pages to images** at 2x with PyMuPDF for reliable pixel processing.
3. **Estimate the background color per page:** sample corners/edges (median RGB from border samples), avoiding center content.
4. **Replace only light warm background pixels with white:** preserve dark text/line art and saturated accent colors (red-brown prices, dark-green names). A useful heuristic: light pixels (`r > 150, g > 135, b > 105`), warm beige order (`r >= g >= b`), low/moderate saturation, near sampled background median.
5. **Rebuild the PDF** at original page size with processed PNGs, save with `deflate=True, garbage=4`.
6. **Verify before delivery:** check first page visually; confirm all pages have similar non-white bounding boxes; verify text readable, prices present, borders intact, logo intact.

### Pitfalls

- Do not use text-editing tools (nano-pdf) for raster PDFs — they cannot remove baked-in backgrounds.
- Do not blindly threshold all light colors — beige title boxes, antialiasing, and small brand accents can be accidentally erased.
- Do not claim CMYK/300dpi compliance unless explicitly checked. A white-background raster PDF is acceptable for local print shops after a test print confirms no issues.

See `references/pdf-prepress-print-shop.md` for the full pixel-manipulation script pattern and verification snippet.

## HTML/CSS share-card export QA

For exact Chinese info cards meant for WeChat/group sharing, prefer deterministic HTML/CSS at the target size plus browser screenshot export. After export, visually QA for clipped bottom captions, overlapping footer/workflow text, unfinished trailing arrows, and labels that may become unreadable after WeChat compression. If crowded, shorten copy and add bottom padding rather than shrinking all text. See `references/wechat-html-card-export-qa.md`.

## Open Design Workflow (Local UI/CLI)

Open Design (`nexu-io/open-design`) is a local design workspace that can route generation through different CLIs including Hermes ACP. It lives at `~/open-design` and runs at `http://127.0.0.1:7456`.

**When to use:** the user explicitly asks to test or produce assets with Open Design; need a live HTML/CSS artifact with browser preview; want to test the local design engine as a production tool.

**For final commercial posters** with real-person likeness or typography-critical output, still compare against GPT Image 2 or Canva/Figma. Open Design is one tool in the toolkit, not the only answer.

See `references/open-design-workflow.md` for full setup, runtime config, routing-form handling, and prompt templates.

## 🪜 失败模式与恢复树

每种失败模式遵循：**症状识别 → 根因判断 → 恢复步骤 1 → 恢复步骤 2 → 何时放弃此路径**。

### 1. 廉价矢量卡片综合征

- **症状**：圆角矩形、等宽图标卡片、扁平色块、无摄影质感、看起来像网页原型而非海报
- **根因**：用 Pillow 或 HTML 手绘复杂商业海报
- **恢复 1**：立即停止 Pillow/HTML 绘制。切换到 GPT Image 2，用「真实摄影/商业海报」方向重做
- **恢复 2**：若 GPT Image 2 也偏廉价 → 检查 prompt 是否缺少光影/材质/真实感关键词（photorealism, cinematic lighting, film grain, paper texture）
- **放弃标志**：连续 3 代都像 AI 模板 → 改用 Canva 套真实摄影素材为底图，AI 仅做辅助元素

### 2. 提示词关键词堆砌

- **症状**：画面元素多但无视觉焦点，装饰性要求压倒了核心概念
- **根因**：一次性把所有要求塞进 prompt，缺少主次
- **恢复 1**：锁定单一视觉焦点（一个人/一个物件/一个场景），重构 prompt 为 Layers 结构：主体→构图→光影→色彩→文字层级
- **恢复 2**：拆成多轮生成——先出主体画面，确认基调后再追加文字层级和细节
- **放弃标志**：3 轮仍无法收敛到清晰焦点 → 可能是需求本身矛盾，向用户确认优先级

### 3. 虚假讲师问题

- **症状**：AI 生成了一个不存在的咖啡讲师面孔
- **根因**：未使用用户真实照片，或用模糊参考图让 AI「脑补」人脸
- **恢复 1**：删除所有 AI 人像。改用咖啡静物、吧台氛围、手部操作、真实 logo、typography 组合
- **恢复 2**：若用户照片可用 → 裁剪照片中人像区域作参考图，prompt 声明「preserve exact likeness」
- **最终底牌**：不用任何人像。纯文字+场景+logo 海报，这是真实培训机构常用的安全方案
- **放弃标志**：用户照片不存在或质量不足以定位人脸 → 直接走底牌方案

### 4. 画面过载

- **症状**：所有信息塞满画面，无留白，手机上文字过小无法阅读
- **根因**：prompt 要求展示所有信息，未指定视觉层级
- **恢复 1**：删减到三层——标题（最大）→ 卖点/课程亮点（中号）→ 联系方式（底部小号）。其余信息挪到长图第二页或评论区
- **恢复 2**：prompt 显式声明「大量留白，主体只占画面下方 1/3，上半部分留白给标题呼吸」
- **放弃标志**：信息确实过多无法删减 → 改为多页长图或 A3 折页格式

### 5. 图文割裂

- **症状**：图像和文字各占一块，没有设计关系，像两张图拼在一起
- **根因**：先出图再贴字，两次操作独立，无构图关联
- **恢复 1**：prompt 中描述文字与视觉的构图关系——「标题置于主体左上方负空间」「价格与咖啡杯把形成视觉呼应」
- **恢复 2**：若 AI 生成仍割裂 → 改用 Canva/HTML 做最终排版，AI 生成的图作为背景层
- **放弃标志**：3 次 AI 尝试文字-图像关系均失败 → 拆分为「AI 出视觉/Canva 出排版」的混合工作流

### 6. 工具选错

- **症状**：用 Pillow 做复杂海报，或让 GPT Image 2 做精确表格排版
- **根因**：没有按「视觉方向 → 生成 → 排版」分阶段选择工具
- **恢复 1**：回到「Preferred paths」决策树——
  - 需要精确中文文字+可编辑排版 → Canva 或 HTML
  - 需要真实感摄影/电影质感视觉效果 → GPT Image 2
  - 简单文字叠加（价格卡/标签）→ Pillow
- **放弃标志**：当前工具在正确用途下仍出问题 → 检查模型/API 状态，非 skill 问题

### 7. AI 重绘联系信息

- **症状**：电话、地址、价格、课程名被 AI 改写成乱码或近似但错误的信息
- **根因**：信任 AI 生成商业关键文字，未做二次覆盖
- **恢复 1**：识别损坏信息，立即用 Pillow 或 HTML 在对应位置精确覆盖正确文字
- **恢复 2**：若底图本身可用但文字位置被覆盖 → 调整覆盖文字的坐标和字体大小适配
- **预防**：prompt 中显式列出所有关键文字并要求「preserve these exact strings」
- **放弃标志**：底图在文字区域被严重损坏无法修复 → 重新生成，这次只用 AI 出纯视觉背景

### 8. 打印背景灾难

- **症状**：屏幕预览好看的牛皮纸/米黄底色，打印出来是墨黑色块
- **根因**：满版位图底色在普通激光/喷墨打印机上大面积堆墨
- **恢复 1**：执行 Print Prepress 流程，用像素处理脚本将浅色暖色背景替换为白色
- **恢复 2**：若白底版丢失品牌感 → 保留边框、logo、强调色块，仅去掉满版底色
- **放弃标志**：物理打印验证仍过暗 → 直接用白纸打印，不再追求屏幕上的牛皮纸效果

## 🚨 红灯自检（Agent 执行后必答）

每次使用本 skill 完成后，自问以下 3 题。任一答案为「否」= skill 未生效，需立即修正：

1. 产出是否避开了所有高风险黑名单？（是/否）
2. 是否在任何环节触发了失败模式？（是/否）
3. 产出是否符合「可信商业物料」标准？（是/否）


## References

- `references/sayyeah-a3-white-training-poster-legibility.md` — physical print feedback workflow for A3 white/menu-style Say Yeah training posters: when font/logo are too small, enlarge logo, headline, course names, prices, phone/address, and cut decorative microtext before further style exploration.
- `references/xiaohongshu-card-and-local-merchant-material-signal.md` — session lesson: deterministic Say Yeah Xiaohongshu cards are OK for simple exact-text covers, and local merchant menu/material redesign produced a willingness-to-pay signal with pricing/productization guidance.
- `references/sayyeah-kraft-menu-finalization.md` — final Say Yeah kraft-paper menu lessons: V9/V10/V11/V13 tradeoffs, Codex reference pitfalls, card-grid rules, price alignment, and print QA checklist.
- `references/xiaohongshu-coffee-card-cover.md` — deterministic 1080×1440 Say Yeah Coffee Xiaohongshu cover-card workflow: warm kraft/espresso style, exact Chinese text, hook copy, and verification checklist for beginner handbrew posts.
- `references/canva-ai-course-poster-workflow.md` — session-specific workflow for trust-based course posters: AI for visual direction, real-person photos for credibility, Canva/Figma/HTML for deterministic editable Chinese text and final delivery.
- `references/xiaohongshu-local-coffee-post-loop.md` — first-post workflow for local coffee-shop discovery: real-photo role selection, AI-light editing, deterministic cover text, reply bank, and how to interpret saves/shares over vanity likes.
- `references/xiaohongshu-cover-card-workflow.md` — quick deterministic 1080×1440 Xiaohongshu cover-card workflow for Say Yeah Coffee: local hook, readable Chinese text, restrained coffee palette, visual QA, and compact delivery.
- `references/sayyeah-menu-redesign-workflow.md` — session-derived menu redesign workflow: preserve original minimalist menu strengths, use GPT Image 2 for visual direction only, then rebuild exact bilingual menu/prices deterministically with the real Say Yeah logo.
- `references/sayyeah-print-background-cleanup.md` — print-shop lesson for Say Yeah posters/menus: kraft digital backgrounds print muddy/black; when converting flattened vintage posters to white A3, preserve the original person/composition, protect hands/face from whitening, clean dirty edges separately, and avoid replacing a trust-based poster with generic line-art information design.
- `references/gpt-image-2-person-replacement-qa.md` — Say Yeah Coffee case notes on GPT Image 2 person replacement, retry behavior, and Chinese text QA (from poster-image-editing).
- `references/local-business-social-photo-rescue.md` — Workflow for rescuing real local-business photos: select image roles, choose edit intensity, preserve place/product identity, QA outputs, and build a publishable image set (from poster-image-editing).
- `references/pdf-prepress-print-shop.md` — Full pixel-manipulation script pattern and verification snippet for converting raster PDFs with dark backgrounds to print-shop-safe white-background variants (from print-ready-pdf-prepress).
- `references/open-design-workflow.md` — Open Design local setup, runtime config, routing-form handling, and Xiaohongshu card prompt template (from open-design-workflows).
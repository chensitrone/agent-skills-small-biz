---
name: office-ai
description: >-
  Office AI 工作流: 用 Hermes + OpenAI/DeepSeek 模型读写 Word/Excel/PPT 文件,
  实现文档生成、数据分析、演示制作等办公自动化。
  Use when the user wants to: read/analyze/create Office documents (.docx, .xlsx, .pptx)
  with AI assistance.
---

# Office AI Workflow

在 Hermes 中用 AI 处理 Office 文件。核心工具: `~/projects/office-ai/office_tools.py`

## 架构

```
用户发送 Office 文件 + 需求
       ↓
Hermes 用 office_tools.py read 提取内容
       ↓
AI 模型 (OpenAI/DeepSeek/Claude) 分析处理
       ↓
Hermes 用 office_tools.py write 生成新文件
       ↓
返回给用户
```

## 核心命令

```bash
# 读取文件内容
python3 ~/projects/office-ai/office_tools.py read <文件路径>

# 写入新文件
echo "内容" | python3 ~/projects/office-ai/office_tools.py write <输出路径> -

# 从文件写入
python3 ~/projects/office-ai/office_tools.py write output.docx content.md
```

## 工作流模板

### 1. Word 文档生成
用户: "帮我写一份 XX 通知/合同/教程"
→ Hermes 生成 Markdown 内容
→ `write_docx` 输出 .docx

### 2. Excel 数据分析
用户: "分析这个 Excel 的销售数据" + 文件
→ `read_xlsx` 提取数据
→ AI 分析趋势、异常
→ `write_xlsx` 输出分析报告

### 3. PPT 制作
用户: "做一个 XX 主题的演示文稿"
→ AI 生成 slides 结构 (JSON)
→ `write_pptx` 输出

### 4. 文档改写/润色
用户: "帮我校对这篇 Word 文档"
→ `read_docx` 提取原文
→ AI 润色改写
→ `write_docx` 输出修订版

### 5. 数据采集 → Excel 流水线（新增）
用户: "抓取 XX 数据，汇总成表格"
→ web_search + web_extract 采集
→ AI 整理结构化
→ `write_xlsx` 输出
详见: `references/data-collection-pipeline.md`

## 参考文档

- `references/scrapling-setup.md` — Scrapling 爬虫框架安装（防踩坑）
- `references/data-collection-pipeline.md` — 搜→采→写 Excel 流水线

## 关键规则

1. **文件路径**: 用户可能在 Windows 端发送文件，注意翻译路径 `C:/Users/YourName/...`
2. **大文件**: Excel 超过 50 行会截断显示，需要时用 `--json` 获取完整数据
3. **模板**: 写 Word/PPT 时可指定 `--template` 保留原始样式
4. **输出位置**: 默认输出到原文件同目录，文件名加 `_ai` 后缀

## 示例

用户发来 `sales_report.xlsx`，说"分析销售趋势"

```bash
# Step 1: 读取
python3 ~/projects/office-ai/office_tools.py read sales_report.xlsx --text

# Step 2: 分析(由 AI 完成)
# Step 3: 写回
python3 ~/projects/office-ai/office_tools.py write sales_report_ai.xlsx <分析JSON数据> -
```

完整端到端案例见: `references/example-coffee-shop.md`

## 输出格式要点

- **Excel 写入**: 需要 JSON 格式 `{"Sheet名": [["A1","B1"], ["A2","B2"]]}`
- **PPT 写入**: 需要 `[{"title": "标题", "body": "内容"}, ...]`
- **Word 写入**: 接受 Markdown 字符串，自动转换标题/列表/正文

## Pitfalls

1. **大文件截断**: Excel 超过 50 行时 text 输出会被截断，用 `--json` 获取完整数据
2. **路径转换**: Windows 路径 (`C:\Users\...`) 需翻译为 `/mnt/c/Users/...`
3. **Excel 公式**: `read_xlsx` 用 `data_only=True`，读取计算结果而非公式本身
4. **PPT 模板**: 用 `--template` 可保留原始版式，新增幻灯片追加到末尾
5. **Word 样式**: Markdown→Word 只支持 h1/h2/h3、列表和正文，复杂格式需直接调 python-docx API

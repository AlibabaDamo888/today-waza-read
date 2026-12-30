---
name: waza-read
description: "把网页或 PDF 抓成干净的 Markdown 或摘要；自带本地抓取脚本（fetch.sh），可选走 DeepSeek 搜索/代理（要自己配 key）。用户说「读一下这个链接」时用。"
metadata:
  version: "today.1"
  today:
    category: research
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# waza-read（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：读一个链接、保存成干净文本
- **用**：读 PDF、引用原文
- **用**：要抓 JS 页面（需明确同意走第三方）
- **不用**：读本地代码仓库文件
- **不用**：要深度综述（用 waza-learn）

## 怎么做

1. 默认本地抓：`bash scripts/fetch.sh <URL>`（本地提取，不外发）。
2. PDF：`scripts/fetch_local.py` 处理，或直接读文件。
3. 页面抓不到、需要 JS 渲染：先说明会把链接发给第三方（defuddle.md / r.jina.ai），用户明确同意才加 `--use-proxy`。
4. 整理成摘要或保存 Markdown，标出处。

## 规则

- 内部/登录/敏感链接绝不用 --use-proxy。
- 抓取失败就如实说，不凭标题编内容。
- DeepSeek 脚本（deepseek.py）要 DEEPSEEK_API_KEY，没有就跳过，别让用户为它付费。

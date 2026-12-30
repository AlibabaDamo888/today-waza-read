# today-waza-read

```yaml
skill: waza-read
repo: https://github.com/AlibabaDamo888/today-waza-read
for: Today (todayai.cn) local skill
category: research
what: "把网页或 PDF 抓成干净的 Markdown 或摘要；自带本地抓取脚本（fetch.sh），可选走 DeepSeek 搜索/代理（要自己配 key）。"
use_when:
  - "读一个链接、保存成干净文本"
  - "读 PDF、引用原文"
  - "要抓 JS 页面（需明确同意走第三方）"
not_for:
  - "读本地代码仓库文件"
  - "要深度综述（用 waza-learn）"
triggers:
  - "读一下这个链接"
  - "把这个网页抓下来"
  - "帮我读这篇 PDF"
  - "存成 Markdown"
skill_path: ~/.today/skills/user/waza-read/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-waza-read.git ~/.today/skills/user/waza-read
commands:
  - "bash scripts/fetch.sh URL"
  - "python3 scripts/fetch_local.py --help"
input: "URL 或 PDF 路径"
output: "Markdown 全文或摘要"
runtime: "bash + Python3（可选 pip install readability-lxml html2text 更佳）"
upstream: https://github.com/tw93/Waza
upstream_stars: "7777"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [tw93/Waza](https://github.com/tw93/Waza)（2026-12-28：7777 ★ · MIT · 最近更新 2026-12-27）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-waza-read.git ~/.today/skills/user/waza-read
```

「读一下这个链接，存成 Markdown」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/read-methods.md
references/upstream-skill.md
scripts/deepseek.py
scripts/fetch.sh
scripts/fetch_feishu.py
scripts/fetch_local.py
scripts/fetch_weixin.py
```

## 致谢

- 上游：[tw93/Waza](https://github.com/tw93/Waza)

## 许可证

MIT，见 `LICENSE`。

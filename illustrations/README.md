# 《願わくばこの手に幸福を》插图目录说明

本目录用于存放文库版第 1～3 卷封面、插图资源及 EPUB 打包定位映射配置。

## 一、目录结构

```text
illustrations/
├── covers/                   # 三卷封面原图（01_表紙.jpg ~ 03_表紙.jpg）
├── contact_sheet.jpg         # 三卷封面缩略对照拼图
├── vol1/                     # 第 1 卷正文与番外插图（0003.png ~ 0039.png、0040_1_1.png、0040_1_2.png、0040_2.png）
│   └── frontmatter/          # 第 1 卷彩插与扉页（口絵-1.png、口絵-2.png、扉絵.png）
├── vol2/                     # 第 2 卷正文与番外插图（0044.png ~ 0083.png、0086_1.png、0086_2.png）
│   └── frontmatter/          # 第 2 卷彩插、扉页与人设图（口絵-1/2、扉絵、登場人物紹介-1/2）
├── vol3/                     # 第 3 卷正文与番外插图（0090.jpeg ~ 0121.jpeg、0121_1.jpeg）
│   └── frontmatter/          # 第 3 卷彩插、扉页与人设图（口絵-1/2、扉絵、登場人物紹介-1/2）
├── mapping.json              # 插图定位映射表（35 条，供打包脚本读取）
└── README.md                 # 本说明文档
```

### 命名规则
- **正文黑白插图**：以对应 Web 版章节编号命名（如 `0003.png`、`0044.png`、`0090.jpeg`）。
- **番外章节插图与标题衬页**：以番外章节编号命名；同章多图时加 `_1`、`_2` 后缀（如 `0040_1_1.png` 为 `0040_1.json` 章首标题衬页，`0040_1_2.png` 为该章正文插图），仅单图时无后缀（如 `0040_2.png`、`0086_1.png`、`0121_1.jpeg`）。
- **彩插与卷首图**：保留在各卷 `frontmatter/` 子目录中（当前仅 `口絵-1` 嵌入正文对应剧情位置）。

---

## 二、用法

在项目根目录使用 [`scripts/epub_tool.py`](../scripts/epub_tool.py) 进行打包：

```powershell
# 1. 仅含封面的小体积纯 Web 版（不使用本目录插图）
python scripts/epub_tool.py pack "願わくばこの手に幸福を - ショーン田中.epub" "愿这双手捧起幸福.epub"

# 2. 含插图与 1～3 卷番外/后记的完整版
python scripts/epub_tool.py pack "願わくばこの手に幸福を - ショーン田中.epub" "愿这双手捧起幸福（插图版）.epub" --illustrations illustrations/mapping.json --include-extras
```

### 调整插图位置
修改 [`mapping.json`](mapping.json) 中对应条目的字段即可：
- `enabled`：`true` 启用，`false` 跳过；
- `chapter_index`：目标章节编号（如 `"0092"`、`"0040_1"`）；
- `after_paragraph`：插在该段索引之后（0 起始；`-1` 表示插在章首第 0 段之前）；
- `after_text`：当 `after_paragraph` 为 `null` 时，可填该段中文片段由脚本自动匹配位置（可用 `python scripts/epub_tool.py locate "文本片段"` 反查坐标）。

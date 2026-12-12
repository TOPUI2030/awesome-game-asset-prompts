# Data guide · 数据说明

Both files are UTF-8 JSON arrays. Each row in [index.json](index.json) matches exactly one entry in [prompts.json](prompts.json) by `id`. IDs are stable across English and Chinese. Paths start at the repository root. Use the local [Skill index](../skills/mochu-game-assets/references/index.tsv) for a smaller text search.

| Fields | Meaning |
| --- | --- |
| `id`, `group`, `category` | Stable key, `screens` or `assets`, and category slug / 唯一标识、大类和分类 |
| `title`, `title_zh`, `tags` | English title, Chinese lookup title, search phrases / 双语标题、检索词 |
| `aspect_ratio`, `doc` | Recommended canvas ratio and category page with fragment / 推荐画幅与文档锚点 |
| `category_en`, `category_zh`, `summary_zh` | Category labels and original short description / 双语分类与中文简介 |
| `prompt_en`, `prompt_zh` | English adaptation and original Chinese prompt / 英文译文及中文原文 |
| `style_en`, `style_zh` | Descriptive style labels, separate from the prompt / 示例画风名称 |
| `preview`, `preview_large` | Relative WebP paths, both null for text-only entries / 预览图相对路径，纯文字条目为 null |
| `source`, `source_url`, `template_url` | Credit, canonical homepage, direct link to the template with campaign parameters / 署名、官网、带来源标记的模板详情页链接 |

The first three rows describe the compact index. The full array includes every field. For example, search `roguelike` and `9:16`, then look up `mini-roguelike-skill` by ID. For components, search `asset-icons` separately. The sheet may have a different ratio.

轻量索引仅含上表前三行涉及的字段。比如搜「肉鸽」和「9:16」找到 `mini-roguelike-skill`，再按 ID 读取完整记录。另做技能图标时可在 `asset-icons` 找素材表，比例可单独设定。

The full dataset uses `template_url` to link to individual templates. The same ID appears in the page path and in `utm_content`. The source tag is `prompt_dataset` in this dataset, `agent_skill` in the bundled Skill and `github` in gallery links.

You can preview and copy without signing in. Select **使用模板** to sign in and load the original Chinese prompt. Paste translated or edited text into the editor yourself. Local lookup works offline.

完整数据中的 `template_url` 直达模板详情页。路径和来源参数中的内容标识都使用同一个模板 ID。可免登录预览和复制。点「使用模板」时再登录，编辑器会载入中文原文。英文版或改写稿请自行粘贴到编辑器。本地检索无需联网。

[License and preview exclusions · 许可及预览图说明](../LICENSE)

# 公众号封面生成 Skill

[简体中文](./README.md) | English | [日本語](./README.ja.md)

> 👉 See also [小红书封面制作 Skill](https://github.com/beatra-ai/xiaohongshu-cover-maker-skill)

Turn an article title, topic, or reference image into a WeChat Official Account cover, article hero image, or supporting visual, with space kept for the headline and focused refinement, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=wechat-article-cover-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Turn an article title, topic, or reference image into a WeChat Official Account cover, article hero image, post cover, or supporting article visual with headline-safe space and focused refinement. |
| **Models** | Qwen Image 3.0, MiniMax H3 Image, Qwen Image 2.0 Fast, Qwen Image 3.0 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3 |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. Each render uses credits on your Beatra account, and paid steps run only when you ask for that exact render or approve its card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="Two 2.35:1 WeChat Official Account article covers: a flat illustration for a remote-work article with the headline &quot;三个习惯，让远程办公不再焦虑&quot; rendered in the image, and a no-text clay-pot congee food photo with a quiet headline-safe area on the right. AI-generated with Beatra."></p>

*Two 2.35:1 WeChat Official Account article covers: a flat illustration for a remote-work article with the headline "三个习惯，让远程办公不再焦虑" rendered in the image, and a no-text clay-pot congee food photo with a quiet headline-safe area on the right. AI-generated with Beatra.*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`wechat-cover-maker`](skills/wechat-cover-maker) | [SKILL.md](skills/wechat-cover-maker/SKILL.md) | 0.3.5 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/wechat-cover-maker). Report issues there.

Also known as `wechat-article-cover` (installed under the Beatra slug `wechat-cover-maker`).

## Install

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/wechat-article-cover-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/wechat-article-cover-skill
claude plugin install wechat-cover-maker@wechat-article-cover-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/wechat-article-cover-skill
codex plugin add wechat-cover-maker@wechat-article-cover-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/wechat-article-cover-skill
copilot plugin install wechat-cover-maker@wechat-article-cover-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/wechat-article-cover-skill
```

As an Antigravity CLI plugin:

```bash
agy plugin install https://github.com/beatra-ai/wechat-article-cover-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/wechat-article-cover-skill wechat-cover-maker
```

Or clone this repository and copy `skills/wechat-cover-maker` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the wechat-cover-maker skill from https://github.com/beatra-ai/wechat-article-cover-skill (folder skills/wechat-cover-maker), then follow its SKILL.md to connect my Beatra account.
```

Tested in clean-room CI: Antigravity CLI (2026-11-09).

## Examples

<p align="center"><img src="assets/demo-2.webp" width="800" alt="Matching 1:1 share thumbnails for the same two articles: the remote-work headline set on two lines above the desk illustration, and a close-up of the clay-pot congee that stays readable at small size. AI-generated with Beatra."></p>

*Matching 1:1 share thumbnails for the same two articles: the remote-work headline set on two lines above the desk illustration, and a close-up of the clay-pot congee that stays readable at small size. AI-generated with Beatra.*

Ask your agent:

```text
Make the matching 1:1 share thumbnails for these two articles: the remote-work one with the headline "三个习惯，让远程办公不再焦虑" set on two lines above the desk illustration, and the congee one as a close-up that stays readable at small size.
```

Prompt:

```text
[1] 微信公众号文章分享缩略图，正方形 1:1 构图，科技与效率主题的扁平插画风格，与同一篇文章的横版封面保持一致。画面下半部分：一张整洁的家中书桌，一台打开的笔记本电脑、一杯冒热气的茶、一盆小绿植，清晨柔和的暖色阳光。画面上半部分是干净的浅米白色背景留白，在其中居中用粗体黑体、深藏青色（#1F2A44）横排写出标题，分两行，文字必须逐字准确：第一行“三个习惯，”，第二行“让远程办公不再焦虑”。标题字大、醒目，四周留足边距，远离画面边缘。配色：米白、深藏青、柔和的珊瑚橙点缀。在很小的尺寸下依然清晰可辨。除这两行标题外，画面中不要出现任何其他文字、字母、数字、标志或水印；电脑屏幕上不显示文字。 ||| [2] Square 1:1 share thumbnail for a WeChat Official Account lifestyle article about cooking a warming autumn clay-pot congee at home, matching the article's wide editorial food photography cover. One focal subject, large and centered slightly low: a dark glazed clay pot of steaming creamy rice congee with shredded ginger, sliced scallions and a few goji berries, a ceramic spoon resting on the rim, gentle steam rising, on a warm oak table with a folded oatmeal linen napkin and two small dried red dates beside it. Soft natural window light from the left, shallow depth of field, warm amber, cream and muted terracotta palette. Clear bold silhouette that stays recognizable at very small thumbnail size; the upper quarter is a calm out-of-focus warm cream wall. Keep the pot fully inside the frame with margin from all edges. No text, no letters, no typography, no logos, no watermark.
```

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Text — The article title, topic, or summary | — | — |
| **Input** | Image — Logo, portrait, product image, brand reference, or a draft to refine (optional) | JPG, PNG | up to 4 images per request |
| **Output** | Image — One 900 × 383 WeChat article cover, with a rendered short title or a clear headline area | PNG, JPG, WEBP | 1 image per request |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Uploads** — up to 100 MB per file; the per-model input limits below also apply
- **Text to image** — 11 models (Qwen Image 3.0, MiniMax H3 Image, Qwen Image 2.0 Fast, Qwen Image 3.0 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3); PNG; up to 4 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
- **Image to image** — 11 models (Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Gemini Nano Banana 3); PNG; up to 4 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
  - Input images: up to 4 per request, 10–20 MB each; BMP, GIF, JPEG, PNG, TIFF, WEBP
- **Image editing** — 8 models (Qwen Image 3.0, Qwen Image 2.0 Fast, MiniMax H3 Image, Qwen Image 3.0 Pro, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3); PNG; up to 4 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)
  - Input images: up to 4 per request, 10–20 MB each; BMP, GIF, JPEG, PNG, TIFF, WEBP

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Text to image 11; Image to image 11; Image editing 8 (Qwen Image 3.0, MiniMax H3 Image, Qwen Image 2.0 Fast, Qwen Image 3.0 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## What you get

- **One idea, one visual hook** — Reduce the article to a memorable subject, contrast, or metaphor instead of filling the cover with competing concepts.
- **Choose how the title belongs** — Place a short title in the image or reserve a calm, high-contrast area for typography added later.
- **Refine without losing direction** — Improve the focal point, hierarchy, lighting, color, and brand feel while keeping the accepted composition recognizable where possible.

## Use cases

- **Feature article covers** — Give long-form essays, interviews, and opinion pieces a focused hero visual that communicates the subject quickly.
- **Campaign and announcement headers** — Create a branded article header for launches, events, updates, and member communications.
- **Product and service explainers** — Build a cover around one product, benefit, or transformation while keeping the core subject easy to recognize.
- **Recurring editorial series** — Reuse consistent color, composition, and title-area decisions across a recognizable publishing series.

## FAQ

### What do I need to start a WeChat cover?

A title or topic is enough to begin. An article summary, audience, visual tone, target size, brand colors, logo, product, or portrait can help shape a more specific direction.

### Can the article title appear inside the image?

Yes. A short title can be included with a planned placement and contrast, or the cover can remain text-free with a safe area for precise typesetting later.

### Can I use an existing logo, product image, portrait, or brand reference?

Yes. Up to four visual references can guide the composition, style, subject, or brand direction, with the most important details stated clearly.

### How does the cover read at thumbnail size?

Safe margins, a clear hierarchy, and crops that suit each placement keep headlines, logos, faces, and edges readable at thumbnail size.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update wechat-cover-maker` or `gh skill update wechat-cover-maker`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=wechat-article-cover-skill).

## Links

- Skill page — https://beatra.ai/skills/wechat-cover-maker?utm_source=github&utm_medium=flagship&utm_campaign=wechat-article-cover-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=wechat-article-cover-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=wechat-article-cover-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)

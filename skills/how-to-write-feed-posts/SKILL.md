---
name: how-to-write-feed-posts
description: Write short Thai Feed posts for champ.patyatawee.com in the site's casual "กาวๆ" voice — one flowing paragraph of release/news commentary with light hype, a parenthetical reaction, one image, and source links. Covers frontmatter, image paths, and the build step.
license: MIT
compatibility: opencode
metadata:
  audience: developers
---

## What I do

- Defines the **short-form Feed voice**: a single casual Thai paragraph that reports a release or news item, states the key facts, and ends with a light reaction like `(ว้าวมาก)`.
- Shows the difference between a **short news blurb** (this skill) and a **long "กาวๆ" story** post (multi-section, multiple images).
- Covers the exact frontmatter, image paths, and build/verify steps for `feed/posts/`.

## When to use me

- The user asks for a short Feed post: "โพสสั้นๆ", "ลง feed", "เขียนสั้นๆ", "แปลอันนี้ลงโพสต์".
- The user pastes an English (or Thai) snippet and wants it turned into a Thai Feed post.
- The user asks for the casual "กาวๆ" tone for a quick update (new model, tool, game, repo, etc.).

For full articles use `how-to-write-blog-posts`; for long multi-image stories on the Feed (like the GTA6 post) use the same content format but write several paragraphs.

## The voice in one paragraph

Write like you are telling a friend what just dropped. **Spoken Thai, one flowing paragraph, 3–5 sentences.** No headings, no bold keywords, no bullet lists, no emoji spam. State facts plainly with spoken connectors — `บอกว่า`, `แถมมากับ`, `ด้วยนะ`, `ถูกปล่อยแล้ว` — and close with one short parenthetical reaction that sounds genuine: `(ว้าวมาก)`, `(คือดี)`, `(กาวมาก)`. Slight hype is fine; press-release language is not.

## The canonical example

This is the target style (use it as the reference when in doubt):

```markdown
วันนี้ตัว Qwen4-35B-A3B รวมถึงเวอร์ชัน quantized อย่าง GGUF ถูกปล่อยแล้ว benchmark บอกว่าโมเดลนี้ชนะ Qwen3.8-27B, Qwen3.8-Flash-Next และ Inkling-2-Mini แถมมากับ Engram และ context 1 ล้าน token แบบ native ด้วยนะ (ว้าวมาก)
```

Why it works:

- Opens with time + subject: `วันนี้ตัว … ถูกปล่อยแล้ว`
- Names the variants that matter: `รวมถึงเวอร์ชัน quantized อย่าง GGUF`
- States the comparison plainly: `benchmark บอกว่าโมเดลนี้ชนะ …`
- Adds the bonus with a spoken connector: `แถมมากับ … ด้วยนะ`
- Ends with a short, human reaction: `(ว้าวมาก)`
- Everything is in **one paragraph** — no structure imposed on a 3-sentence update.

## Structure (short blurb)

1. **Hook** — `วันนี้ [ของ] ถูกปล่อยแล้ว` / `[ของ] มาแล้ว`
2. **What it is + key spec** — the one or two facts that make it interesting.
3. **Benchmark / comparison** — `benchmark บอกว่า…`, `เทียบกับ…`
4. **Bonus** — `แถมมากับ…ด้วยนะ`
5. **Reaction** — one parenthetical at the end.
6. **Links** — source / download, after the paragraph (optional for a truly short post).

Aim for **3–5 sentences total**. If it needs headings or bullets, it is a blog post or a long Feed story, not a blurb.

## Title, excerpt, tags

- **Title**: Thai, punchy, may use `มาแล้ว!`, `!`, `แถม…`. It can be longer than the body and more clickbaity, but must stay accurate.
- **Excerpt**: condensed version of the body for the Feed card; keep it 1–2 sentences, plain text. It is what people read before clicking.
- **Tags**: lowercase kebab-case, 4–6, e.g. `[ai, qwen, llm, moe, opensource, local-llm]`.

## Frontmatter

Same schema as blog/feed posts:

```markdown
---
title: "Qwen4-35B-A3B มาแล้ว! ชนะ Qwen3.8-27B, Flash-Next และ Inkling-2-Mini แถม Engram + Context 1M แบบ Native"
date: 2026-12-04
tags: [ai, qwen, llm, moe, opensource, local-llm]
excerpt: "ตอนนี้เราได้ Qwen4-35B-A3B พร้อม quantized เวอร์ชันอย่าง GGUF แล้ว benchmark เคลมว่าชนะ Qwen3.8-27B, Qwen3.8-Flash-Next และ Inkling-2-Mini แถมมากับ Engram และ context 1 ล้าน token แบบ native"
image: Qwen4-35B-A3B/qwen4-frontier.png
lang: th
---
```

- `image` includes the post subfolder and is relative to `image/feed/`.
- `lang: th` for Thai-only posts (no `en.md` needed).
- Post folder name is the slug/URL: `feed/posts/Qwen4-35B-A3B/th.md` → `/feed/Qwen4-35B-A3B`.

## Images

- Prefer **one wide image** (benchmark chart, screenshot, product shot) — it doubles as the card image and the OG image.
- Files go in `image/feed/<Slug>/`.
- Frontmatter: `image: <Slug>/<file>.png` (must include the slug folder, not just the filename).
- Inline markdown: `![alt](../image/feed/<Slug>/<file>.png)` — paths are relative to `feed/`.
- Skip the image entirely for a pure text update if there is nothing good to show.

## Short vs. long Feed posts

| | Short news blurb (default) | Long "กาวๆ" story |
|---|---|---|
| Length | 3–5 sentences, one paragraph | Many paragraphs, several sections |
| Formatting | Plain prose, no headings/bold/bullets | Headings, bold terms, lists/tables if useful |
| Images | One wide image | Multiple inline images |
| Tone | Casual + one parenthetical reaction | Full hype/storytelling with jokes |
| Example | Qwen4-35B-A3B post | GTA6 post |

When the user says "โพสสั้น" / "สั้นๆ", default to the short blurb even if the source text is long — compress, do not restructure.

## Workflow

1. Read the source (user's snippet or the release page). Pull 2–3 verifiable facts.
2. Draft **one paragraph**, 3–5 sentences, in the voice above. Keep English technical terms as-is (`benchmark`, `context`, `quantized`, model names).
3. Write the frontmatter; quote the title; set `date` to today (`YYYY-MM-DD`).
4. Add one wide image to `image/feed/<Slug>/` and reference it.
5. Run `npm run build:blog` from the repo root.
6. Check for `✅ Generated: feed/<slug>.html` and `feed/index.html`; open both to verify the card, the paragraph, the image, and the links.
7. Commit the markdown, the image, **and** the regenerated `feed/*.html` files.

## Common pitfalls

- **Over-formatting** — headings, bold keywords, or bullets turn a 3-sentence update into a blog post and kill the voice. Keep it one paragraph.
- **Translating word-for-word** — restructure into natural spoken Thai instead of following English word order.
- **Press-release tone** — avoid `เราภูมิใจที่จะประกาศ`, `โซลูชันชั้นนำ`; write `ถูกปล่อยแล้ว`, `บอกว่า`, `แถมมากับ`.
- **Too many reactions/emoji** — one parenthetical at the end, maximum. No emoji rows.
- **Unverified claims** — benchmark numbers and comparisons must come from the source; do not invent scores.
- **Forgetting the build** — edits to markdown do nothing until `npm run build:blog`; generated `feed/*.html` are what get deployed.
- **Wrong image path** — frontmatter is `image: <Slug>/<file>` under `image/feed/`; inline paths start with `../image/feed/`.
- **Missing links** — a release post should end with the model page / repo / blog link so readers can verify.

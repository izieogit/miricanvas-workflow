# miricanvas-workflow
A personal Claude-based workflow for creating and publishing AI-generated design elements to Miricanvas DesignHub — prompts, SVG optimization, metadata, and seasonal planning for solo creators.

A personal Claude-based workflow for creating and publishing AI-generated design elements to **Miricanvas DesignHub**.  
Covers everything from prompt generation to upload — built for solo creators using ChatGPT (DALL·E) and Midjourney (via Nanobana).

---

## Features

- Dual prompt generation — ChatGPT and Midjourney prompts written side by side, with Korean translations
- Element type guidance — PNG cutouts, SVG vectors, GIF animations, and background patterns
- SVG optimization rules — color limits, path cleanup, and Illustrator export settings for Miricanvas editor compatibility
- Approval checklist — file specs, copyright, editor compatibility, and design quality
- Metadata generation — Korean title + up to 25 keywords, formatted for Miricanvas search ranking
- Seasonal calendar — production timing guide for 12 months of Korean seasonal content
- Upload registry — tracks completed elements to avoid redundant subjects
- Cross-platform guide — identifies which elements can also be listed on Adobe Stock

---

## How It Works

```
1. Topic Planning      →  Season calendar + registry conflict check
2. Prompt Generation   →  ChatGPT (DALL·E) + Midjourney (Nanobana) dual prompts
3. Image Evaluation    →  Approval checklist sign-off
4. File Optimization   →  Format, resolution, SVG rules (if applicable)
5. Metadata Writing    →  Korean title + keywords (after image is confirmed)
6. Upload & Registry   →  Upload → registry entry → next topic suggestion
```

> Metadata is written **after** the final image is confirmed — not before.  
> One file = one object. Sets, collections, or grouped items are rejected.

---

## Element Types

| Type | Format | Min Size | Max File Size | Key Rule |
|---|---|---|---|---|
| PNG Element | `.png` transparent | 700px | 50MB | Single object, clean cutout |
| SVG Element | `.svg` | — | **150KB** | Max 5 solid colors, no gradients |
| Background / Photo | `.jpg` `.png` | 2,000px | 50MB | 120dpi+ |
| GIF Animation | `.gif` | — | — | Subject must actually move |

---

## Prompt Structure

All prompts are provided in **English + Korean translation**.

### ChatGPT (DALL·E) — PNG Element

```
Flat vector illustration of [subject], [style] style,
[color palette], cute and clean design.
Single element only, one object centered in frame.
Transparent background, no shadow, no background, isolated element.
No watermark, no text, no logo, no signature.
Square composition, minimum 3000×3000px.
```

### Midjourney via Nanobana — SVG Source

```
flat vector illustration of [subject], [style] style,
[colors], white background, simple clean design,
single element only, one object centered,
solid color fills only, no gradient, no texture
--ar 1:1 --style raw --q 2
--no watermark, sparkle, signature, complex texture, gradient, shadow,
3d effect, photorealistic, background pattern, text, multiple objects, set, collection
```

---

## SVG Rules (Miricanvas Editor Compatibility)

SVG elements must pass all of the following before upload:

| Rule | Detail |
|---|---|
| File size | **150KB or under** after saving |
| Color count | Max **5 solid colors** — no gradients |
| Forbidden colors | `#FFFFFF`, `#353840` — invisible against editor background |
| Outline Stroke | All strokes expanded to fills |
| Create Outlines | All text converted to outlines |
| Open paths | None — all paths must be closed |
| Anchor points | Minimized to reduce file size |
| Fit to Artwork Bounds | Must be applied before export |
| Grouping | All objects grouped |
| Crack check | Test against black background in Miricanvas editor |

---

## Approval Checklist

**File Specs**
- [ ] PNG: 120dpi+, min 700px, transparent background (PNG-24), under 50MB
- [ ] SVG: 150KB or under, max 6,000px
- [ ] Correct file extension

**Copyright & Content**
- [ ] 100% original work — no tracing, copying, or brand character imitation
- [ ] No watermark, signature, or ✦ symbol
- [ ] No trademarks or logos
- [ ] All fonts and sources cleared for commercial use
- [ ] No sensitive, violent, or discriminatory content

**SVG Editor Compatibility**
- [ ] 150KB or under
- [ ] Max 5 solid colors, no forbidden colors (`#FFFFFF`, `#353840`)
- [ ] Outline Stroke applied
- [ ] Create Outlines applied
- [ ] No open paths
- [ ] Fit to Artwork Bounds applied
- [ ] All objects grouped
- [ ] No cracks (black background test passed)

**Design Quality**
- [ ] Single object per file
- [ ] Clean cutout — no stray pixels or white fringing (PNG)
- [ ] No unnecessary whitespace
- [ ] Not a color-swap duplicate of an existing element

---

## Metadata Format

```
Title: [Subject] [Season / Context]

Keywords (up to 25, comma-separated):
키워드1, 키워드2, 키워드3, ...
```

**Title rules:** Korean only. No words like 일러스트, 아이콘, 요소, 플랫, 벡터, 디자인, 카와이.

**Keyword formula:**
`[Core subject] + [Color] + [Season] + [Mood] + [Use case]`

---

## Seasonal Calendar

| Month | Key Themes |
|---|---|
| Jan | New Year, Lunar New Year, Winter |
| Feb | Valentine's Day, Graduation |
| Mar–Apr | Spring, Cherry blossoms, School start |
| May | Children's Day, Parents' Day, Teachers' Day |
| Jun–Aug | Summer, Beach, Watermelon |
| Sep | Autumn, Chuseok |
| Oct | Halloween, Fall foliage |
| Nov | CSAT season, Late autumn |
| Dec | Christmas, Year-end |

> ⚠️ Submit for approval **4–6 weeks** before the season. Review takes 1–2 weeks — start production **6–8 weeks** ahead.

---

## Cross-Platform Sales (Adobe Stock)

| Miricanvas Type | Adobe Stock | Notes |
|---|---|---|
| PNG (flat illustration) | ✓ Illustration | Needs 3,000px+, sRGB, white background |
| SVG | ✗ Not supported | Convert to PNG/JPEG first |
| Background / Photo | ✓ Photo or Illustration | Check resolution |
| GIF | ✗ Not supported | — |

---

## Tech Stack

| Tool | Role |
|---|---|
| Claude (claude.ai) | Skill runner — prompts, checklists, metadata |
| ChatGPT (DALL·E) | PNG element and background generation |
| Midjourney via Nanobana | Illustration-style SVG source generation |
| Adobe Illustrator | SVG optimization — Outline Stroke, Fit to Artwork, color reduction |

---

## Repository Structure

```
miricanvas-workflow/
└── SKILL.md        # Full Claude skill — workflow, prompts, checklists, registry
```

---

## License

MIT License  
Prompt templates and workflow documentation are shared for personal and reference use.  
Images generated using this workflow are subject to the terms of the respective AI tools and Miricanvas contributor guidelines.

---
locale: en
translationKey: chatgpt-images-2-5-guide
title: "ChatGPT Images 2.5 Guide: New Features, Editing & API Pricing"
headline: "ChatGPT Images 2.5: new features, practical prompting, and API pricing"
description: "Explore ChatGPT Images 2.5 templates, Sketch input, localized edits, and GPT-Image-2.5 Flare vs Sunburst API pricing. Rechecked Dec 16, 2026."
summary: "ChatGPT Images 2.5 brings faster generation, tighter multi-turn editing, templates, and Sketch layouts into one workflow. Here is how to use it in ChatGPT and how developers choose between Flare and Sunburst on the API."
category: AI Tool Insights
pubDate: 2026-12-16
updatedDate: 2026-12-16
author: Mark
service: General
tags:
  - ChatGPT Images 2.5
  - GPT-Image-2.5
  - AI Image Generation
  - Image Editing
  - OpenAI API
relatedTranslationKeys:
  - chatgpt-image-2-guide
  - chatgpt-go-plus-pro-codex-api-guide
  - codex-claude-cursor-instructions-guide
topOffer:
  title: FamilyPro ChatGPT plans from USD 5.5
  subtitle: Optional third-party channel · Clear activation · Post-purchase support
  buttonText: View ChatGPT plan options
  buttonLink: https://familypro.io/en/products/chatgpt?invite=7Dfd94eb
draft: false
---

OpenAI launched **ChatGPT Images 2.5** on September 8, 2026, improving generation speed, fine detail, and multi-turn editing consistency while adding templates, **Sketch** layouts, and comment-based localized edits inside ChatGPT.

For everyday users, posters, product shots, and photo edits require fewer restarts. For developers, the API exposes two specialized models—`gpt-image-2.5-flare` for fast everyday generation and `gpt-image-2.5-sunburst` for high-precision creative work and iterative editing.

Feature and API token rates below were checked on **2026-09-09** (rechecked **2026-12-16**: Images 2.5 remains ChatGPT's main production image experience alongside rolling `GPT-Image-2.5/2.6` API variants, with no official public "Images 3.0" release). Prices and plan limits are **for reference only**; confirm current rates on ChatGPT's pricing page and the OpenAI API console.

## 1. What actually changed in ChatGPT Images 2.5

Rather than simply making one-off generations prettier, Images 2.5 turns creation and revision into a repeatable loop.

### 1.1 Faster generation with cleaner detail

Images 2.5 cuts generation latency while sharpening faces, products, and complex scenes. Shorter waits matter most when iterating on social graphics, product staging, or rough concepts where the first output is rarely the final asset.

### 1.2 Better subject preservation across multi-turn edits

A classic pain point in image editing is changing a background only to see the subject's face or product shape drift. Images 2.5 focuses on preserving identity, layout, and key visual anchors across consecutive edits—though human review is still essential for brand logos, exact product geometry, and dense text.

### 1.3 Comment directly on the image to request local edits

On supported mobile apps, you can open an image and leave natural-language comments pinned to specific areas. Compared with re-describing the entire scene, pinned comments make typo fixes, color tweaks, and object swaps far less likely to disturb unrelated regions.

### 1.4 Use Sketch for layouts that are hard to describe in words

Spatial instructions like "put the bottle in the lower right, have the person lean in from the left, and leave the top quarter blank for a headline" are tedious to type accurately. Typing `@` and choosing **Sketch** on mobile lets you draw a rough layout first, then layer style and copy on top.

### 1.5 Start from templates and shareable prompts

The Images tab includes built-in templates for posters, merch, and common formats, plus shareable image prompts so teammates can remix a working structure instead of copying partial screenshots.

## 2. Practical workflows inside ChatGPT

You can generate images directly in any chat thread or start from the dedicated Images page. Images 2.5 is available across ChatGPT tiers, though speed, limits, and advanced features vary by plan.

### 2.1 Text-to-image with explicit constraints

Skip vague style buzzwords and specify purpose, subject, composition, exact text, and exclusions:

```text
Create a vertical promotional poster for a mobile social feed.
Center a clear glass of iced hazelnut latte on a warm gray studio table,
leaving the top quarter clean for text.

Headline (exact text): Autumn Hazelnut Latte
Subheadline: Available This Friday

Restrained commercial photography style, no cartoon illustration, no brand logos,
crisp legible typography.
```

Once the composition works, refine incrementally ("keep the cup and lighting, change only the backdrop to deep forest green") rather than rewriting the entire prompt.

### 2.2 Editing an uploaded photo

Separate what must stay locked from what can change:

```text
Replace only the background with an evening city rooftop terrace and match the ambient lighting.
Preserve the person's face, hair, pose, clothing pattern, and framing exactly.
Do not add extra people or text.
```

### 2.3 Combining templates and Sketch

Use templates when the deliverable format is standard (poster, flyer, product mockup). Reach for Sketch when element placement is unusual; you can draw the layout first and refine lighting, materials, and copy in follow-up turns.

## 3. A reliable 6-part prompting checklist

1. **Purpose**: social poster, product hero shot, avatar, or infographic.
2. **Subjects & placement**: who or what is in frame and where each element sits.
3. **Visual direction**: photography vs illustration, lighting, palette, texture.
4. **Exact copy**: quote required text verbatim and specify language.
5. **Locks & exclusions**: what must not change and what must not appear.
6. **Output specs**: orientation, target size, format, or transparent background.

Avoid asking the model to overhaul ten linked details in one turn. Lock layout and subject first, then dial in text and local adjustments.

## 4. Choosing Flare vs Sunburst on the OpenAI API

The API offers two GPT-Image-2.5 models with identical published token rates. The difference is speed versus editing precision—and how many tokens a given job actually consumes:

| Model | Positioning | Best fit |
| --- | --- | --- |
| `gpt-image-2.5-flare` | Fast, high-quality everyday image generation | Social assets, rapid prototyping, visual search, batch generation |
| `gpt-image-2.5-sunburst` | Higher precision for complex generation and editing | Commercial deliverables, product shots, brand assets, multi-turn edits |

Start with `gpt-image-2.5-flare` as your default unless strict subject fidelity or multi-step editing precision matters more than latency; then benchmark `gpt-image-2.5-sunburst` on the same test prompts.

### 4.1 Minimal JavaScript example (Image API)

```js
import OpenAI from "openai";
import fs from "node:fs";

const openai = new OpenAI();

const result = await openai.images.generate({
  model: "gpt-image-2.5-flare",
  prompt: "Minimalist tech event poster on a deep navy background, exact title: Future Workflows",
  quality: "medium",
  size: "1024x1536",
});

const image = Buffer.from(result.data[0].b64_json, "base64");
fs.writeFileSync("poster.png", image);
```

Use the Image API for direct generation/editing, or the Responses API (`image_generation` tool) when a primary reasoning model needs to decide when to generate or revise an image. Both models support `low`, `medium`, `high`, `xhigh`, `max`, and `auto` quality settings.

## 5. How ChatGPT Images 2.5 pricing works

Keep consumer plans and API billing separate: generating images inside ChatGPT draws on your subscription allowance, while API calls bill per token separately.

### 5.1 ChatGPT subscriptions

OpenAI does not publish permanent fixed daily image caps across every plan; throughput and limits shift with plan tier and demand. Use Free for occasional tests, Go or Plus for regular creation, and Pro or team plans when heavy volume or advanced capabilities (such as `Images with thinking`) are required.

### 5.2 API token pricing

Checked **2026-09-09** (for reference only; identical published rates for Flare and Sunburst):

| Billing item | USD per 1M tokens |
| --- | ---: |
| Text input | $5.00 |
| Cached text input | $1.25 |
| Image input | $8.00 |
| Cached image input | $2.00 |
| Image output | $30.00 |

Total request cost combines prompt text tokens, any uploaded reference image tokens, and generated image output tokens (plus the main model's tokens if invoked via the Responses API). Official low-end calculator examples start around **$0.00588 per image** for output alone, but real per-image cost depends on size, quality, and edits—always log the `usage` object on your own prompts before projecting monthly spend.

## 6. Who should switch to Images 2.5

If your workflow depends on legible poster copy, product background swaps, consistent character edits, or rough-sketch-to-layout iteration, Images 2.5 is a clear step up from Images 2.0. Test three real tasks on your current ChatGPT tier before upgrading, and on the API benchmark Flare first before escalating only precision-critical steps to Sunburst.

## References

- [GPT-Image-2.5 Flare model documentation](https://developers.openai.com/api/docs/models/gpt-image-2.5-flare)
- [GPT-Image-2.5 Sunburst model documentation](https://developers.openai.com/api/docs/models/gpt-image-2.5-sunburst)
- [OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation)
- [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)

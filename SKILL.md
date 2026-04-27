---
name: social-media-brand-asset
description: >
  Recreate any social media post as a branded asset using custom colors and fonts.
  Use this skill whenever the user wants to: take a social media URL or post text and
  redesign it with their own brand identity, generate on-brand post cards, stories, or
  banners from existing content, apply brand colors/fonts to social content, or build
  a brand asset creator tool. Trigger on phrases like "brand this post", "recreate with
  my colors", "make it match my brand", "social media asset", "branded template",
  "post card generator", or any mention of converting social content to brand style.
  Also trigger when the user pastes a social media URL and mentions colors or fonts.
---

# Social Media Brand Asset Creator

Recreates social media posts (from URL or pasted text) as polished branded assets
using the user's own colors, fonts, and identity. Outputs a ready-to-use HTML card
in Post, Story, or Banner format.

## When to use this skill

- User pastes a Twitter/X, Instagram, LinkedIn, or Facebook URL and wants it restyled
- User wants to repurpose a competitor's or inspiration post in their brand style
- User wants to generate a social asset from scratch matching their brand guidelines
- User is building a brand asset generator tool or social media planner

## Inputs to collect

Before generating, confirm these brand parameters:

| Parameter | Description | Default |
|-----------|-------------|---------|
| `post_content` | Post text or URL to recreate | required |
| `platform` | twitter / instagram / linkedin / facebook | twitter |
| `primary_color` | Main brand color (hex) | #7C3AED |
| `secondary_color` | Accent color (hex) | #F59E0B |
| `background_color` | Card background (hex) | #1E1B4B |
| `text_color` | Body text color (hex) | #F8FAFC |
| `heading_font` | Google Font for headings | Montserrat |
| `body_font` | Google Font for body text | Inter |
| `brand_handle` | Brand name or @handle | @yourbrand |
| `format` | post / story / banner | post |

If the user provides a URL but the content is inaccessible (blocked by auth/scraping),
ask them to paste the text directly.

---

## Generation workflow

### Step 1 — Collect brand settings
If any required inputs are missing, ask for them. You can show the interactive widget
(see `references/widget.md`) so the user can fill them in visually.

### Step 2 — Extract content
- If URL provided: attempt to fetch and extract the post text, handle, and hashtags
- If text provided: use it directly
- Identify platform from URL pattern or user selection

### Step 3 — Call Claude API to generate the asset
Use the Anthropic API (`/v1/messages`) with `claude-sonnet-4-20250514`.

Prompt structure:
```
You are a social media designer. Recreate the following post as a branded asset.

BRAND PARAMS:
- Primary: {primary_color}
- Secondary: {secondary_color}
- Background: {background_color}
- Text: {text_color}
- Heading font: {heading_font}
- Body font: {body_font}
- Handle: {brand_handle}
- Platform: {platform}
- Format: {format}

ORIGINAL CONTENT:
{post_content}

Return ONLY a self-contained HTML snippet styled entirely with the brand params above.
Use only inline styles. Embed Google Fonts. Do not use any other colors.
```

### Step 4 — Render and offer download
- Render the HTML in the preview panel
- Offer download as `.html` file
- Allow switching between Post / Story / Banner formats without re-generating content

---

## Format specifications

### Post card
- Width: 400px, height: auto
- Prominent handle at top
- Body text center-stage
- Hashtags in secondary color at bottom
- Optional CTA button

### Story (vertical)
- Width: 280px, height: 480px
- Bold headline layout
- Large brand color background
- Minimal text, high visual impact

### Banner (horizontal)
- Width: 560px, height: 200px
- Single key message
- Brand handle on right
- CTA on left or inline

---

## Platform style guidelines

See `references/platform-styles.md` for per-platform typography, tone, and layout rules.

---

## Error handling

| Situation | Response |
|-----------|----------|
| URL not scrapable | Ask user to paste post text directly |
| Invalid hex color | Show error inline, keep previous value |
| API timeout | Show retry button, keep brand settings intact |
| Font not loading | Fall back to system sans-serif |

---

## Output quality checklist

Before presenting the asset, verify:
- [ ] Only brand colors used — no external palette bleed
- [ ] Both fonts loaded from Google Fonts
- [ ] Brand handle visible and prominent
- [ ] Hashtags present and styled with secondary color
- [ ] Layout matches requested format dimensions
- [ ] Content is rewritten to sound on-brand (not just copy-pasted)

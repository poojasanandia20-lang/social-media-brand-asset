# Social Media Brand Asset Creator

Turn any social media post into a branded asset — instantly. Paste a URL or post text,
set your brand colors and fonts, and get a pixel-perfect card ready to share or download.

---

## What it does

- **Input**: Any social media post URL (Twitter/X, Instagram, LinkedIn, Facebook) or pasted text
- **Output**: A styled HTML asset in your brand colors and fonts — Post card, Story, or Banner
- **AI-powered**: Claude rewrites and redesigns the content to match your brand voice

---

## Features

| Feature | Description |
|---------|-------------|
| URL or text input | Paste a link or the raw post copy |
| 4 platforms | Twitter, Instagram, LinkedIn, Facebook — each with its own layout rules |
| Full brand control | 4 custom colors + 2 Google Fonts |
| 3 format outputs | Post card, Story (vertical), Banner (horizontal) |
| AI rewrite | Content is adapted to your brand voice, not just restyled |
| Download | Export as `.html` file for use anywhere |

---

## Quick start

1. Open the tool (see **Running locally** below or use the Claude artifact)
2. Paste a social media URL or post text into the content box
3. Choose your platform
4. Set your 4 brand colors using the color pickers or hex inputs
5. Choose your heading and body Google Fonts
6. Enter your brand handle
7. Click **Generate brand asset**
8. Switch between Post / Story / Banner tabs
9. Click **Download as HTML** to save

---

## Project structure

```
social-media-brand-asset/
├── SKILL.md                        # Claude skill definition and workflow
├── README.md                       # This file
└── references/
    ├── platform-styles.md          # Per-platform layout, tone, typography guide
    └── widget.md                   # Interactive UI widget spec (for Claude artifact)
```

---

## Running locally

The tool is a single self-contained HTML file with no build step required.

```bash
# Clone or download the project
git clone https://github.com/yourname/social-media-brand-asset

# Open in browser
open index.html
# or
python -m http.server 8080
```

The `index.html` makes calls to the Anthropic API. You'll need:

```bash
# Set your API key (the artifact version handles this automatically in Claude.ai)
export ANTHROPIC_API_KEY=your_key_here
```

Or add it directly in `index.html` where the fetch call is made.

---

## Using as a Claude skill

This project ships with a `SKILL.md` that lets Claude use this workflow automatically.

To install the skill in Claude Code:
```bash
cp -r social-media-brand-asset ~/.claude/skills/
```

Once installed, Claude will trigger this skill when you say things like:
- *"Recreate this Instagram post with my brand colors"*
- *"Turn this tweet into a branded card"*
- *"Make a LinkedIn banner using #7C3AED and Montserrat"*

---

## Brand parameters reference

| Parameter | Type | Example |
|-----------|------|---------|
| Primary color | Hex | `#7C3AED` |
| Secondary color | Hex | `#F59E0B` |
| Background color | Hex | `#1E1B4B` |
| Text color | Hex | `#F8FAFC` |
| Heading font | Google Font name | `Montserrat` |
| Body font | Google Font name | `Inter` |
| Brand handle | String | `@yourbrand` |
| Platform | Enum | `twitter \| instagram \| linkedin \| facebook` |
| Format | Enum | `post \| story \| banner` |

---

## Format dimensions

| Format | Width | Height | Best for |
|--------|-------|--------|----------|
| Post card | 400px | Auto | Twitter, LinkedIn, Facebook feed |
| Story | 280px | 480px | Instagram Stories, TikTok |
| Banner | 560px | 200px | LinkedIn/Facebook cover, event headers |

---

## Tech stack

- **Frontend**: Vanilla HTML/CSS/JS (no framework, no build step)
- **AI**: Anthropic Claude API (`claude-sonnet-4-20250514`) via `/v1/messages`
- **Fonts**: Google Fonts (loaded at runtime)
- **Output**: Self-contained HTML file

---

## Extending the tool

### Add a new platform
1. Add the option to the `<select id="platform">` in `index.html`
2. Add layout rules to `references/platform-styles.md`
3. Update the AI prompt in `generateAsset()` to reference the new platform

### Add a new format
1. Add a tab button in `.format-tabs`
2. Define dimensions in the format spec comment in `generateAsset()`
3. Add to the `references/platform-styles.md` card size tables

### Add image export (PNG/JPG)
Use the `html2canvas` library:
```javascript
import html2canvas from 'html2canvas';
const canvas = await html2canvas(document.getElementById('previewArea'));
canvas.toBlob(blob => saveAs(blob, 'brand-asset.png'));
```

---

## Roadmap

- [ ] PNG/JPG export via html2canvas
- [ ] Save brand kit (persist colors/fonts to localStorage)
- [ ] Multiple asset sizes in one click (post + story + banner)
- [ ] Upload brand logo to include in asset
- [ ] Batch mode — process multiple posts from a CSV
- [ ] Canva / Figma export integration

---

## License

MIT — free to use, modify, and distribute.

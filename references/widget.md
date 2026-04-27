# Widget Reference

Spec for the interactive Claude artifact UI for the brand asset creator.

## Layout

Two-column grid (1fr 1fr), min-height 600px:
- **Left panel**: Brand settings form (scrollable)
- **Right panel**: Preview area + format tabs

---

## Left panel — inputs

### URL / content
- `input[type=url]` — social post URL
- `textarea` — paste post text (fallback or primary)

### Platform selector
- `select` with options: twitter, instagram, linkedin, facebook

### Brand colors (2×2 grid)
Each color has:
- `input[type=color]` — visual picker (32×32px)
- `input[type=text]` — hex value (synced bidirectionally)
- Label: Primary / Secondary / Background / Text

Sync logic:
```js
function syncHex(colorId, hexId) {
  document.getElementById(hexId).value = document.getElementById(colorId).value;
}
function syncColor(hexId, colorId) {
  const val = document.getElementById(hexId).value;
  if (/^#[0-9a-fA-F]{6}$/.test(val)) document.getElementById(colorId).value = val;
}
```

### Brand handle
- `input[type=text]` — placeholder `@yourbrand`

### Font selectors
- Heading font `select`: Playfair Display, Montserrat, Oswald, Raleway, Merriweather, Bebas Neue
- Body font `select`: Inter, Lato, Source Sans Pro, DM Sans, Nunito

### Generate button
- Full-width, dark background
- Disabled + text change during API call
- Label: `Generate brand asset ↗`

---

## Right panel — preview

### Format tabs
Three pill buttons: Post card / Story / Banner  
Active state: filled dark background  
Switching formats re-renders existing generated HTML (no new API call needed)

### Preview area
- Dashed border when empty
- Placeholder: image icon SVG + instruction text
- Loading state: three bouncing dots + status message
- After generation: renders HTML directly into the div
- `align-items: flex-start` + `padding: 1rem` after content loads

### Download button
- Hidden until first generation
- Full-width, ghost style
- Downloads full HTML page wrapping the asset snippet

---

## API call

```js
const response = await fetch('https://api.anthropic.com/v1/messages', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1000,
    messages: [{ role: 'user', content: prompt }]
  })
});
const data = await response.json();
const html = data.content?.find(b => b.type === 'text')?.text || '';
const clean = html.replace(/```html|```/g, '').trim();
```

---

## State variables

```js
let currentFormat = 'post';   // 'post' | 'story' | 'banner'
let generatedHTML = '';        // last rendered HTML from API
```

`generatedHTML` is preserved so switching formats can re-render without a new API call.
The format is passed into the prompt so Claude adjusts layout at generation time.
For post-generation format switching, re-call `renderPreview(generatedHTML)` with the
new `currentFormat` context — or re-generate with the new format in the prompt.

---

## Google Fonts

Load all heading + body fonts upfront via a single `<link>` tag:

```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700
  &family=Montserrat:wght@400;600;700&family=Oswald:wght@400;600
  &family=Raleway:wght@400;600&family=Merriweather:wght@400;700
  &family=Bebas+Neue&family=Inter:wght@400;500;600&family=Lato:wght@400;700
  &family=Source+Sans+Pro:wght@400;600&family=DM+Sans:wght@400;500
  &family=Nunito:wght@400;600&display=swap" rel="stylesheet">
```

This ensures fonts are available before the asset renders.

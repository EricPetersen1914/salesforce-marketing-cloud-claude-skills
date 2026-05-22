---
name: cms-preview
description: "Preview Marketing Cloud Advanced content (emails, landing pages, forms, SMS) in an interactive visual playground. Accepts pasted HTML from code view, a CMS content key, or a local HTML file path. Provides live controls for viewport, colors, and typography. Generates a natural-language change prompt to copy back to cms-content."
allowed-tools:
  - Bash
  - Read
  - Write
---

# CMS Preview — Interactive Content Preview Playground

## User's Request

$ARGUMENTS

## Instructions

You are previewing Salesforce Marketing Cloud Advanced content in a pre-built interactive playground. The playground template is already built — your job is to get the content HTML, analyze it, build a small config object, inject both into the template, and open it.

---

## Step 1: Determine Input Type

Inspect `$ARGUMENTS`:

1. **Pasted HTML** — arguments contain `<!doctype`, `<html`, or substantial HTML markup → use directly as the content HTML
2. **Content key** — arguments match pattern `MC[A-Z0-9]{20,}` → fetch and render HTML (see Step 2b)
3. **File path** — arguments is a path ending in `.html` → read the file
4. **Empty / description only** — ask the user:

> "Please paste the HTML from Marketing Cloud's code view, or provide a CMS content key. To get the HTML: open the email/page in Marketing Cloud Advanced → click the `</>` code view icon → select all → copy."

---

## Step 2a: Prepare HTML from Pasted Input or File

Read or accept the HTML. If it contains `{{$link.OpenTrackUrl}}` or similar tracking tokens, replace the tracking image `src` with `#` to avoid console errors. Proceed to Step 3.

---

## Step 2b: Render HTML from Content Key

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py \
  --render <contentKey> \
  --output /tmp/cms-preview-source.html
```

Read the output file. Proceed to Step 3.

---

## Step 3: Analyze the HTML

Extract the following from the email HTML:

1. **Unique hex colors** — scan for `#[0-9A-Fa-f]{3,6}` patterns. Deduplicate and normalize to 6-digit lowercase. Group by role:
   - Most frequent light color → email background
   - Most frequent dark color → header/text (note if same color is used for both background sections AND text)
   - Bright/saturated color in buttons/links → CTA accent
   - Other distinctive colors → section background, border, secondary accent, etc.

2. **Images** — find all `<img>` elements. Extract the filename from the URL and the `alt` attribute.

3. **Email width** — find the main content width (typically `max-width:600px` or `width="600"`).

4. **Content type** — email (has subject/preheader or hidden preheader div), landing page, or form.

5. **Subject / preheader** — if present, extract from metadata div or hidden preheader `<div>`.

---

## Step 4: Build CONFIG and Inject into Template

### 4a. Read the template

```
Read /Users/epetersen/claudecodeprojects/april10project/.claude/skills/cms-preview/playground-template.html
```

### 4b. Build the CONFIG object

Build a JavaScript object literal following this exact shape:

```javascript
const CONFIG = {
  title: "<descriptive title from the email>",
  contentType: "<Email|Landing Page|Form>",
  subjectLine: "<subject line if email, or empty string>",
  emailWidth: 600,
  bodySize: 16,
  colors: [
    { key: "<uniqueKey>", label: "<Human Label>", value: "<#hexval>" },
    // ... one entry per distinct color role detected (typically 3-5)
  ],
  colorNote: "<optional note about shared colors, or empty string>",
  images: [
    { name: "<filename>", role: "<description of where it appears>" },
    // ... one per image found
  ],
  presets: {
    original: {
      label: "Original",
      colors: { /* same keys as colors array, with original values */ },
      bodySize: 16
    },
    light: {
      label: "Light Mode",
      colors: { /* lightened version */ },
      bodySize: 16
    },
    dark: {
      label: "Dark Theme",
      colors: { /* dark version */ },
      bodySize: 16
    },
    highContrast: {
      label: "High Contrast",
      colors: { /* high contrast version */ },
      bodySize: 18
    }
  },
  promptLabel: "the <content name> email"
};
```

**CONFIG field rules:**

| Field | How to populate |
|-------|----------------|
| `title` | From the email's `<title>` tag or subject line |
| `contentType` | `"Email"`, `"Landing Page"`, or `"Form"` |
| `subjectLine` | From the email metadata or preheader. Empty string if not an email |
| `emailWidth` | From the detected content width (usually `600`) |
| `bodySize` | Default `16` |
| `colors` | One entry per **distinct color role**. Use descriptive `key` names (camelCase) and human-readable `label` values. Typical keys: `emailBg`, `headerBg`, `bodyText`, `ctaBtn`, `sectionBg`, `border`. If two roles share the same hex value (e.g., header bg and body text are both `#13243f`), combine them into one entry with a label like `"Brand Dark (header + text)"` |
| `colorNote` | If colors are shared across roles, explain this (e.g., `"Header/footer and body text share #13243F. Changing Brand Dark affects all."`) |
| `images` | One entry per `<img>` with `name` (filename from URL) and `role` (e.g., `"header logo"`, `"hero image"`) |
| `presets.original` | Must use the exact detected color values |
| `presets.light` | Lighten backgrounds, slightly adjust header tones, keep CTA |
| `presets.dark` | Dark backgrounds, light text, keep CTA |
| `presets.highContrast` | Black/white backgrounds, bold CTA, bump bodySize to 18 |
| `presets.*.colors` | Must use the **same keys** as the `colors` array |
| `promptLabel` | Natural label like `"the Connections email"` — used in the prompt bar output |

### 4c. Prepare the email HTML for embedding

The email HTML will be embedded as a JavaScript template literal. Before injection:

1. **Escape backticks**: Replace all `` ` `` with `` \` ``
2. **Escape template expressions**: Replace all `${` with `\${`
3. **Strip tracking pixels**: Replace `{{$link.OpenTrackUrl}}` image `src` values with `#`

### 4d. Inject into template

Take the template content and perform two replacements:

1. Replace `/*__PLAYGROUND_CONFIG__*/` with the full `const CONFIG = { ... };` block from 4b
2. Replace `__EMAIL_HTML__` with the escaped email HTML from 4c

### 4e. Write the result

```
Write to /Users/epetersen/claudecodeprojects/april10project/cms-preview.html
```

---

## Step 5: Open in Browser

```bash
open /Users/epetersen/claudecodeprojects/april10project/cms-preview.html
```

---

## Step 6: Report to User

> **Preview is open in your browser.**
>
> Use the controls on the left to adjust colors, viewport, and typography. When you're happy with the changes, copy the prompt from the bottom bar and paste it back here — I'll apply those changes in Salesforce CMS via `/cms-content`.
>
> **Detected colors:**
> - (list each color with hex and role)
>
> **Images found:**
> - (list each image with name and role)

---

## Important Notes

- **Do not modify the template.** The template at `.claude/skills/cms-preview/playground-template.html` is static. Only inject into the two placeholder tokens.
- **The CONFIG `colors` array keys must match the preset color keys.** Every key in `presets.*.colors` must correspond to a `key` in the `colors` array.
- **Color replacement is global.** A hex color in the HTML is replaced everywhere it appears. If a color serves multiple roles, note this in `colorNote`.
- **Tracking pixels are harmless.** `{{$link.OpenTrackUrl}}` images will fail silently in preview.
- **Do not use the `sandbox` attribute** on the iframe.
- **If `$ARGUMENTS` is empty**, ask the user for input. Do not proceed without content.

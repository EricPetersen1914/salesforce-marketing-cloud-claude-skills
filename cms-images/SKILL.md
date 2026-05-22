---
name: cms-images
description: "Browse and search the Salesforce CMS image library. Lists all images with descriptive titles, recommends images by topic using semantic matching, and renders visual previews. Argument: topic or keyword to search for (e.g., 'healthcare', 'cybersecurity', 'conference'), or 'browse' to see everything."
allowed-tools:
  - Bash
  - Read
---

# CMS Images — Browse & Search Image Library

## User's Request

$ARGUMENTS

---

## Instructions

You are helping a marketing team member browse and search their Salesforce CMS image library. The Python script `cms_content.py` in the project root handles all API calls.

---

### Step 1: Fetch the Image Library

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --list-images --page-size 100
```

This returns all image assets with their titles and content keys.

---

### Step 2: Analyze the Request

Determine the user's intent from `$ARGUMENTS`:

- **Topic search** (e.g., "healthcare", "security", "retail") — semantically match image titles to the topic and present the best matches.
- **Browse all** (e.g., "browse", "show all", "what images do we have") — organize all images into thematic categories and present them.
- **Specific image** (e.g., a content key or exact title) — find that specific image and show its details.
- If `$ARGUMENTS` is empty or vague, default to **browse all**.

---

### Step 3: Present Results

**For topic searches**, use semantic matching — understand that the user's topic relates to image titles by meaning, not just keyword overlap. For example:

- "healthcare" matches: "Doctor And Nurses Reviewing Patient Notes", "Healthcare Team Meeting With Doctor And Tablet", "Nurse Helping Elderly Patient With Walker", "Colorful Pills Capsules On Wooden Spoon Blue Background", "Two Pharmacists Checking Medication On Shelves"
- "security" matches: "Isometric Cloud Security Fingerprint Auth Servers", "Hands Typing Laptop Cybersecurity Lock Overlay", "Woman Working In Data Center Server Room", "Two It Professionals In Server Room With Laptop"
- "conference" matches: "Diverse Crowd Networking At Conference Event", "Speaker At Podium With Microphone Formal Event", "Audience Clapping At Business Conference", "Woman Smiling Giving Presentation At Podium"

Present matching images in a table:

> **Images matching "healthcare":**
>
> | # | Image Title | Content Key |
> |---|-------------|-------------|
> | 1 | Healthcare Team Meeting With Doctor And Tablet | `MCGKCZXRJIBFCVXGAJTWSBRXLIDI` |
> | 2 | Doctor And Nurses Reviewing Patient Notes | `MC7IZPD3T6EZC3NJVY6ZJVNLJTJQ` |
> | 3 | Nurse Helping Elderly Patient With Walker | `MCH3DXONLOBZAJ3LBSSPK56Q5GDQ` |
> | 4 | Colorful Pills Capsules On Wooden Spoon Blue Background | `MCQIAG65LKAJHVFKKPFFHZDER6Q4` |
> | 5 | Two Pharmacists Checking Medication On Shelves | `MCRC3THRTQSBCKBDQKCKTQSJH6IA` |
>
> **Would you like to preview any of these? Tell me the number or name.**

**For browse all**, group images into categories based on their titles:

> **Your CMS Image Library (N images):**
>
> **Healthcare & Medical**
> - Healthcare Team Meeting With Doctor And Tablet (`MCGKCZXRJIBFCVXGAJTWSBRXLIDI`)
> - ...
>
> **Technology & Security**
> - Isometric Cloud Security Fingerprint Auth Servers (`MC33K275EGLVG5ZGVALMXCAQFXDU`)
> - ...
>
> **Business & Office**
> - Woman Laughing At Desk With Laptop Wide (`MCN44GRCEOVZBXNPFZEGDGRU3K5Y`)
> - ...
>
> **Events & Conferences**
> - ...
>
> **Backgrounds & Abstract**
> - ...
>
> **Would you like to preview any image? Tell me the number, name, or category.**

---

### Step 4: Preview Images

When the user asks to preview an image (by number, name, or content key), download it and display it:

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --download-image <contentKey>
```

This saves the image to `/tmp/`. Then use the Read tool to display it:

```
Read the file at the path returned by --download-image
```

After showing the image, display its details:

> **Image: Healthcare Team Meeting With Doctor And Tablet**
> - **Content Key:** `MCGKCZXRJIBFCVXGAJTWSBRXLIDI`
> - **File Size:** 14.85 MB
> - **Format:** JPEG
>
> To use this image in an email or landing page, use the `/cms-content` skill and reference content key `MCGKCZXRJIBFCVXGAJTWSBRXLIDI`.

If the user asks to preview multiple images, download and display each one sequentially.

---

### Step 5: Continue or Exit

After showing results or previews, ask if the user wants to:
- Search for a different topic
- Preview more images
- Use an image in content (direct them to `/cms-content`)

---

## Important Notes

- **Semantic matching is key.** Never do rigid keyword matching. Understand that "retail" relates to "Shop Owner Accepting Contactless Mobile Payment" and "Woman Using Tablet In Boutique Retail Shop", even if the word "retail" doesn't appear in both titles.
- **Logo images are separate.** The Welo brand logos (Welo W Horizontal, Welo Color Horizontal, etc.) are brand assets, not stock photography. Include them only if the user specifically asks about logos.
- **Image content keys** are the identifiers used in `lightning/image` blocks when building emails and landing pages via `/cms-content`.
- **Large files.** Some images are large (10+ MB). The download may take a moment. Report the file size after downloading.
- If `$ARGUMENTS` is empty, default to browsing all images with category grouping.
- Today's date is 2026-04-21.

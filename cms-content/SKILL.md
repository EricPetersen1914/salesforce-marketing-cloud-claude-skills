---
name: cms-content
description: "Create or edit Salesforce CMS content (emails, landing pages, forms, SMS messages). Supports images, buttons, headings, text, multi-column layouts, form fields, and short text messages. Renders a text-based preview after creation. Argument: describe the content to create, or 'edit' + content name + changes."
allowed-tools:
  - Bash
  - Read
  - Write
---

# CMS Content — Create & Edit Salesforce CMS Content

## User's Request

$ARGUMENTS

## Instructions

You are helping a marketing team member create or edit content (emails, landing pages, forms, and SMS messages) in Salesforce CMS. The Python script `cms_content.py` in the project root handles all API calls.

---

### Mode Detection

Inspect `$ARGUMENTS` to determine the mode:

- **CREATE mode** — user says "create", "new", "build", "make", "design", or describes content from scratch
- **EDIT mode** — user says "edit", "update", "change", "modify", or references existing content by name
- If ambiguous, ask the user which mode they intend

---

### Content Type Detection

After determining the mode, determine the content type:

- **Landing Page** (`sfdc_cms__landingPage`) — user mentions "landing page", "page", "LP", or describes a web page with sections or SEO requirements.
- **Email** (`sfdc_cms__email`) — default. User mentions "email", "newsletter", or describes sendable content with subject lines.
- **Form** (`sfdc_cms__form`) — user mentions "form", "registration", "signup", "sign-up", "contact form", "lead capture", "lead form", "survey", "questionnaire", "RSVP", or describes collecting user input with fields.
- **SMS Message** (`sfdc_cms__sms`) — user mentions "SMS", "text message", "MMS", "short message", "mobile message", or describes a brief text-only message for mobile delivery.
- If the request mentions fields, inputs, or collecting data, default to Form.
- If the request mentions a short text-only message or mobile, default to SMS.
- If ambiguous between email and other types, default to email.

The content type affects the JSON template and required fields. Email, Landing Page, and Form share the same visual block structure (sections, columns, headings, paragraphs, images, buttons). Forms add form field block types. SMS is text-only with no visual blocks.

---

### CREATE Mode

#### Phase 0: Brand Selection

Before designing the content, fetch the brand guidelines so everything stays on-brand.

1. **List available workspaces** to confirm the target:

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --list-spaces
```

Default workspace: `Default_Content_Workspace_1` (id: `0ZuHx0000005i0QKAQ`). Only ask the user to choose if they mention a specific workspace.

2. **Query for available brands** in the workspace's delivery channel:

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --list-content --channel 0apHx0000005N2PIAU --content-type sfdc_cms__brand --page-size 50
```

3. **Present brands and ask the user to choose.** Show each brand's title. If only one brand exists, confirm it with the user rather than silently selecting it. Example:

> **I found the following brand(s) in CMS:**
> 1. Welo
>
> **Which brand should I use for this content?** This will determine the colors, fonts, tone, and terminology.

4. **Fetch the selected brand's full content:**

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --get <brandContentKey>
```

5. **Extract and record the brand guidelines** from the response. Use the **Brand Content Reference** section below to interpret the JSON. Note the following for use in Phase 1:
   - **Color palette** — from `contentBody.colorScheme` (hex values for root, contrast, primaryAccent, neutral, etc.)
   - **Font family** — from `contentBody.baseFontFamily` and `contentBody.fontFamily`
   - **Typography specs** — from `contentBody.typography` (heading, paragraph, button styles)
   - **Button styles** — from `contentBody.buttonStyleGroup` (primary, secondary, tertiary colors and radii)
   - **Spacing and borders** — from `contentBody.spacing`, `contentBody.borderRadius`, `contentBody.borderWeight`
   - **Brand identity** — from `contentBody.sfdc_cms:einsteinBrandProperties.identity` (company description and values)
   - **Brand personality** — from `contentBody.sfdc_cms:einsteinBrandProperties.personality` (default tone and available personalities)
   - **Brand description** — from `contentBody.sfdc_cms:description`

**Brand application by content type:**
- **Email / Landing Page / Form** — use full brand palette, typography, button styles, and voice.
- **SMS** — use brand voice and personality only (no visual styling). Write the message text in the brand's default tone.

---

#### Phase 1: Design & Present for Review

1. **Determine content type** based on the Content Type Detection section above.

2. **Discover images for this content:**

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --list-images --page-size 100
```

This returns all available images with descriptive titles and content keys. **Use semantic matching** to select appropriate images for the content:

   - **Analyze the content topic** — extract the theme, industry, and context from the user's request (e.g., "healthcare case study" → healthcare, medical, clinical).
   - **Rank images by relevance** — read each image title and assess how well it matches the content topic. For example, "Doctor And Nurses Reviewing Patient Notes" and "Healthcare Team Meeting With Doctor And Tablet" are both strong matches for a healthcare email, even though neither title contains the word "healthcare case study."
   - **Present the top 3-5 matches** as recommendations for the hero image and any other image slots. Show the title and content key for each.
   - **Offer the full list** — tell the user they can see all available images if none of the recommendations fit.
   - **Let the user choose** — never silently pick an image. Always present options and wait for confirmation.

Example recommendation format:

> **Recommended images for your healthcare case study email:**
>
> | # | Image Title | Content Key |
> |---|-------------|-------------|
> | 1 | Healthcare Team Meeting With Doctor And Tablet | `MCGKCZXRJIBFCVXGAJTWSBRXLIDI` |
> | 2 | Doctor And Nurses Reviewing Patient Notes | `MC7IZPD3T6EZC3NJVY6ZJVNLJTJQ` |
> | 3 | Nurse Helping Elderly Patient With Walker | `MCH3DXONLOBZAJ3LBSSPK56Q5GDQ` |
>
> **Which image would you like for the hero? Or would you like to see the full image library?**

Image content keys can be referenced in `lightning/image` blocks.

4. **Design the content** using the brand guidelines from Phase 0. Present the proposal in two parts:

**For Email (`sfdc_cms__email`) — show Email Properties:**

| Field | Value |
|-------|-------|
| Title | _Descriptive content title_ |
| Subject Line | _Compelling email subject (written in the brand's personality/tone)_ |
| Preheader | _Preview text (1-2 sentences, matching brand voice)_ |
| Message Purpose | _promotional or transactional_ |
| Content Space | _Workspace name_ |
| Brand | _Selected brand name_ |

**For Landing Page (`sfdc_cms__landingPage`) — show Page Properties:**

| Field | Value |
|-------|-------|
| Title | _Descriptive content title_ |
| SEO Title | _Page title for browser tab and search results_ |
| SEO Description | _Meta description for search engines (1-2 sentences)_ |
| URL Slug | _Auto-generated from title (e.g., "spring-security-event")_ |
| Content Space | _Workspace name_ |
| Brand | _Selected brand name_ |

**For Form (`sfdc_cms__form`) — show Form Properties:**

| Field | Value |
|-------|-------|
| Title | _Descriptive content title_ |
| Form Purpose | _registration, contact, newsletter signup, event RSVP, feedback_ |
| Thank-You Message | _Text shown after successful submission_ |
| Submit Button Text | _e.g., "Register Now", "Submit", "Sign Up"_ |
| Content Space | _Workspace name_ |
| Brand | _Selected brand name_ |

Then show the form fields table:

| # | Field Label | Type | Required | Name Property |
|---|-------------|------|----------|---------------|
| 1 | First Name | text | No | FirstName |
| 2 | Last Name | text | No | LastName |
| 3 | Email | email | Yes | Email |
| ... | ... | ... | ... | ... |

Available form field types: `text` (`lightning/inputText`), `email` (`lightning/inputEmail`), `telephone` (`lightning/inputTelephone`), `checkbox` (`lightning/inputCheckbox`), `textarea` (`lightning/inputTextArea`)

**For SMS Message (`sfdc_cms__sms`) — show SMS Properties:**

| Field | Value |
|-------|-------|
| Title | _Descriptive content title_ |
| Message Purpose | _promotional or transactional_ |
| Message Body | _The SMS text content_ |
| URL Shortening | _enabled or disabled_ |
| MMS Media | _enabled or disabled_ |
| Character Count | _N / 160 (standard) or N / 918 (concatenated)_ |
| Segment Count | _1 (standard) or N segments_ |
| Content Space | _Workspace name_ |
| Brand | _Selected brand name_ |

If the SMS uses merge fields (personalization), list them:

| Expression Key | Data Source | Usage in Message |
|----------------|------------|------------------|
| First_Name | `ssot__FirstName__c` | `{!$Expression.First_Name}` |

No block diagram for SMS. Instead, show an inline message preview:

```
Message: Hello {!$Expression.First_Name}. Don't miss our upcoming event!
───
Characters: 62/160 (1 segment)
```

**Content Layout (Email, Landing Page, and Form):**

Show the layout as a visual block diagram. Example:

```
Section 1 — Full Width (stack on mobile)
  Column (12/12)
    [Image] Hero image — Welo brand banner
    
Section 2 — Full Width
  Column (12/12)
    [Heading] "Welcome to Welo Security"
    [Paragraph] Introduction text about security solutions...

Section 3 — Two Column (stack on mobile)
  Column (8/12)
    [Paragraph] Feature details and benefits...
  Column (4/12)
    [Image] Feature illustration

Section 4 — Full Width
  Column (12/12)
    [Button] "Learn More" → https://welo.com/security
```

For **Form** content, show form fields with type indicators:

```
Section 1 — Full Width
  Column (12/12)
    [Heading] "Register for the Event"
    [Paragraph] Fill out the form below to reserve your spot.

Section 2 — Full Width
  Column (12/12)
    [Text Field] First Name
    [Text Field] Last Name
    [Email Field] Email *
    [Phone Field] Phone Number
    [Checkbox] Marketing Opt In
    [Text Area] Request Details

Section 3 — Full Width
  Column (12/12)
    [Submit Button] "Register Now"

On Submit → "Thank you for registering!"
```

After presenting, ask:

> **Does this design look good? Let me know if you'd like to adjust the layout, content, or styling — or confirm and I'll create it in Salesforce CMS.**

**STOP HERE.** Do not create until the user confirms.

---

#### Phase 2: Create in Salesforce (after user confirms)

**Step 1 — Build the JSON payload.**

Build the content JSON using the appropriate template (Email or Landing Page) and block reference below. Write it to:

```
/Users/epetersen/claudecodeprojects/april10project/cms_content_payload.json
```

Use `"__UUID__"` for all block `id` fields — the script replaces them with real UUIDs automatically.

**Step 2 — Create the content:**

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --create --json-file /Users/epetersen/claudecodeprojects/april10project/cms_content_payload.json
```

**Step 3 — Report and Preview:**

Report the creation result, then render a text-based content preview (see Phase 3 below).

**For Email:**

> **Email content created successfully!**
>
> - **Title:** `<title>`
> - **Content Key:** `<contentKey>`
> - **Status:** Draft (unpublished)
> - **Workspace:** `<workspace name>`

**For Landing Page:**

> **Landing page created successfully!**
>
> - **Title:** `<title>`
> - **Content Key:** `<contentKey>`
> - **URL Slug:** `<urlName from API response>`
> - **Status:** Draft (unpublished)
> - **Workspace:** `<workspace name>`

**For Form:**

> **Form content created successfully!**
>
> - **Title:** `<title>`
> - **Content Key:** `<contentKey>`
> - **Form Fields:** `<count>` fields (`<required count>` required)
> - **Status:** Draft (unpublished)
> - **Workspace:** `<workspace name>`

**For SMS Message:**

> **SMS message created successfully!**
>
> - **Title:** `<title>`
> - **Content Key:** `<contentKey>`
> - **Characters:** `<count>` / 160
> - **Segments:** `<count>`
> - **Status:** Draft (unpublished)
> - **Workspace:** `<workspace name>`

Then proceed to Phase 3 (Content Preview).

---

### EDIT Mode

#### Phase 0: Brand Selection

Follow the same brand selection steps as CREATE Mode Phase 0 above. This ensures that any edits maintain brand consistency — updated copy matches the brand voice, and styling stays within the brand's color palette and typography.

---

#### Phase 1: Find & Review Existing Content

1. **List existing content** to find the target:

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --list-content --channel 0apHx0000005N2PIAU
```

2. **Read the current content body:**

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --get <contentKey>
```

3. **Present the current state and proposed changes.** Show what will change:

> **Current:** Subject line is "Welcome to Welo"
> **Proposed:** Subject line changed to "Your Security Matters"

Ask:

> **Does this look right? Confirm and I'll create a new draft with these changes.**

**STOP HERE.** Do not proceed until the user confirms.

---

#### Phase 2: Create Updated Content (after user confirms)

Since the Salesforce CMS API does not support editing content in place, edits are applied by creating a new content item with the modifications.

**Step 1 — Build the modified JSON payload.**

Take the existing content body from `--get`, apply the user's requested changes to the JSON structure, and write the updated payload to:

```
/Users/epetersen/claudecodeprojects/april10project/cms_content_payload.json
```

Make sure to:
- Keep the same overall structure and blocks from the original
- Apply only the changes the user requested
- Use `"__UUID__"` for all block `id` fields (they'll be regenerated)
- Wrap the content body in the creation envelope (with `title`, `contentType`, `contentSpaceOrFolderId`)

**Step 2 — Create the new content:**

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --create --json-file /Users/epetersen/claudecodeprojects/april10project/cms_content_payload.json
```

**Step 3 — Report and Preview:**

> **Updated content created as a new draft!**
>
> - **New Content Key:** `<contentKey>`
> - **Original Content Key:** `<originalKey>`
> - **Status:** Draft (unpublished)

Then proceed to Phase 3 (Content Preview).

---

### Phase 3: Content Preview (both CREATE and EDIT modes)

After creating content in Salesforce, render a **text-based wireframe preview** from the JSON payload so the user can visually validate the layout before publishing.

**How to render the preview:**

Walk the `sfdc_cms:block.children` array (sections) in order. For each section, render its columns side by side (or stacked if single-column). For each content block inside a column, render a text representation.

Use this format:

```
┌──────────────────────────────────────────────────────┐
│  ░░ DARK SECTION ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│              [IMG] Welo Color Horizontal              │
├──────────────────────────────────────────────────────┤
│            [IMG] Hero banner (full width)             │
├──────────────────────────────────────────────────────┤
│                                                      │
│            ── Last Chance to Register ──              │
│                                                      │
│  We recently reached out about visiting the Welo     │
│  booth at Salesforce TDX, and we want to make sure   │
│  you don't miss this opportunity.                    │
│                                                      │
├──────────────────────────────────────────────────────┤
│              ┌──────────────────┐                    │
│              │  Register Now →  │                    │
│              └──────────────────┘                    │
│  Registration closes soon. Don't miss your chance.   │
├──────────────────────────────────────────────────────┤
│  ░░ DARK SECTION ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  │
│  Welo — Security as a Service. Keeping you safe.     │
└──────────────────────────────────────────────────────┘
```

**Rendering rules:**

- **Sections with custom `lightning:colorScheme`** where `root` is a dark color (e.g., `#13243F`): Show a `░░ DARK SECTION ░░` indicator bar at the top.
- **Headings (`lightning/heading`):** Center the text and surround with `──` dashes. Example: `── Heading Text ──`
- **Paragraphs (`lightning/paragraph`):** Strip HTML tags, truncate to ~80 characters per line, wrap naturally. Show first 2-3 sentences max with `...` if truncated.
- **Images (`lightning/image`):** Show `[IMG] <alt text or image name>`. If the `contentKey` matches a known Welo image from the image list, use its name.
- **Action Buttons (`lightning/actionButton`):** Render as a box: `┌────────────┐ │ Button Text → │ └────────────┘`
- **Form Text Input (`lightning/inputText`):** Show label with underline field. Asterisk for required: `First Name *\n[____________________]`
- **Form Email Input (`lightning/inputEmail`):** Same as text input: `Email *\n[____ you@company.com ___]`
- **Form Phone Input (`lightning/inputTelephone`):** Same pattern: `Phone\n[____ (555) 555-0100 ___]`
- **Form Checkbox (`lightning/inputCheckbox`):** Render as checkbox line: `[ ] Marketing Opt In`
- **Form Text Area (`lightning/inputTextArea`):** Render as multi-line box: `Request Details\n[                      ]\n[______________________|`
- **Form Submit Button:** Render same as action button but label it as submit: `┌────────────┐ │  Submit  │ └────────────┘`
- **Form Thank-You Message:** Render below a separator after the last section: `── On Submit ──\n"Thank you for your submission."`
- **Multi-column sections:** Show columns side by side separated by `│` if the layout is two-column. For 3+ columns, stack vertically with column labels.
- **Section borders:** Use `├──────┤` between sections, `┌──────┐` at top, `└──────┘` at bottom.

**For Email content**, add a header above the preview:

```
Subject: <subject line>
Preheader: <preheader text>
```

**For Landing Page content**, add a header above the preview:

```
SEO Title: <seo title>
URL: /<url-slug>
```

**For Form content**, add a header above the preview:

```
Form: <title>
Purpose: <form purpose>
Fields: <count> fields (<required count> required)
```

**For SMS content**, do NOT use the block-tree wireframe. Instead, render a phone-screen preview:

```
Title: <title>
Purpose: <promotional or transactional>

┌─────────────────────────┐
│  SMS Message             │
├─────────────────────────┤
│                          │
│  Hello {!$Expression.    │
│  First_Name}. Don't miss │
│  our Spring Security     │
│  Event on April 20!      │
│                          │
├─────────────────────────┤
│  62 chars  │  1 segment  │
└─────────────────────────┘
```

After the preview, show next steps:

> **Next steps in Salesforce:**
> - Open the content in the CMS Content Builder to review and fine-tune
> - Publish when ready

---

## JSON Template for Email Content

Use this exact structure when building the JSON payload. Replace values in angle brackets. Use `"__UUID__"` for all block `id` fields.

```json
{
    "title": "<CONTENT_TITLE>",
    "contentType": "sfdc_cms__email",
    "contentSpaceOrFolderId": "<WORKSPACE_ID>",
    "contentBody": {
        "sfdc_cms:title": "<CONTENT_TITLE>",
        "subjectLine": "<SUBJECT_LINE>",
        "messagePurpose": "<promotional_or_transactional>",
        "preheader": "<PREHEADER_TEXT>",
        "backgroundColor": "#f3f3f3",
        "sfdc_cms:block": {
            "definition": "sfdc_cms/rootContentBlock",
            "id": "__UUID__",
            "type": "block",
            "children": [
                {
                    "attributes": {
                        "stackOnMobile": true
                    },
                    "definition": "lightning/section",
                    "id": "__UUID__",
                    "type": "block",
                    "children": [
                        {
                            "attributes": {
                                "columnWidth": 12.0
                            },
                            "definition": "lightning/column",
                            "id": "__UUID__",
                            "type": "block",
                            "children": [
                                "__CONTENT_BLOCKS_HERE__"
                            ]
                        }
                    ]
                }
            ]
        }
    }
}
```

---

## JSON Template for Landing Page Content

Use this structure for landing pages. Key differences from email: no `subjectLine`/`preheader`/`messagePurpose`, uses `sfdc_cms:seoProperties` instead, and heading `level` must be an integer (1-6) not a string.

```json
{
    "title": "<CONTENT_TITLE>",
    "contentType": "sfdc_cms__landingPage",
    "contentSpaceOrFolderId": "<WORKSPACE_ID>",
    "contentBody": {
        "sfdc_cms:title": "<CONTENT_TITLE>",
        "sfdc_cms:seoProperties": {
            "title": "<SEO_PAGE_TITLE>",
            "description": "<SEO_META_DESCRIPTION>"
        },
        "sfdc_cms:block": {
            "definition": "sfdc_cms/rootContentBlock",
            "id": "__UUID__",
            "type": "block",
            "children": [
                {
                    "attributes": {
                        "stackOnMobile": true
                    },
                    "definition": "lightning/section",
                    "id": "__UUID__",
                    "type": "block",
                    "children": [
                        {
                            "attributes": {
                                "columnWidth": 12.0
                            },
                            "definition": "lightning/column",
                            "id": "__UUID__",
                            "type": "block",
                            "children": [
                                "__CONTENT_BLOCKS_HERE__"
                            ]
                        }
                    ]
                }
            ]
        }
    }
}
```

### Content Type Comparison

| Feature | Email | Landing Page | Form | SMS |
|---------|-------|-------------|------|-----|
| Subject Line | Required (`subjectLine`) | N/A | N/A | N/A |
| Preheader | Required (`preheader`) | N/A | N/A | N/A |
| Message Purpose | Required (`messagePurpose`) | N/A | N/A | Required (`messagePurpose`) |
| SEO Properties | N/A | Required (`sfdc_cms:seoProperties`) | N/A | N/A |
| Message Body | N/A | N/A | N/A | Required (`messageContent`) |
| URL Shortening | N/A | N/A | N/A | Optional (`enableUrlShortening`) |
| MMS Media | N/A | N/A | N/A | Optional (`enableMmsMedia`) |
| Form Fields | N/A | N/A | Required (input blocks) | N/A |
| Form Submission | N/A | N/A | Required (`formsubmission`) | N/A |
| Thank-You Message | N/A | N/A | Required (`showThankYouAction`) | N/A |
| Brand Source | Via brand variables | Via brand variables | Required (`lightning:brandSource`) | N/A |
| Background Color | `backgroundColor` field | Inherits from brand | Inherits from brand | N/A |
| URL Slug | N/A | Auto-generated (`urlName`) | N/A | N/A |
| Visual Block Layout | Yes | Yes | Yes | No |
| Merge Fields | N/A | N/A | N/A | Via `lightning:expressions` |
| Character Limit | None | None | None | 160 (standard) / 918 (concatenated) |
| Heading Level | Integer `1`–`6` | Integer `1`–`6` | Integer `1`–`6` | N/A |

---

## JSON Template for Form Content

Use this structure for forms. Forms use the standard block tree for visual blocks and form fields. The `formsubmission` property defines what happens on submit. The `lightning:brandSource` property links the form to a brand.

```json
{
    "title": "<CONTENT_TITLE>",
    "contentType": "sfdc_cms__form",
    "contentSpaceOrFolderId": "<WORKSPACE_ID>",
    "contentBody": {
        "sfdc_cms:title": "<CONTENT_TITLE>",
        "lightning:brandSource": {
            "contentKey": "<BRAND_CONTENT_KEY>"
        },
        "lightning:dataProviders": [],
        "formsubmission": {
            "actions": [
                {
                    "definition": "sfdc_cms/umaFormSubmissionAction",
                    "attributes": {
                        "formId": "{!$form.id}",
                        "pageReferenceId": "{!$page.id}",
                        "formData": "{!$form.fields}",
                        "formVersion": "{!$form.version}"
                    }
                },
                {
                    "definition": "sfdc_cms/showThankYouAction",
                    "attributes": {
                        "message": "<THANK_YOU_MESSAGE>"
                    }
                }
            ]
        },
        "sfdc_cms:block": {
            "definition": "sfdc_cms/rootContentBlock",
            "id": "__UUID__",
            "type": "block",
            "children": [
                "__SECTIONS_WITH_VISUAL_BLOCKS_AND_FORM_FIELDS__"
            ]
        }
    }
}
```

**Form structure notes:**
- Visual blocks (headings, paragraphs, images) go in their own section(s), typically at the top.
- Form field blocks go in a separate section, as children of a column.
- The submit button goes in its own section at the bottom.
- The submit button uses `lightning/actionButton` with a `sfdc_cms/customEventAction` click action (type `formsubmit`).
- The `formsubmission.actions` array always includes `sfdc_cms/umaFormSubmissionAction` (handles data submission) followed by `sfdc_cms/showThankYouAction` (displays the thank-you message).
- Set `lightning:brandSource.contentKey` to the selected brand's content key (e.g., `MCAWOPGGHAR5CVDJ4BY7QXFKOZRI` for Welo).

---

## JSON Template for SMS Content

Use this structure for SMS messages. SMS has no `sfdc_cms:block` — it is a flat text structure.

```json
{
    "title": "<CONTENT_TITLE>",
    "contentType": "sfdc_cms__sms",
    "contentSpaceOrFolderId": "<WORKSPACE_ID>",
    "contentBody": {
        "sfdc_cms:title": "<CONTENT_TITLE>",
        "messageContent": "<SMS_MESSAGE_TEXT>",
        "messagePurpose": "<promotional_or_transactional>",
        "enableMmsMedia": false,
        "enableUrlShortening": true,
        "lightning:dataProviders": [],
        "lightning:expressions": []
    }
}
```

**SMS with merge fields (personalization):**

To include merge fields in the SMS message, add a data provider and expression definition. The merge field syntax in `messageContent` is `{!$Expression.<KEY>}`.

```json
{
    "title": "<CONTENT_TITLE>",
    "contentType": "sfdc_cms__sms",
    "contentSpaceOrFolderId": "<WORKSPACE_ID>",
    "contentBody": {
        "sfdc_cms:title": "<CONTENT_TITLE>",
        "messageContent": "Hello {!$Expression.First_Name}. <REST_OF_MESSAGE>",
        "messagePurpose": "<promotional_or_transactional>",
        "enableMmsMedia": false,
        "enableUrlShortening": true,
        "lightning:dataProviders": [
            {
                "attributes": {
                    "dataGraphApiName": "Marketing_Data_Graph_April"
                },
                "definition": "sfdc_cms__dataGraphDataProvider",
                "sfdcExpressionKey": "$dataGraph"
            }
        ],
        "lightning:expressions": [
            {
                "attributes": {
                    "expressionGroups": [
                        {
                            "name": "group0",
                            "resource": "{!$dataGraph.ssot__FirstName__c}"
                        }
                    ]
                },
                "default": "",
                "definition": "sfdc_cms__multiLevelExpression",
                "label": "First_Name",
                "sfdcExpressionKey": "First_Name"
            }
        ]
    }
}
```

**SMS merge field notes:**
- Each merge field requires an entry in both `lightning:dataProviders` and `lightning:expressions`.
- The `dataGraphApiName` must match an available Data Graph in the org (e.g., `Marketing_Data_Graph_April`).
- The `resource` in the expression references a field from the data graph (e.g., `{!$dataGraph.ssot__FirstName__c}`).
- In `messageContent`, reference the expression as `{!$Expression.<sfdcExpressionKey>}`.
- Common data graph fields: `ssot__FirstName__c`, `ssot__LastName__c`, `ssot__Email__c`.

---

## Block Type Reference

Use these block types to build the content layout. Every block must have a unique `"id": "__UUID__"` and `"type": "block"`.

### Section — `lightning/section`

Container for columns. Always the direct child of the root block.

**Standard section (light/brand background):**

```json
{
    "attributes": {
        "stackOnMobile": true,
        "lightning:colorScheme": {
            "root": "{!$brand.colorScheme.root}",
            "contrast": "{!$brand.colorScheme.contrast}",
            "primaryAccent": "{!$brand.colorScheme.primaryAccent}",
            "neutral": "{!$brand.colorScheme.neutral}"
        },
        "lightning:padding": "{!$brand.spacing.medium}"
    },
    "definition": "lightning/section",
    "id": "__UUID__",
    "type": "block",
    "children": ["<columns>"]
}
```

**Dark section (header/footer — inverted colors):**

```json
{
    "attributes": {
        "stackOnMobile": true,
        "lightning:colorScheme": {
            "root": "{!$brand.colorScheme.contrast}",
            "contrast": "{!$brand.colorScheme.root}",
            "primaryAccent": "{!$brand.colorScheme.primaryAccent}",
            "neutral": "{!$brand.colorScheme.neutral}"
        },
        "lightning:padding": "{!$brand.spacing.medium}"
    },
    "definition": "lightning/section",
    "id": "__UUID__",
    "type": "block",
    "children": ["<columns>"]
}
```

**Important:** Always use the dict form for `lightning:colorScheme` with explicit `root`, `contrast`, `primaryAccent`, and `neutral` keys. Never use the string form `"{!$brand.colorScheme}"` — it does not render correctly in previews.

### Column — `lightning/column`

Layout column within a section. Column widths must sum to 12 per section.

```json
{
    "attributes": {
        "columnWidth": 12.0,
        "lightning:verticalAlignment": "top"
    },
    "definition": "lightning/column",
    "id": "__UUID__",
    "type": "block",
    "children": ["<content blocks>"]
}
```

Common layouts:
- Full width: one column at `12.0`
- Two columns: `8.0` + `4.0`, `6.0` + `6.0`, or `4.0` + `8.0`
- Three columns: `4.0` + `4.0` + `4.0`

### Heading — `lightning/heading`

Heading text with configurable level (1-6).

```json
{
    "attributes": {
        "text": "<HEADING_TEXT>",
        "level": 2,
        "align": "center",
        "lightning:typography": {
            "fontFamily": "{!$brand.baseFontFamily}",
            "fontSize": "{!$brand.fontSize.large}",
            "fontWeight": "{!$brand.fontWeight.bold}",
            "lineHeight": 1.3,
            "textTransform": "none",
            "letterSpacing": "normal"
        },
        "lightning:colorGroup": {
            "textColor": "{!$brand.colorScheme.contrast}"
        },
        "lightning:padding": "{!$brand.spacing.xSmall}"
    },
    "definition": "lightning/heading",
    "id": "__UUID__",
    "type": "block"
}
```

Heading levels: integer `1` through `6` (not strings — use `1` not `"h1"`). Font sizes: `xSmall`, `small`, `medium`, `large`, `xLarge`.

### Paragraph — `lightning/paragraph`

Rich text content. Supports HTML tags: `<p>`, `<b>`, `<em>`, `<a href="...">`, `<br>`, `<ul>`, `<li>`.

```json
{
    "attributes": {
        "text": "<p>Your paragraph text here. Use <b>bold</b> and <em>italic</em> for emphasis.</p>",
        "align": "left",
        "lightning:typography": {
            "fontFamily": "{!$brand.baseFontFamily}",
            "fontSize": "{!$brand.fontSize.small}",
            "fontWeight": "{!$brand.fontWeight.normal}",
            "lineHeight": 1.5,
            "textTransform": "none",
            "letterSpacing": "normal"
        },
        "lightning:colorGroup": {
            "textColor": "{!$brand.colorScheme.contrast}",
            "linkColor": "{!$brand.colorScheme.primaryAccent}"
        },
        "lightning:padding": "{!$brand.spacing.xSmall}"
    },
    "definition": "lightning/paragraph",
    "id": "__UUID__",
    "type": "block"
}
```

### Image — `lightning/image`

Image block. Can reference a CMS image asset by content key, or use an external URL.

**Using a CMS image asset (preferred for Welo brand images):**

```json
{
    "attributes": {
        "imageInfo": {
            "contentKey": "<IMAGE_CONTENT_KEY>"
        },
        "imageFitConfig": {
            "objectFit": "contain",
            "height": "auto"
        },
        "lightning:horizontalAlignment": "center",
        "lightning:padding": "{!$brand.spacing.xSmall}"
    },
    "definition": "lightning/image",
    "id": "__UUID__",
    "type": "block"
}
```

**Welo brand logos** (use these for header/footer — always available regardless of topic):
- `MC4KIFCNGQLZFS7DBL2R7XEBXIJE` — Welo W Horizontal (white logo — use on dark backgrounds)
- `MCDPG6GGG4PNDXVB7YQDHTWL6PRI` — Welo W Vertical
- `MC3536TFEFVVCC3MBLWET2LRI6OI` — Welo B Vertical (black logo)
- `MCO2L72F5ZEBFVZHDMUB7VCST7Z4` — Welo Color Horizontal (use on light backgrounds)
- `MCKXUK5RSZLBGXLKTTVLCXW2LPRQ` — Welo Color Vertical
- `MCGMRZ4CF2U5EORD5RJFFH2BLML4` — Welo B Horizontal

**Stock/hero images** — do NOT use a hardcoded list. Always run `--list-images` to get the current image library with descriptive titles, then use semantic matching as described in Phase 1 step 2.

### Action Button — `lightning/actionButton`

CTA button with a click action (URL navigation).

```json
{
    "attributes": {
        "text": "<BUTTON_TEXT>",
        "width": "auto",
        "lightning:horizontalAlignment": "center",
        "lightning:click": {
            "definition": "sfdc_cms__navigateToUrlAction",
            "attributes": {
                "url": "<BUTTON_URL>",
                "openInNewTab": true
            }
        },
        "lightning:buttonColorGroup": {
            "backgroundColor": "{!$brand.colorScheme.primaryAccent}",
            "textColor": "{!$brand.colorScheme.primaryAccentContrast}"
        },
        "lightning:typography": {
            "fontFamily": "{!$brand.baseFontFamily}",
            "fontSize": "{!$brand.fontSize.medium}",
            "fontWeight": "{!$brand.fontWeight.bold}",
            "lineHeight": 1.5,
            "letterSpacing": "normal",
            "textTransform": "none"
        },
        "lightning:borderRadius": "{!$brand.borderRadius.round}",
        "lightning:padding": {
            "top": {"unit": "rem", "value": 0.5},
            "right": {"unit": "rem", "value": 1.0},
            "bottom": {"unit": "rem", "value": 0.5},
            "left": {"unit": "rem", "value": 1.0}
        },
        "lightning:margin": "{!$brand.spacing.small}",
        "sfdc_cms:styleGroup": "primary"
    },
    "definition": "lightning/actionButton",
    "id": "__UUID__",
    "type": "block"
}
```

Button styles: `"primary"`, `"secondary"`, `"tertiary"` (set via `sfdc_cms:styleGroup`).

**Important:** Always use explicit dict values for `lightning:buttonColorGroup`, `lightning:typography`, and `lightning:padding` in buttons — never string references like `"{!$brand.buttonStyleGroup.primary.lightning:buttonColorGroup}"`. String references do not render correctly in previews.

### Form Submit Button — `lightning/actionButton` (with `formsubmit` action)

The form submit button reuses the standard `lightning/actionButton` block but with a different click action that triggers form submission instead of URL navigation.

```json
{
    "attributes": {
        "text": "<SUBMIT_BUTTON_TEXT>",
        "width": "auto",
        "lightning:horizontalAlignment": "center",
        "lightning:click": {
            "actions": [
                {
                    "definition": "sfdc_cms/customEventAction",
                    "attributes": {
                        "type": "formsubmit",
                        "options": {
                            "bubbles": true
                        }
                    }
                }
            ]
        },
        "lightning:borderRadius": "{!$brand.buttonStyleGroup.primary.lightning:borderRadius}",
        "lightning:borderWidth": "{!$brand.buttonStyleGroup.primary.lightning:borderWidth}",
        "lightning:buttonColorGroup": "{!$brand.buttonStyleGroup.primary.lightning:buttonColorGroup}",
        "lightning:margin": "{!$brand.spacing.none}",
        "lightning:padding": "{!$brand.buttonStyleGroup.primary.lightning:padding}",
        "lightning:typography": "{!$brand.buttonStyleGroup.primary.lightning:typography}",
        "sfdc_cms:styleGroup": "{!$brand.buttonStyleGroup.primary}"
    },
    "definition": "lightning/actionButton",
    "id": "__UUID__",
    "type": "block"
}
```

### Form Text Input — `lightning/inputText`

Single-line text input field for forms.

```json
{
    "attributes": {
        "sfdc_cms:formInputLabelProperty": "<FIELD_LABEL>",
        "sfdc_cms:formInputNameProperty": "<FIELD_NAME>",
        "sfdc_cms:formInputRequiredProperty": false,
        "sfdc_cms:formInputHiddenProperty": false,
        "maxLength": 255.0,
        "width": "auto",
        "lightning:horizontalAlignment": "left",
        "lightning:borderRadius": "{!$brand.borderRadius.square}",
        "lightning:borderWidth": "{!$brand.borderWeight.none}",
        "lightning:formInputColorGroup": {
            "backgroundColor": "{!$brand.colorScheme.root}",
            "borderColor": "{!$brand.colorScheme.neutral}",
            "textColor": "{!$brand.colorScheme.contrast}"
        },
        "lightning:inputTypography": "{!$brand.typography.input.input1}",
        "lightning:labelTypography": "{!$brand.typography.label.label1}",
        "lightning:margin": "{!$brand.spacing.none}",
        "lightning:padding": "{!$brand.spacing.none}"
    },
    "definition": "lightning/inputText",
    "id": "__UUID__",
    "type": "block"
}
```

Form field attribute notes:
- `sfdc_cms:formInputLabelProperty` — the visible label shown above the field
- `sfdc_cms:formInputNameProperty` — the API name used when submitting data (e.g., `FirstName`, `LastName`, `Email`)
- `sfdc_cms:formInputRequiredProperty` — boolean, whether the field is required
- `sfdc_cms:formInputHiddenProperty` — boolean, whether the field is hidden from the user
- `maxLength` — maximum character count (255.0 for standard text, 131072.0 for textarea)
- Form fields use `lightning:formInputColorGroup` instead of `lightning:colorGroup`
- Form fields use `lightning:inputTypography` and `lightning:labelTypography` instead of `lightning:typography`

### Form Email Input — `lightning/inputEmail`

Email input field. Same attributes as `lightning/inputText` but validates email format.

```json
{
    "attributes": {
        "sfdc_cms:formInputLabelProperty": "Email",
        "sfdc_cms:formInputNameProperty": "Email",
        "sfdc_cms:formInputRequiredProperty": true,
        "maxLength": 255.0,
        "width": "auto",
        "lightning:horizontalAlignment": "left",
        "lightning:borderRadius": "{!$brand.borderRadius.square}",
        "lightning:borderWidth": "{!$brand.borderWeight.none}",
        "lightning:formInputColorGroup": {
            "backgroundColor": "{!$brand.colorScheme.root}",
            "borderColor": "{!$brand.colorScheme.neutral}",
            "textColor": "{!$brand.colorScheme.contrast}"
        },
        "lightning:inputTypography": "{!$brand.typography.input.input1}",
        "lightning:labelTypography": "{!$brand.typography.label.label1}",
        "lightning:margin": "{!$brand.spacing.none}",
        "lightning:padding": "{!$brand.spacing.none}"
    },
    "definition": "lightning/inputEmail",
    "id": "__UUID__",
    "type": "block"
}
```

### Form Phone Input — `lightning/inputTelephone`

Phone number input field with optional country code selector.

```json
{
    "attributes": {
        "sfdc_cms:formInputLabelProperty": "Phone Number",
        "sfdc_cms:formInputNameProperty": "PhoneNumber",
        "sfdc_cms:formInputRequiredProperty": false,
        "includeCountryCode": true,
        "maxLength": 255.0,
        "width": "auto",
        "lightning:horizontalAlignment": "left",
        "lightning:borderRadius": "{!$brand.borderRadius.square}",
        "lightning:borderWidth": "{!$brand.borderWeight.none}",
        "lightning:formInputColorGroup": {
            "backgroundColor": "{!$brand.colorScheme.root}",
            "borderColor": "{!$brand.colorScheme.neutral}",
            "textColor": "{!$brand.colorScheme.contrast}"
        },
        "lightning:inputTypography": "{!$brand.typography.input.input1}",
        "lightning:labelTypography": "{!$brand.typography.label.label1}",
        "lightning:margin": "{!$brand.spacing.none}",
        "lightning:padding": "{!$brand.spacing.none}"
    },
    "definition": "lightning/inputTelephone",
    "id": "__UUID__",
    "type": "block"
}
```

### Form Checkbox — `lightning/inputCheckbox`

Boolean checkbox field.

```json
{
    "attributes": {
        "sfdc_cms:formInputLabelProperty": "<CHECKBOX_LABEL>",
        "sfdc_cms:formInputNameProperty": "<FIELD_NAME>",
        "sfdc_cms:formInputRequiredProperty": false,
        "sfdc_cms:formInputHiddenProperty": false,
        "lightning:horizontalAlignment": "left",
        "lightning:borderRadius": "{!$brand.borderRadius.square}",
        "lightning:borderWidth": "{!$brand.borderWeight.none}",
        "lightning:formInputColorGroup": {
            "backgroundColor": "{!$brand.colorScheme.root}",
            "borderColor": "{!$brand.colorScheme.neutral}",
            "textColor": "{!$brand.colorScheme.contrast}"
        },
        "lightning:labelTypography": "{!$brand.typography.label.label1}",
        "lightning:margin": "{!$brand.spacing.none}",
        "lightning:padding": "{!$brand.spacing.none}"
    },
    "definition": "lightning/inputCheckbox",
    "id": "__UUID__",
    "type": "block"
}
```

Note: Checkbox does not have `lightning:inputTypography`, `maxLength`, or `width` attributes.

### Form Text Area — `lightning/inputTextArea`

Multi-line text input field.

```json
{
    "attributes": {
        "sfdc_cms:formInputLabelProperty": "<FIELD_LABEL>",
        "sfdc_cms:formInputNameProperty": "<FIELD_NAME>",
        "sfdc_cms:formInputRequiredProperty": false,
        "sfdc_cms:formInputHiddenProperty": false,
        "maxLength": 131072.0,
        "width": "auto",
        "lightning:horizontalAlignment": "left",
        "lightning:borderRadius": "{!$brand.borderRadius.square}",
        "lightning:borderWidth": "{!$brand.borderWeight.none}",
        "lightning:formInputColorGroup": {
            "backgroundColor": "{!$brand.colorScheme.root}",
            "borderColor": "{!$brand.colorScheme.neutral}",
            "textColor": "{!$brand.colorScheme.contrast}"
        },
        "lightning:inputTypography": "{!$brand.typography.input.input1}",
        "lightning:labelTypography": "{!$brand.typography.label.label1}",
        "lightning:margin": "{!$brand.spacing.none}",
        "lightning:padding": "{!$brand.spacing.none}"
    },
    "definition": "lightning/inputTextArea",
    "id": "__UUID__",
    "type": "block"
}
```

---

## Styling Reference

### Brand Variables

Use these variables to inherit the workspace's brand kit:

- **Font family:** `{!$brand.baseFontFamily}`
- **Font sizes:** `{!$brand.fontSize.xSmall}`, `.small`, `.medium`, `.large`, `.xLarge`
- **Font weights:** `{!$brand.fontWeight.normal}`, `.bold`
- **Colors:** `{!$brand.colorScheme.root}` (background), `{!$brand.colorScheme.contrast}` (text), `{!$brand.colorScheme.primaryAccent}` (links/buttons), `{!$brand.colorScheme.neutral}` (borders)
- **Spacing:** `{!$brand.spacing.none}`, `.xSmall`, `.small`, `.medium`, `.large`, `.xLarge`
- **Border radius:** `{!$brand.borderRadius.square}`, `.medium`, `.round`
- **Border weight:** `{!$brand.borderWeight.none}`, `.thin`, `.medium`

### Section Background Colors

Always use the dict form for section backgrounds. For a brand-colored (light) section:

```json
"lightning:colorScheme": {
    "root": "{!$brand.colorScheme.root}",
    "contrast": "{!$brand.colorScheme.contrast}",
    "primaryAccent": "{!$brand.colorScheme.primaryAccent}",
    "neutral": "{!$brand.colorScheme.neutral}"
}
```

For a dark/inverted section (header, footer):

```json
"lightning:colorScheme": {
    "root": "{!$brand.colorScheme.contrast}",
    "contrast": "{!$brand.colorScheme.root}",
    "primaryAccent": "{!$brand.colorScheme.primaryAccent}",
    "neutral": "{!$brand.colorScheme.neutral}"
}
```

**Never use the string form** `"{!$brand.colorScheme}"` — it does not render in previews.

---

## Brand Content Reference

When you fetch a brand via `--get <brandContentKey>`, the response `contentBody` contains the brand's full design system and voice guidelines. Here's how to use each section:

### Color Palette — `contentBody.colorScheme`

Contains hex color values. Map these to email block attributes:

| Brand Field | Hex Example | Use In Content |
|---|---|---|
| `root` | `#ffffff` | Section background color |
| `contrast` | `#13243F` | Text color (`lightning:colorGroup.textColor`) |
| `primaryAccent` | `#61DD8E` | Button backgrounds, link colors, CTAs |
| `primaryAccentContrast` | `#13243F` | Button text color |
| `neutral` | `#409F7E` | Borders, dividers, secondary accents |

Use the actual hex values from the brand directly in the content JSON rather than relying solely on `{!$brand.*}` variables. This ensures the content renders with the correct brand colors even outside the brand context.

### Typography — `contentBody.typography`

Contains pre-defined typography groups for headings, paragraphs, and buttons. Reference these in blocks:

- Headings: `{!$brand.typography.heading.heading1}` through `heading6`
- Paragraphs: `{!$brand.typography.paragraph.paragraph1}`, `paragraph2`
- Buttons: `{!$brand.typography.button.button1}`

### Button Styles — `contentBody.buttonStyleGroup`

Contains `primary`, `secondary`, and `tertiary` button presets with colors, border radius, and padding. Use the brand's button colors (from the hex values in the button style group) for CTA buttons.

### Brand Voice — `contentBody.sfdc_cms:einsteinBrandProperties`

This is critical for writing on-brand copy:

- **`identity`** — Describes who the company is, what they do, and their core values. Use this to inform messaging themes and value propositions.
- **`personality.defaultPersonality`** — The default writing tone (e.g., "professional"). Use this tone for all copy unless the user requests otherwise.
- **`personality.personalities`** — Available tone options with descriptions. If the user asks for a specific tone (e.g., "make it casual"), use the matching personality description to guide the copy style.

### Brand Description — `contentBody.sfdc_cms:description`

A brief company description. Reference this for accurate product/service positioning in the content copy.

### How to Apply the Brand

When building the content JSON payload:

1. **Styling:** Use the brand's hex colors for section `lightning:colorScheme`, heading/paragraph `lightning:colorGroup`, and button `lightning:buttonColorGroup`. Keep `{!$brand.*}` references for font sizes, spacing, and border radius (these resolve correctly at render time).
2. **Copy:** Write all headings, body copy, subject lines (email), and SEO descriptions (landing pages) in the brand's default personality tone. Incorporate the brand's identity themes and terminology. Reference the company/product correctly per the brand description.
3. **Buttons:** Match the brand's button style group for primary/secondary CTA colors.

---

## Email Design Guidelines

Follow these rules to produce professional, on-brand emails:

### Logo Placement
- **Dark header section:** Use the **white horizontal logo** (`MC4KIFCNGQLZFS7DBL2R7XEBXIJE` — Welo W Horizontal) on the dark (#13243F) background. Never place the color logo on a dark background — it creates an ugly framed appearance.
- **Light header section:** Use the **color horizontal logo** (`MCO2L72F5ZEBFVZHDMUB7VCST7Z4` — Welo Color Horizontal) on white backgrounds.
- Logo width should be 140–180px, centered.

### Button Styling
- Buttons must always have **bold font weight** (`{!$brand.fontWeight.bold}`) — never use normal weight for CTAs.
- Buttons must have **generous padding** — use the explicit padding dict with `0.5rem` top/bottom and `1.0rem` left/right. Never use `{!$brand.spacing.none}` or `{!$brand.spacing.xSmall}` for button padding.
- Use `{!$brand.borderRadius.round}` (0.25rem) for rounded button corners.
- Always use explicit dict values for `lightning:buttonColorGroup`, `lightning:typography`, and `lightning:padding` — never use string references like `"{!$brand.buttonStyleGroup.primary.lightning:buttonColorGroup}"`.

### Section Spacing
- **Content sections** (body text, headings): Use `{!$brand.spacing.medium}` or `{!$brand.spacing.large}` padding — never `xSmall` or `none`.
- **Header/footer sections**: Use `{!$brand.spacing.medium}` padding for comfortable breathing room around logos and footer text.
- **Button sections**: Use `{!$brand.spacing.small}` padding.

### Section Backgrounds
- Always use the **dict form** for `lightning:colorScheme` with explicit `root`, `contrast`, `primaryAccent`, and `neutral` keys.
- Never use the string form `"{!$brand.colorScheme}"` — it does not render in previews.
- For dark sections: swap `root` and `contrast` values to invert the color scheme.

### Visual Hierarchy
- Use a clear top-to-bottom flow: header (dark) → hero image (optional) → heading + body text (light) → CTA button → footer (dark).
- Separate sections with distinct background colors — avoid adjacent sections with the same background.
- Keep body text sections generous with padding for readability.

---

## Important Notes

- **`__UUID__` placeholders** are required for all block `id` fields. The script auto-generates real UUIDs. Never hardcode UUID values.
- **Column widths must sum to 12** within each section. Common splits: 12 (full), 8+4, 6+6, 4+4+4.
- **Block nesting order:** Root → Section → Column → Content blocks (heading, paragraph, image, button).
- **HTML in paragraph text** should be minimal and well-formed. Always wrap text in `<p>` tags.
- **Image references:** Use CMS content keys for brand images already uploaded. The image block uses `contentKey` in `imageInfo`.
- **Heading level must be an integer** (`1` through `6`), not a string. Use `"level": 1` not `"level": "h1"`.
- **The API creates drafts.** Content is always created as unpublished. The user must publish from the Salesforce CMS UI.
- **Editing creates new content.** Since the PATCH API is not available, edits produce a new content item. Note both the old and new content keys in the report.
- **Landing pages require SEO properties.** Always include `sfdc_cms:seoProperties` with `title` and `description` for landing page content.
- **Landing pages do not use email fields.** Do not include `subjectLine`, `preheader`, `messagePurpose`, or `backgroundColor` in landing page payloads.
- **Default workspace:** `Default_Content_Workspace_1` (id: `0ZuHx0000005i0QKAQ`) unless the user specifies otherwise.
- **Default channel for listing content:** `0apHx0000005N2PIAU` (Marketing Messages).
- **Always render a content preview** after creating content (Phase 3). This helps the user validate the layout before publishing.
- **Forms require at least one field and a submit button.** Do not create empty forms.
- **Form field types:** `lightning/inputText` (text), `lightning/inputEmail` (email), `lightning/inputTelephone` (phone), `lightning/inputCheckbox` (checkbox), `lightning/inputTextArea` (textarea). Use the appropriate type for each field.
- **Form fields use different attribute names** than visual blocks: `sfdc_cms:formInputLabelProperty` (label), `sfdc_cms:formInputNameProperty` (API name), `sfdc_cms:formInputRequiredProperty` (required), `sfdc_cms:formInputHiddenProperty` (hidden), `lightning:formInputColorGroup` (colors), `lightning:inputTypography` (input font), `lightning:labelTypography` (label font).
- **Form submit buttons** use `sfdc_cms/customEventAction` with `"type": "formsubmit"` — not `sfdc_cms__navigateToUrlAction`.
- **Forms require `lightning:brandSource`** with the brand's content key. This is different from emails and landing pages which use brand variables directly.
- **SMS has no visual blocks.** Do not include `sfdc_cms:block` in SMS payloads. SMS uses a flat structure with `messageContent` for the text body.
- **SMS character counting:** Standard SMS is 160 characters (GSM-7 encoding). If the message exceeds 160 characters, it becomes concatenated: each segment is 153 characters (7 characters reserved for headers). Maximum 6 segments = 918 characters. Always display the character count in the preview.
- **SMS merge fields** use an expression system: define a `lightning:dataProviders` entry with a data graph, then define `lightning:expressions` entries that reference fields from the data graph. In `messageContent`, use `{!$Expression.<KEY>}` syntax. Merge fields count toward the character limit at their placeholder length.
- **SMS messages do not include opt-out text** in the content payload. Compliance/opt-out handling is managed at the channel or send configuration level in Salesforce.
- If `$ARGUMENTS` is empty or too vague, ask the user to describe what content they want to create or edit.
- Today's date is 2026-04-14.

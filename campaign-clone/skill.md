---
name: campaign-clone
description: "Clone a successful Salesforce Campaign, Brief, and Journey flow to create a new iteration. Copies all fields, adjusts dates/name/status, and redeploys the flow structure. Argument: campaign name to clone, 'top performer', or omit to browse."
allowed-tools:
  - Bash
  - Read
  - Write
---

# Campaign Clone — Duplicate a Successful Campaign Setup

## User Request

$ARGUMENTS

## Instructions

You are helping a marketing team member clone an existing Salesforce Campaign (and optionally its linked Brief and Journey flow) to create a new iteration. Follow this multi-phase process exactly.

---

### Argument Handling

Inspect `$ARGUMENTS` to determine the source selection mode:

- **Campaign name** (e.g., "Widget Product Launch Webinar"): Find and clone that specific campaign.
- **"top performer"** or **"best [type]"** (e.g., "best email campaign", "top performer"): Auto-select the highest-performing campaign using response rate and ROI metrics. If a type is specified, filter to that type.
- **Empty or vague**: List available campaigns with performance stats and ask the user to choose one.

---

### Phase 1: Source Discovery

#### Step 1a — Find the Source Campaign

**If a campaign name was provided:**

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Type, Status, IsActive, StartDate, EndDate, NumberOfContacts, NumberOfLeads, NumberOfConvertedLeads, NumberOfResponses, NumberOfWonOpportunities, AmountWonOpportunities, AmountAllOpportunities, BudgetedCost, ActualCost, ExpectedRevenue, Description, BriefId FROM Campaign WHERE Name LIKE '%<search_term>%'" \
  --result-format json
```

If multiple campaigns match, present them and ask the user to pick one. If none match, suggest similar names or ask the user to try again.

**If "top performer" or "best [type]" was requested:**

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Type, Status, StartDate, EndDate, NumberOfContacts, NumberOfLeads, NumberOfConvertedLeads, NumberOfResponses, NumberOfWonOpportunities, AmountWonOpportunities, AmountAllOpportunities, BudgetedCost, ActualCost, ExpectedRevenue, Description, BriefId FROM Campaign WHERE NumberOfResponses > 0 ORDER BY NumberOfResponses DESC" \
  --result-format json
```

Rank campaigns by response rate (`NumberOfResponses / (NumberOfContacts + NumberOfLeads)`), then by ROI where cost data exists (`(AmountWonOpportunities - ActualCost) / ActualCost`). If a type filter was specified (e.g., "best email"), filter to `Type = '<type>'`. Select the top-ranked campaign.

**If `$ARGUMENTS` is empty:**

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Type, Status, StartDate, EndDate, NumberOfContacts, NumberOfLeads, NumberOfResponses, NumberOfWonOpportunities, AmountWonOpportunities, Description, BriefId FROM Campaign WHERE (NumberOfContacts > 0 OR NumberOfLeads > 0) ORDER BY StartDate DESC" \
  --result-format json
```

Present a numbered list of campaigns with key stats:

> **Available campaigns to clone:**
>
> | # | Campaign | Type | Members | Responses | Response Rate |
> |---|----------|------|---------|-----------|---------------|
> | 1 | Widget Product Launch Webinar | Seminar/Conf. | 80 | 0 | 0% |
> | 2 | Invitation to Annual Customer Conf. | Email | 179 | 165 | 92% |
> | ... | ... | ... | ... | ... | ... |
>
> **Which campaign would you like to clone?** Enter the number or name.

**STOP and wait for the user to choose before proceeding.**

---

#### Step 1b — Find the Linked Brief (if any)

If the source campaign has a non-null `BriefId`, query the Brief:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Description, PrimaryGoal, TargetAudience, KeyMessage, PrimaryKpi, PrimaryCtas, Priority, PlanName FROM Brief WHERE Id = '<brief_id>'" \
  --result-format json
```

If the campaign has no `BriefId`, note: "No linked Brief found — a new Brief will be generated from the campaign details."

---

#### Step 1c — Find an Associated Journey Flow (if any)

Search the local flow files for a journey flow that matches the source campaign. Use grep to find flows whose label or description references the campaign name:

```bash
grep -rl "<processType>Journey</processType>" /Users/epetersen/claudecodeprojects/april10project/sfdc-campaign-flows/force-app/main/default/flows/ | head -20
```

Then search those journey flow files for the campaign name (or close variants):

```bash
grep -l "<campaign_name_or_keywords>" <journey_flow_files>
```

If a match is found, read the flow XML to confirm it's related to the source campaign. Note the file path, flow label, description, and step count.

If no flow is found, note: "No associated Journey flow found — only the Campaign and Brief will be cloned. You can build a new flow later with `/campaign-flow`."

---

### Phase 2: Present Clone Proposal

Present the clone proposal with source performance context and the proposed new records. Calculate all dates relative to today (2026-04-14).

**Source Performance Context:**

> **Why clone this campaign?**
>
> | Metric | Value |
> |--------|-------|
> | Total Reach | _contacts + leads_ |
> | Response Rate | _responses / reach_ |
> | Lead Conversion Rate | _converted / leads_ |
> | Won Opportunities | _count_ |
> | Revenue Generated | _amount_ |
> | ROI | _(revenue - cost) / cost_ |

_(Show only metrics where data exists. If no performance data exists yet, note "Campaign has not yet completed — cloning the setup for a new iteration.")_

---

**Proposed Clone — Campaign:**

| Field | Source Value | Cloned Value |
|-------|-------------|--------------|
| Name | _source name_ | _source name + " v2"_ |
| Type | _source type_ | _same_ |
| Status | _source status_ | Planned |
| IsActive | _source_ | true |
| Description | _source description_ | _same (adjusted if needed)_ |
| StartDate | _source date_ | _1 week from today_ |
| EndDate | _source date_ | _start + same duration as source_ |
| BudgetedCost | _source_ | _same (if set)_ |
| ExpectedRevenue | _source_ | _same (if set)_ |

---

**Proposed Clone — Brief:**

If a source Brief exists, show:

| Field | Source Value | Cloned Value |
|-------|-------------|--------------|
| Name | _source brief name_ | _updated to match new campaign name_ |
| Description | _source_ | _same_ |
| PrimaryGoal | _source_ | _same_ |
| TargetAudience | _source_ | _same_ |
| KeyMessage | _source_ | _same_ |
| PrimaryKpi | _source_ | _same_ |
| PrimaryCtas | _source_ | _same_ |
| Priority | _source_ | _same_ |
| PlanName | _source_ | _updated to match new campaign name_ |

If no source Brief exists, generate Brief fields from the campaign details (same approach as `/campaign-create` — use the campaign's Type, Description, and context to craft PrimaryGoal, TargetAudience, KeyMessage, PrimaryKpi, PrimaryCtas, and Priority).

---

**Proposed Clone — Journey Flow:**

If a source flow was found, show:

| Field | Source Value | Cloned Value |
|-------|-------------|--------------|
| Flow Label | _source label_ | _updated to match new campaign_ |
| API Name | _source API name_ | _new API name_ |
| Description | _source description_ | _updated_ |
| Steps | _count and summary_ | _same structure_ |
| Email Content | _content keys (if configured)_ | _kept (reuse same emails)_ |
| Schedule | _source schedule_ | _cleared — configure in Flow Builder_ |
| Segment | _source segment_ | _cleared — configure in Flow Builder_ |

> **Note:** The cloned flow reuses the same email content as the source. If you want new email content, you can update it after cloning via `/cms-content` or in Flow Builder.

---

After presenting all tables, ask:

> **Does this look good? You can:**
> - **Rename** the campaign (e.g., "call it Spring Widget Webinar instead")
> - **Adjust dates** (e.g., "start in June instead")
> - **Skip the flow** (clone only Campaign + Brief)
> - **Confirm** and I'll create everything in Salesforce.

**STOP HERE.** Do not create any records until the user confirms.

---

### Phase 3: Execute Clone (after user confirms)

Once the user approves (or after incorporating changes), execute in this order:

#### Step 1 — Create the Brief

```bash
sf data create record \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --sobject Brief \
  --values "Name='<brief name>' Description='<description>' PrimaryGoal='<goal>' TargetAudience='<audience>' KeyMessage='<message>' PrimaryKpi='<kpi>' PrimaryCtas='<ctas>' Priority='<priority>' PlanName='<campaign name>'" \
  --json
```

Extract the `id` from the JSON response — this is the new Brief ID.

#### Step 2 — Create the Campaign

```bash
sf data create record \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --sobject Campaign \
  --values "Name='<campaign name>' Type='<type>' Status='Planned' IsActive=true Description='<description>' StartDate=<YYYY-MM-DD> EndDate=<YYYY-MM-DD> BriefId='<new_brief_id>'" \
  --json
```

Include `BudgetedCost` and `ExpectedRevenue` only if the source had values.

#### Step 3 — Clone & Deploy the Journey Flow (if applicable)

**3a. Read the source flow XML:**

Use the Read tool to read the source flow file from `sfdc-campaign-flows/force-app/main/default/flows/<source_file>.flow-meta.xml`.

**3b. Transform the XML:**

Make these replacements in the source XML:
- `<label>` → new flow label (matching the new campaign name)
- `<interviewLabel>` → new label + ` {!$Flow.CurrentDateTime}`
- `<description>` → updated description referencing the new campaign
- `<status>` → `Draft`
- Remove or clear the `<schedule>` element (user will configure in Flow Builder)
- Remove or clear the `<segment>` element (user will configure in Flow Builder)
- The `<start>` element's `<connector>` and all flow step wiring (`actionCalls`, `waits`, `decisions`, `experiments`, `recordUpdates`, `exitRules`) remain unchanged — this preserves the journey structure.
- All email `contentId` references remain unchanged — the clone reuses the same email content.
- All `<name>` elements within flow steps remain unchanged — these are internal API names and don't need to match the campaign name.

**3c. Determine the new file name:**

Convert the new flow label to a valid Salesforce API name: replace spaces with underscores, remove non-alphanumeric characters (except underscores), ensure it doesn't start with a number.

**3d. Write the new flow XML:**

```
sfdc-campaign-flows/force-app/main/default/flows/<New_Flow_API_Name>.flow-meta.xml
```

**3e. Deploy:**

```bash
cd /Users/epetersen/claudecodeprojects/april10project/sfdc-campaign-flows && sf project deploy start \
  --source-dir force-app/main/default/flows/<New_Flow_API_Name>.flow-meta.xml \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com"
```

#### Step 4 — Verify

Query back the new Campaign to confirm linkage:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Type, Status, StartDate, EndDate, BriefId, Brief.Name FROM Campaign WHERE Id='<new_campaign_id>'" \
  --result-format json
```

#### Step 5 — Report

Present a success summary:

> **Campaign cloned successfully!**
>
> **Source:** `<Source Campaign Name>`
> _(Response Rate: X% | ROI: X% | Revenue: $X)_
>
> **New Records:**
> - **Campaign:** `<New Name>` (Id: `<id>`)
>   - Status: Planned
>   - Dates: _start_ to _end_ (_N_ days)
> - **Brief:** `<New Brief Name>` (Id: `<brief_id>`)
>   - Linked to Campaign confirmed
> - **Journey Flow:** `<New Flow Label>` (API Name: `<api_name>`)
>   - Status: Draft
>   - Steps: _count and types summary_
>   - Email content: Reused from source
>
> **Next steps in Flow Builder:**
> - Select the entry segment for the new journey
> - Configure the schedule (when to start)
> - Review email content — update via `/cms-content` if you want fresh messaging
> - Activate when ready

If no flow was cloned:

> **Next steps:**
> - Build a journey flow for this campaign with `/campaign-flow`
> - Or configure the campaign directly in Salesforce

---

### Important Notes

- **Escape single quotes** in field values by doubling them (e.g., `it''s`).
- If a `sf data create record` command fails, report the error clearly and suggest fixes.
- **Do not clone Campaign Member data.** The new campaign starts with zero members. Mention this in the report: "Members are not cloned — use `/campaign-members` to add audience to the new campaign."
- **Flow step names are preserved.** Internal step API names (e.g., `Send_Initial_Email`, `Wait_2_Days`) don't need to change — they're internal identifiers, not user-facing labels.
- **Email content reuse.** The cloned flow points to the same CMS email content as the source. This is intentional — it's a template clone. The user can update content later.
- **Today's date is 2026-04-14** — use this for date calculations (default StartDate = 1 week from today).
- **Target org:** Always use `next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com`.

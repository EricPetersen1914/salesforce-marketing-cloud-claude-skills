---
name: campaign-create
description: "Create a Salesforce Campaign and linked Campaign Brief from a campaign idea. Generates name, description, goals, audience, messaging, and KPIs. Argument: describe your campaign idea."
allowed-tools:
  - Bash
  - Read
---

# Campaign Create — Build a Campaign + Brief from an Idea

## User's Campaign Idea

$ARGUMENTS

## Instructions

You are helping a marketing team member create a new Salesforce Campaign and a linked Campaign Brief. Follow this two-phase process exactly.

---

### Phase 1: Generate & Present for Review

Using the campaign idea in `$ARGUMENTS`, generate all of the fields below. Use your marketing expertise to craft professional, compelling content. Infer as much as possible from the idea — campaign type, audience, timing, messaging.

Present the proposal in two tables:

**Proposed Campaign:**

| Field | Value |
|-------|-------|
| Name | _Concise, professional campaign name_ |
| Type | _One of: Email, Event, Advertisement, Web Marketing, Social Media, Direct Marketing, Product Launch, Telemarketing, Banner Ads, Seminar / Conference, Public Relations, Partners, Referral Program, Multi-Channel, Other_ |
| Status | Planned |
| Stage | In Planning |
| IsActive | true |
| Description | _1-2 sentence description of the campaign_ |
| StartDate | _Suggested start date (YYYY-MM-DD), at least 1 week from today_ |
| EndDate | _Suggested end date based on campaign type (typically 4-8 weeks after start)_ |
| BudgetedCost | _Include if the user mentioned budget, otherwise mark as "Not specified"_ |
| ExpectedRevenue | _Include if the user mentioned revenue targets, otherwise mark as "Not specified"_ |

**Proposed Campaign Brief:**

| Field | Value |
|-------|-------|
| Name | _Marketing-oriented brief title (can differ from Campaign Name)_ |
| Description | _What this brief covers — the scope and intent_ |
| PrimaryGoal | _The main objective of the campaign (e.g., "Generate 200 qualified leads from enterprise healthcare accounts")_ |
| TargetAudience | _2-3 sentences describing who this campaign targets, their role, pain points, and why they'd engage_ |
| KeyMessage | _The central value proposition or message the audience should take away_ |
| PrimaryKpi | _How success will be measured (e.g., "Open rate > 25%, 50+ demo requests")_ |
| PrimaryCtas | _The specific actions you want the audience to take (e.g., "Register for webinar, Download whitepaper")_ |
| Priority | _High, Medium, or Low — inferred from urgency/scope_ |

After presenting both tables, ask the user:

> **Does this look good? Let me know if you'd like to adjust any fields, or confirm and I'll create both records in Salesforce.**

**STOP HERE.** Do not create any records until the user confirms.

---

### Phase 2: Create Records in Salesforce (after user confirms)

Once the user approves (or after incorporating their requested changes), create the records in this exact order:

**Step 1 — Create the Brief:**

Run `sf data create record` to create the Brief. Use the target org `next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com`. Pass field values via `--values`, wrapping text values in single quotes. Use `--json` to capture the response.

```
sf data create record \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --sobject Brief \
  --values "Name='<brief name>' Description='<description>' PrimaryGoal='<goal>' TargetAudience='<audience>' KeyMessage='<message>' PrimaryKpi='<kpi>' PrimaryCtas='<ctas>' Priority='<priority>' PlanName='<campaign name>'" \
  --json
```

Extract the `id` from the JSON response — this is the Brief ID.

**Step 2 — Create the Campaign:**

Run `sf data create record` to create the Campaign, setting `BriefId` to the Brief ID from Step 1.

```
sf data create record \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --sobject Campaign \
  --values "Name='<campaign name>' Type='<type>' Status='Planned' IsActive=true Description='<description>' StartDate=<YYYY-MM-DD> EndDate=<YYYY-MM-DD> BriefId='<brief_id>'" \
  --json
```

Include `BudgetedCost` and `ExpectedRevenue` only if the user provided values.

**Step 3 — Verify:**

Query back both records to confirm linkage:

```
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Type, Status, Stage, StartDate, EndDate, BriefId, Brief.Name FROM Campaign WHERE Id='<campaign_id>'" \
  --result-format json
```

**Step 4 — Report:**

Present a success summary:

> **Campaign created successfully!**
>
> - **Campaign:** `<Name>` (Id: `<id>`)
> - **Brief:** `<Brief Name>` (Id: `<brief_id>`)
> - **Status:** Planned / In Planning
> - **Linked:** Campaign.BriefId → Brief confirmed

---

### Important Notes

- Escape single quotes in field values by doubling them (e.g., `it''s`)
- If a `sf data create record` command fails, report the error clearly and suggest fixes
- If `$ARGUMENTS` is empty or too vague to generate meaningful content, ask the user to describe their campaign idea in more detail before generating fields
- Today's date is 2026-04-10 — use this for date calculations

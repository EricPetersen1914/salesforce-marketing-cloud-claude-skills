---
name: campaign-calendar
description: "Visualize your Salesforce campaign calendar as a Gantt chart. Flags scheduling conflicts, audience overlap with saturation analysis, and gaps in marketing coverage. Optional argument: date range or campaign name to focus on."
allowed-tools:
  - Bash
  - Write
  - Read
---

# Campaign Calendar — Scheduling & Overlap Intelligence

## Live Data

All campaigns with date ranges and metrics:
!`sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT Id, Name, Type, Status, IsActive, StartDate, EndDate, NumberOfContacts, NumberOfLeads, NumberOfResponses, Description FROM Campaign WHERE StartDate != null ORDER BY StartDate ASC" --result-format json`

Campaign member counts by campaign (active campaigns only):
!`sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT CampaignId, Campaign.Name, COUNT(Id) member_count FROM CampaignMember WHERE Campaign.IsActive = true GROUP BY CampaignId, Campaign.Name ORDER BY COUNT(Id) DESC" --result-format json`

## User Request

$ARGUMENTS

## Instructions

Analyze the live Salesforce campaign data above and produce a complete campaign calendar analysis. Follow all steps in order. Today's date is 2026-04-14.

---

### Argument Handling

Inspect `$ARGUMENTS` to determine the scope:

- **Empty or general request:** Full analysis of all campaigns — run all steps below.
- **Date range** (e.g., "Q2 2026", "April to June", "next 3 months"): Focus the analysis and chart on that period, but include adjacent campaigns that partially overlap the range for context.
- **Campaign name** (e.g., "Widget Product Launch Webinar"): Highlight that campaign in the Gantt chart and focus the overlap/saturation analysis on only the clusters that include it. Still show the full timeline for context.

If the argument is ambiguous, ask the user to clarify.

---

### Step 1 — Campaign Timeline Table

Parse the campaign data and present a table sorted by start date:

> **Campaign Timeline:**
>
> | # | Campaign | Type | Status | Start | End | Duration | Members | Active Now? |
> |---|----------|------|--------|-------|-----|----------|---------|-------------|
> | 1 | Executive Lunch Event | Event | Completed | Dec 21 | Jan 20 | 30 days | 32 | |
> | 2 | Best Practices Webinar | Web Marketing | Completed | Jan 10 | Feb 09 | 30 days | 50 | |
> | ... | ... | ... | ... | ... | ... | ... | ... | ... |

Rules:
- **Duration** = EndDate minus StartDate in days.
- **Members** = NumberOfContacts + NumberOfLeads.
- **Active Now?** = mark with "Yes" if today (2026-04-14) falls between StartDate and EndDate (inclusive) AND the campaign is not marked as Completed.
- Exclude parent/umbrella campaigns that have 0 members and whose Description starts with "Parent Campaign" (e.g., "All Event Marketing", "All Email Marketing", "All Social Media Marketing", "All Web Marketing", "Annual Marketing Plan"). These are organizational groupings, not real campaigns.

---

### Step 2 — Generate Gantt Chart Visualization

Generate a Python matplotlib script and run it to create a Gantt-style timeline chart.

**Chart requirements:**
- **Layout:** Horizontal bars (`plt.barh()`) — one bar per campaign, Y-axis has campaign names (short labels), X-axis has dates.
- **Color by status:**
  - In Progress: `#2E86AB`
  - Planned: `#57A773`
  - Completed: `#CCCCCC`
- **Today marker:** Red vertical dashed line at today's date (2026-04-14) with a "Today" label.
- **Overlap shading:** For any date range where 3 or more campaigns are running simultaneously, draw a semi-transparent red vertical span (`axvspan` with `#F6511D`, alpha 0.08) behind the bars.
- **Bar labels:** Show the campaign Type as small text on each bar (if the bar is wide enough).
- **Legend:** Color legend for the three status categories.
- **Date formatting:** Use `matplotlib.dates.DateFormatter('%b %d')` and `AutoDateLocator` for the X-axis.
- **Sizing:** `figsize=(18, max(10, len(campaigns) * 0.5))` to scale with the number of campaigns.
- **Title:** "Campaign Calendar & Scheduling Overview"
- **Exclude** the same parent/umbrella campaigns excluded from the table.

Save to `/Users/epetersen/claudecodeprojects/april10project/campaign_calendar_chart.png` at 150 DPI. Print "Chart saved." when complete.

If `$ARGUMENTS` names a specific campaign, add a distinct border (e.g., thick `#F6511D` edge) to that campaign's bar to highlight it.

---

### Step 3 — Detect Scheduling Overlaps

Identify all sets of campaigns with overlapping date ranges. Two campaigns overlap if Campaign A's StartDate is before Campaign B's EndDate AND Campaign B's StartDate is before Campaign A's EndDate.

**Clustering:** Group overlapping campaigns into clusters. A cluster is a set of campaigns where each campaign overlaps with at least one other campaign in the set. Merge clusters that share a campaign.

For each cluster, calculate:
- **Overlap window:** The date range where all campaigns in the cluster are simultaneously active (intersection of all date ranges).
- **Peak density:** The maximum number of campaigns running on any single day within the cluster's span.
- **Peak density window:** The date range where the peak density holds.

Present:

> **Scheduling Overlap Analysis:**
>
> **Cluster 1** (Feb 9 – Apr 25) — Peak: 8 simultaneous campaigns
> | Campaign | Type | Date Range | Days in Cluster |
> |----------|------|------------|-----------------|
> | Referral Program Launch | Email | Mar 18 – Apr 17 | 30 |
> | Industry Tradeshow | Event | Mar 21 – Apr 20 | 30 |
> | Google Adwords | Web Marketing | Mar 26 – Apr 25 | 30 |
> | ... | ... | ... | ... |
>
> **Cluster 2** (Jun 9 – Jul 29)  — Peak: 2 simultaneous campaigns
> | Campaign | Type | Date Range | Days in Cluster |
> |----------|------|------------|-----------------|
> | Nurture Marketing Campaign | Email | Jun 9 – Jul 9 | 30 |
> | Regional Field Marketing | Event | Jun 29 – Jul 29 | 30 |

If `$ARGUMENTS` names a specific campaign, only show clusters that include that campaign.

---

### Step 4 — Audience Overlap & Saturation Analysis

For each overlap cluster from Step 3 that has a peak density of 2 or more AND contains campaigns with members, run audience overlap queries to find people who are in multiple campaigns within the same cluster.

**Query shared Contacts:**

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT ContactId, Contact.Name, COUNT(CampaignId) campaign_count FROM CampaignMember WHERE CampaignId IN ('<cluster_campaign_id_1>','<cluster_campaign_id_2>','<cluster_campaign_id_3>') AND ContactId != null GROUP BY ContactId, Contact.Name HAVING COUNT(CampaignId) > 1 ORDER BY COUNT(CampaignId) DESC" \
  --result-format json
```

**Query shared Leads:**

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT LeadId, Lead.Name, COUNT(CampaignId) campaign_count FROM CampaignMember WHERE CampaignId IN ('<cluster_campaign_id_1>','<cluster_campaign_id_2>','<cluster_campaign_id_3>') AND LeadId != null GROUP BY LeadId, Lead.Name HAVING COUNT(CampaignId) > 1 ORDER BY COUNT(CampaignId) DESC" \
  --result-format json
```

**Batching:** If a cluster has more than 20 campaign IDs (unlikely but possible), batch the `IN` clause.

**Saturation thresholds** (consistent with `/campaign-members` skill):

| Overlap Level | Within-Cluster Campaigns | Risk |
|---------------|-------------------------|------|
| Moderate | In 2 campaigns | Moderate |
| High | In 3 campaigns | High |
| Critical | In 4+ campaigns | Critical |

Present the results for each cluster:

> **Audience Overlap — Cluster 1:**
>
> | Overlap Level | Contacts | Leads | Total | Risk |
> |---------------|----------|-------|-------|------|
> | In 2 of 8 campaigns | 12 | 18 | 30 | Moderate |
> | In 3 of 8 campaigns | 5 | 10 | 15 | High |
> | In 4+ of 8 campaigns | 2 | 6 | 8 | Critical |
>
> **Most oversaturated people in this cluster:**
>
> | Name | Type | Campaigns in Cluster |
> |------|------|---------------------|
> | Jane Smith | Contact | 5 |
> | Bob Jones | Lead | 4 |
> | ... | ... | ... |
>
> _(showing top 10 most overlapping)_

If no shared members are found for a cluster, report it as clean:

> **Audience Overlap — Cluster 2:** No shared members across these campaigns. No saturation risk.

---

### Step 5 — Calendar Gap Analysis

Analyze the full date range (from the earliest campaign StartDate to 60 days beyond the latest campaign EndDate) to find coverage gaps.

Walk through the timeline day by day (or use date range logic) and categorize periods:

| Coverage Level | Definition | Flag |
|----------------|-----------|------|
| **Full gap** | 0 campaigns running | Red — no marketing coverage |
| **Thin coverage** | 1 campaign running | Yellow — limited reach |
| **Normal** | 2-3 campaigns running | Green — healthy |
| **Heavy** | 4-5 campaigns running | Orange — watch for fatigue |
| **Oversaturated** | 6+ campaigns running | Red — likely audience fatigue |

Present the findings:

> **Calendar Coverage Analysis:**
>
> | Period | Duration | Campaigns Running | Coverage Level |
> |--------|----------|-------------------|----------------|
> | Dec 21 – Jan 9 | 19 days | 1 | Thin coverage |
> | Jan 10 – Feb 8 | 29 days | 2 | Normal |
> | May 11 – Jun 8 | 28 days | 0 | Full gap |
> | ... | ... | ... | ... |
>
> **Summary:**
> - Full gaps: 1 period (28 days total)
> - Thin coverage: 2 periods (47 days total)
> - Heavy/oversaturated: 1 period (14 days, peak 7 campaigns)

---

### Step 6 — Recommendations

Based on the overlap, saturation, and gap analysis, provide 3-5 actionable recommendations. Tailor them to the specific findings. Use these recommendation types as appropriate:

**For overlap conflicts:**
> "**Stagger Campaign X and Campaign Y** — They share [N] audience members and run simultaneously for [N] days. Moving Campaign Y's start date [N] days later would reduce overlap by [X]%."

**For saturation risks:**
> "**Review [N] oversaturated [contacts/leads]** — These people are in [N] concurrent campaigns within Cluster [N]. Consider excluding them from the lowest-priority campaign to reduce audience fatigue. Use `/campaign-members` to manage exclusions."

**For calendar gaps:**
> "**Fill the gap between [Date] and [Date]** — No campaigns are scheduled during this [N]-day period. Consider adding a nurture email or social media campaign to maintain audience engagement."

**For heavy periods:**
> "**Reduce density between [Date] and [Date]** — [N] campaigns are running simultaneously. Consider pausing or rescheduling [lowest-performing campaign] to spread marketing efforts more evenly."

**For general balance:**
> "**Rebalance the calendar** — [N]% of all campaigns are concentrated in [Month]. Consider distributing upcoming campaigns more evenly across the quarter."

---

### Important Notes

- **Exclude parent/umbrella campaigns** from all analysis. These are organizational groupings with 0 members and descriptions like "Parent Campaign for...". Common ones: "All Event Marketing", "All Email Marketing", "All Social Media Marketing", "All Web Marketing", "Annual Marketing Plan".
- **Campaigns without an EndDate:** If a campaign has a StartDate but no EndDate, assume a 30-day duration for timeline and overlap calculations. Note this assumption in the output.
- **Saturation analysis query batching:** If a cluster has campaigns with many members, the `HAVING COUNT > 1` clause ensures only shared members are returned, keeping result sets manageable.
- **Chart file:** Always save to `/Users/epetersen/claudecodeprojects/april10project/campaign_calendar_chart.png`. Overwrite any existing file.
- **Color palette consistency:** Use the same colors across chart and text output: `#2E86AB` (active/in-progress), `#57A773` (planned/future), `#CCCCCC` (completed/past), `#F6511D` (warning/overlap).
- **Target org:** Always use `next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com`.
- If `$ARGUMENTS` is too vague to determine scope, default to a full analysis of all campaigns.

---
name: campaign-attribution
description: "Multi-touch campaign attribution analysis using CampaignInfluence data. Shows which campaigns drive pipeline across 6 attribution models with visual comparison charts. Argument: campaign name for deep-dive, opportunity/deal name for reverse attribution, or omit for a cross-campaign leaderboard."
allowed-tools:
  - Bash
  - Write
  - Read
---

# Campaign Attribution — Multi-Touch Influence Analysis

## User Request

$ARGUMENTS

## Instructions

You are helping a marketing team member understand which campaigns are truly driving pipeline and revenue using multi-touch attribution analysis. This skill queries Salesforce's CampaignInfluence data and calculates 6 attribution models to show how credit shifts depending on the model used. Follow this multi-phase process exactly.

---

### Mode Detection

Inspect `$ARGUMENTS` to determine the mode:

- **Mode 1 — Leaderboard (empty / no argument):** Cross-campaign attribution leaderboard showing all campaigns ranked by attributed revenue under each model.
- **Mode 2 — Campaign Deep-Dive (campaign name):** Focus on one campaign's influence on pipeline — which deals it touched, its role in buyer journeys, and how its attributed revenue changes across models.
- **Mode 3 — Deal Reverse Attribution (opportunity/deal name):** Reverse analysis of a single deal — which campaigns influenced it, the buyer journey timeline, and how credit distributes across models.

**If `$ARGUMENTS` is not empty and the mode is ambiguous**, run two queries in parallel to determine whether the argument matches a Campaign or Opportunity:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Type, Status FROM Campaign WHERE Name LIKE '%<argument>%'" \
  --result-format json
```

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Amount, StageName, CloseDate, IsWon FROM Opportunity WHERE Name LIKE '%<argument>%'" \
  --result-format json
```

- Matches only Campaign(s) → Mode 2. If multiple campaigns match, present them and ask the user to pick.
- Matches only Opportunity/Opportunities → Mode 3. If multiple match, present them and ask.
- Matches both → Present both lists: "I found matches in both Campaigns and Opportunities. Which did you mean?"
- Matches neither → Report no matches, suggest alternate terms.

---

### Mode 1: Attribution Leaderboard

#### Phase 1: Data Collection

##### Step 1 — Query CampaignInfluence Records

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, CampaignId, Campaign.Name, Campaign.Type, OpportunityId, Opportunity.Name, Opportunity.Amount, Opportunity.IsWon, Opportunity.StageName, Opportunity.CloseDate, Opportunity.CreatedDate, ContactId, Influence FROM CampaignInfluence ORDER BY OpportunityId, CampaignId" \
  --result-format json
```

If the result contains exactly 2,000 records, the SOQL limit may have truncated results. Re-run with a time filter:

```sql
WHERE Opportunity.CreatedDate >= LAST_N_MONTHS:12
```

Warn the user: "Results may be limited to the last 12 months due to data volume."

If zero records are returned, report:

> "No CampaignInfluence records found. This may mean influence tracking is not configured or no influence records have been created yet. Falling back to Campaign rollup fields for basic attribution."

Then fall back to querying `Campaign` with `AmountWonOpportunities` and `NumberOfWonOpportunities` for a simplified leaderboard, and skip the multi-model analysis.

##### Step 2 — Query CampaignMember Touchpoint Timeline

Collect all unique `ContactId` values from Step 1. Query their campaign membership history:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, CampaignId, Campaign.Name, ContactId, CreatedDate, FirstRespondedDate, HasResponded FROM CampaignMember WHERE ContactId IN ('<id1>','<id2>','<id3>') ORDER BY ContactId, CreatedDate ASC" \
  --result-format json
```

**Batching:** If more than 200 contact IDs, split into multiple queries of 200 IDs each and combine results.

##### Step 3 — Query OpportunityContactRole

Collect all unique `OpportunityId` values from Step 1:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, ContactId, OpportunityId, Role FROM OpportunityContactRole WHERE OpportunityId IN ('<opp_id1>','<opp_id2>') " \
  --result-format json
```

If this returns no records, note: "No OpportunityContactRole records found — using CampaignInfluence.ContactId for contact-opportunity linkage."

---

#### Phase 2: Attribution Model Calculations

**Build the Touchpoint Timeline:**

For each Opportunity in the CampaignInfluence data:

1. Find all Contacts linked to this Opportunity (from OpportunityContactRole, or from CampaignInfluence.ContactId if OCR is empty).
2. For each Contact, find their CampaignMember records from Step 2 and sort by `CreatedDate` ASC.
3. Merge all contacts' touchpoints into a single timeline per Opportunity, sorted by `CreatedDate`.
4. De-duplicate: if the same Campaign appears multiple times (via different contacts), keep the earliest touch.
5. Filter to pre-opportunity touches only: `CampaignMember.CreatedDate <= Opportunity.CreatedDate`. If no pre-opp touches exist, use all touches.

**Calculate all 6 models:**

**Model 1 — Salesforce Native:**
```
For each CampaignInfluence record:
  attributed_amount = Opportunity.Amount * (Influence / 100)
Aggregate by Campaign: sum(attributed_amount)
```

**Model 2 — First Touch:**
```
For each Opportunity:
  first_campaign = touchpoint with earliest CreatedDate
  Allocate 100% of Opportunity.Amount to first_campaign
Aggregate by Campaign: sum(attributed_amount)
```

**Model 3 — Last Touch:**
```
For each Opportunity:
  last_campaign = touchpoint with latest CreatedDate (pre-opp only)
  Allocate 100% of Opportunity.Amount to last_campaign
Aggregate by Campaign: sum(attributed_amount)
```

**Model 4 — Linear:**
```
For each Opportunity:
  n = number of unique campaign touches
  Each campaign gets Opportunity.Amount / n
Aggregate by Campaign: sum(attributed_amount)
```

**Model 5 — Time Decay (7-day half-life):**
```
For each Opportunity:
  For each touchpoint:
    days_before_opp = (Opportunity.CreatedDate - touchpoint.CreatedDate) in days
    weight = 2 ^ (-days_before_opp / 7)
  Normalize weights to sum to 1.0
  Each campaign gets Opportunity.Amount * normalized_weight
Aggregate by Campaign: sum(attributed_amount)
```

**Model 6 — U-Shaped (Position-Based):**
```
For each Opportunity:
  n = number of unique campaign touches
  If n == 1: that campaign gets 100%
  If n == 2: first gets 50%, last gets 50%
  If n >= 3: first gets 40%, last gets 40%, middle campaigns split 20% equally
  Each campaign gets Opportunity.Amount * position_weight
Aggregate by Campaign: sum(attributed_amount)
```

**Important rules:**
- Skip Opportunities with `Amount = 0` or `Amount = null` from revenue attribution (include in deal count metrics only).
- If an Opportunity has only one campaign touch, all models agree at 100%.

---

#### Phase 3: Visualization

Generate a Python matplotlib script and run it to create a **grouped horizontal bar chart** comparing the top 10 campaigns by attributed revenue across all 6 models.

**Chart specification:**
- Y-axis: Campaign names (top 10 by Salesforce Native attributed revenue). Wrap long names to ~20 characters per line.
- X-axis: Attributed Revenue ($). Format as `$XXK` or `$X.XM`.
- 6 bars per campaign group (one per model), using these colors:
  - Salesforce Native: `#2E86AB`
  - First Touch: `#F6511D`
  - Last Touch: `#A23B72`
  - Linear: `#57A773`
  - Time Decay: `#CCCCCC`
  - U-Shaped: `#E8A838`
- Bar height: ~0.12 per bar, with ~0.08 gap between groups.
- Horizontal legend at the top of the chart, single row, showing all 6 model names with their colors.
- Title: `"Campaign Attribution Leaderboard — Multi-Model Comparison"` (fontsize 16, fontweight bold).
- Axis label fontsize 11. Tick label fontsize 9.
- Value labels on the Salesforce Native bar only (to avoid clutter), formatted as `$XXK`.
- `plt.tight_layout()` before save.
- figsize: `(16, max(10, num_campaigns * 1.2))`

Save to `/Users/epetersen/claudecodeprojects/april10project/campaign_attribution_chart.png` at 150 DPI. Print "Chart saved." when complete.

---

#### Phase 4: Report

##### Table 1 — Attribution Leaderboard

| Rank | Campaign | Type | SF Native | First Touch | Last Touch | Linear | Time Decay | U-Shaped |
|------|----------|------|-----------|-------------|------------|--------|------------|----------|
| 1 | _name_ | _type_ | $XXK | $XXK | $XXK | $XXK | $XXK | $XXK |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

Rank by Salesforce Native attributed revenue. Format values as `$XXK` or `$X.XM`.

##### Table 2 — Model Agreement Analysis

| Campaign | Rank Range | Models in Top 5 | Highest Model | Lowest Model | Variance |
|----------|-----------|-----------------|---------------|--------------|----------|
| _name_ | #1–#3 | 5/6 | First Touch ($XXK) | Last Touch ($XXK) | _high/low_ |

For each campaign, show:
- **Rank Range:** The range of ranks across all 6 models (e.g., #1–#3 means it ranked between 1st and 3rd depending on the model).
- **Models in Top 5:** How many of the 6 models rank this campaign in the top 5.
- **Highest/Lowest Model:** Which model gives it the most/least credit.
- **Variance:** "High" if the rank range spans 5+ positions, "Low" if 2 or fewer.

##### Insights

Provide 4–6 bullet points covering:
- Which campaigns rank consistently high across all models (true top performers — low variance, high rank).
- Which campaigns show the biggest variance (model-dependent — their perceived value depends heavily on which attribution model you use).
- Which campaign types (Email, Event, Web Marketing, etc.) tend to perform best under which models (e.g., Events often score well on First Touch; Emails often score well on Time Decay).
- Total attributed pipeline and revenue across all campaigns.
- Any campaigns that rank highly on one model but poorly on others — explain what that reveals about their role in the buyer journey (e.g., high First Touch but low Last Touch = good awareness driver but doesn't close deals).

---

### Mode 2: Campaign Deep-Dive

#### Phase 1: Data Collection

##### Step 1 — Query CampaignInfluence for This Campaign

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, CampaignId, Campaign.Name, Campaign.Type, OpportunityId, Opportunity.Name, Opportunity.Amount, Opportunity.IsWon, Opportunity.StageName, Opportunity.CloseDate, Opportunity.CreatedDate, ContactId, Influence FROM CampaignInfluence WHERE CampaignId = '<campaign_id>' ORDER BY Opportunity.Amount DESC NULLS LAST" \
  --result-format json
```

If zero records, report: "This campaign has no CampaignInfluence records — it has not been linked to any opportunities through influence tracking." Stop here.

##### Step 2 — Query All CampaignInfluence for the Same Opportunities

Collect the Opportunity IDs from Step 1 and query all influence records for those deals (to see competing campaigns):

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, CampaignId, Campaign.Name, Campaign.Type, OpportunityId, Opportunity.Name, Opportunity.Amount, Opportunity.IsWon, Opportunity.CloseDate, Opportunity.CreatedDate, ContactId, Influence FROM CampaignInfluence WHERE OpportunityId IN ('<opp_id1>','<opp_id2>') ORDER BY OpportunityId, CampaignId" \
  --result-format json
```

##### Step 3 — Query CampaignMember Touchpoint Timeline

Collect all unique ContactId values from Steps 1 and 2:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, CampaignId, Campaign.Name, ContactId, CreatedDate, FirstRespondedDate, HasResponded FROM CampaignMember WHERE ContactId IN ('<id1>','<id2>') ORDER BY ContactId, CreatedDate ASC" \
  --result-format json
```

**Batching:** Split into batches of 200 IDs if needed.

---

#### Phase 2: Attribution Model Calculations

Follow the same 6-model calculation logic as Mode 1 (Phase 2), but applied to the opportunities this campaign influenced.

After calculating, extract this campaign's attributed revenue under each model.

Also calculate this campaign's **rank** under each model relative to all other campaigns that appeared in the influence data for the same opportunities.

---

#### Phase 3: Visualization

Generate a Python matplotlib script and run it to create a **two-panel figure** (`plt.subplots(1, 2, figsize=(18, 10))`).

**Left Panel — Attributed Revenue by Model:**
- Horizontal bar chart.
- Y-axis: 6 model names (Salesforce Native, First Touch, Last Touch, Linear, Time Decay, U-Shaped).
- X-axis: Attributed revenue ($).
- Each bar uses its corresponding model color:
  - Salesforce Native: `#2E86AB`
  - First Touch: `#F6511D`
  - Last Touch: `#A23B72`
  - Linear: `#57A773`
  - Time Decay: `#CCCCCC`
  - U-Shaped: `#E8A838`
- Value label on each bar formatted as `$XXK`.
- Title: `"[Campaign Name] — Attributed Revenue by Model"` (fontsize 13, bold).

**Right Panel — Influenced Opportunities:**
- Horizontal bar chart.
- Y-axis: Opportunity names (top 10 by Amount). Wrap long names to ~25 characters.
- X-axis: Opportunity Amount ($).
- Bar color based on stage:
  - Closed Won: `#2E86AB`
  - Open (any non-closed stage): `#57A773`
  - Closed Lost: `#CCCCCC`
- Text label on each bar showing the Salesforce Native influence percentage (e.g., `"35% influence"`).
- Title: `"Influenced Opportunities"` (fontsize 13, bold).
- Legend for Won/Open/Lost colors.

`plt.suptitle("[Campaign Name] — Attribution Deep-Dive", fontsize 16, fontweight='bold')`
`plt.tight_layout()`

Save to `/Users/epetersen/claudecodeprojects/april10project/campaign_attribution_chart.png` at 150 DPI. Print "Chart saved." when complete.

---

#### Phase 4: Report

##### Table 1 — Campaign Attribution Summary

| Attribution Model | Attributed Revenue | % of Total Pipeline | Influenced Deals |
|-------------------|-------------------|--------------------|--------------------|
| Salesforce Native | $XXK | XX% | N |
| First Touch | $XXK | XX% | N |
| Last Touch | $XXK | XX% | N |
| Linear | $XXK | XX% | N |
| Time Decay | $XXK | XX% | N |
| U-Shaped | $XXK | XX% | N |

"% of Total Pipeline" = this campaign's attributed revenue / sum of all campaigns' attributed revenue under the same model.

##### Table 2 — Influenced Opportunities

| Opportunity | Amount | Stage | Close Date | SF Native Influence | Total Campaign Touches |
|-------------|--------|-------|------------|--------------------|-----------------------|
| _name_ | $XXK | Closed Won | YYYY-MM-DD | XX% | N |
| ... | ... | ... | ... | ... | ... |

##### Table 3 — Touchpoint Timeline (top 3 opportunities by Amount)

For each of the top 3 opportunities, show the full buyer journey:

> **[Opportunity Name] ($XXK — [Stage]):**
> 1. _YYYY-MM-DD_ — [Campaign Name] _(First Touch)_
> 2. _YYYY-MM-DD_ — [Campaign Name]
> 3. _YYYY-MM-DD_ — **[This Campaign]** _(highlighted)_
> 4. _YYYY-MM-DD_ — [Campaign Name] _(Last Touch before Opp Created YYYY-MM-DD)_

Highlight the current campaign in bold. Label first and last touches.

##### Insights

Provide 3–5 bullet points covering:
- This campaign's primary role in the buyer journey (early-stage awareness, mid-funnel engagement, or late-stage conversion) based on where it appears in touchpoint timelines.
- How much its attributed revenue shifts across models and what that reveals (e.g., high on First Touch but low on Last Touch = great at generating initial awareness but other campaigns close the deal).
- Comparison to competing campaigns on the same deals — which campaigns does it share influence with most often?
- Recommendations for optimizing this campaign's positioning.

---

### Mode 3: Deal Reverse Attribution

#### Phase 1: Data Collection

##### Step 1 — Query CampaignInfluence for This Opportunity

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, CampaignId, Campaign.Name, Campaign.Type, OpportunityId, Opportunity.Name, Opportunity.Amount, Opportunity.IsWon, Opportunity.StageName, Opportunity.CloseDate, Opportunity.CreatedDate, ContactId, Influence FROM CampaignInfluence WHERE OpportunityId = '<opportunity_id>' ORDER BY Influence DESC" \
  --result-format json
```

If zero records, report: "This opportunity has no CampaignInfluence records — no campaigns have been linked to this deal through influence tracking." Stop here.

##### Step 2 — Query CampaignMember Touchpoint Timeline

Collect all unique ContactId values from Step 1:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, CampaignId, Campaign.Name, ContactId, CreatedDate, FirstRespondedDate, HasResponded FROM CampaignMember WHERE ContactId IN ('<id1>','<id2>') ORDER BY ContactId, CreatedDate ASC" \
  --result-format json
```

##### Step 3 — Query OpportunityContactRole

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, ContactId, Contact.Name, OpportunityId, Role FROM OpportunityContactRole WHERE OpportunityId = '<opportunity_id>'" \
  --result-format json
```

---

#### Phase 2: Attribution Model Calculations

Follow the same 6-model calculation logic as Mode 1 (Phase 2), but for this single opportunity.

Since there is only one opportunity, express results as **percentages** (not dollar amounts) — how much of this deal's value each campaign gets credit for under each model.

---

#### Phase 3: Visualization

Generate a Python matplotlib script and run it to create a **grouped horizontal bar chart** showing campaign influence on this deal.

**Chart specification:**
- Y-axis: Campaign names that touched this deal.
- X-axis: Attribution percentage (0–100%).
- 6 bars per campaign group (one per model), using model colors:
  - Salesforce Native: `#2E86AB`
  - First Touch: `#F6511D`
  - Last Touch: `#A23B72`
  - Linear: `#57A773`
  - Time Decay: `#CCCCCC`
  - U-Shaped: `#E8A838`
- Bar height: ~0.12 per bar, with ~0.08 gap between groups.
- Horizontal legend at the top, single row.
- Title: `"Deal Attribution — [Opportunity Name] ($XXK)"` (fontsize 16, bold).
- Vertical dashed line at the average influence percentage with a label.
- `plt.tight_layout()` before save.
- figsize: `(14, max(6, num_campaigns * 1.2))`

Save to `/Users/epetersen/claudecodeprojects/april10project/campaign_attribution_chart.png` at 150 DPI. Print "Chart saved." when complete.

---

#### Phase 4: Report

##### Table 1 — Deal Overview

| Field | Value |
|-------|-------|
| Opportunity | _name_ |
| Amount | $XXK |
| Stage | _stage_ |
| Close Date | _YYYY-MM-DD_ |
| Created Date | _YYYY-MM-DD_ |
| Contact Roles | _Name (Role), Name (Role), ..._ |
| Total Campaign Touches | _N_ |
| Days from First Touch to Opp Created | _N days_ |

##### Table 2 — Campaign Influence Breakdown

| Campaign | Type | Touch Date | SF Native | First Touch | Last Touch | Linear | Time Decay | U-Shaped |
|----------|------|------------|-----------|-------------|------------|--------|------------|----------|
| _name_ | _type_ | _YYYY-MM-DD_ | XX% | XX% | XX% | XX% | XX% | XX% |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

Sort by Salesforce Native influence descending. "Touch Date" is the earliest CampaignMember.CreatedDate for that campaign among the contacts on this deal.

##### Table 3 — Buyer Journey Timeline

Show each contact's journey through campaigns leading to this deal:

> **[Contact Name] ([Role]):**
> `YYYY-MM-DD` [Campaign Name] → `YYYY-MM-DD` [Campaign Name] → `YYYY-MM-DD` [Campaign Name]
>
> **[Contact Name] ([Role]):**
> `YYYY-MM-DD` [Campaign Name] → `YYYY-MM-DD` [Campaign Name]
>
> **Opportunity Created:** _YYYY-MM-DD_ | **Close Date:** _YYYY-MM-DD_

If OpportunityContactRole returned no records, show contacts without roles: "[Contact ID]" instead of "[Contact Name] ([Role])".

##### Insights

Provide 3–5 bullet points covering:
- Which campaign was the "deal maker" — the one with the highest influence across the most models.
- How many touches this deal required and whether that's above or below average (if you have data from Mode 1 for comparison).
- Whether the buying journey was single-stakeholder or multi-stakeholder (based on number of contacts with OpportunityContactRoles).
- Time from first campaign touch to opportunity creation — the marketing-influenced sales cycle.
- Which campaign type (Email, Event, etc.) appeared most often in this deal's journey.

---

### Important Notes

- **Escape single quotes** in all field values by doubling them (e.g., `it''s`).
- **SOQL has no JOINs.** Query objects separately and correlate results in-memory using shared IDs (ContactId, OpportunityId, CampaignId).
- **SOQL `IN` clause limit:** Batch queries with more than 200 IDs into multiple queries of 200 IDs each, then combine results.
- **SOQL row limit:** If any query returns exactly 2,000 records, warn the user that results may be truncated and suggest adding time filters to narrow the scope.
- **Opportunities with $0 or null Amount:** Include in deal count metrics but exclude from revenue attribution calculations. Note how many were excluded.
- **Post-opportunity campaign touches:** CampaignMember records with `CreatedDate > Opportunity.CreatedDate` should be excluded from attribution calculations. They can be noted separately as "post-creation engagement" if relevant.
- **Single-touch opportunities:** When an opportunity has only one campaign touch, all 6 models agree at 100%. Note this in the report rather than showing redundant identical rows.
- **Time Decay half-life:** Use 7 days. This means a touch 7 days before opportunity creation gets 50% weight, 14 days gets 25%, 21 days gets 12.5%. Note this assumption in the report.
- **CampaignInfluence returns 0 records:** Fall back to Campaign rollup fields (`AmountWonOpportunities`, `NumberOfWonOpportunities`) for a simplified view. Note the limitation.
- **No OpportunityContactRole records:** Use `CampaignInfluence.ContactId` to link contacts to opportunities instead. Note that contact roles will not be available.
- **Today's date is 2026-04-14** — use this for any date-relative calculations.
- **Target org:** Always use `next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com`.

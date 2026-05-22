---
name: campaign-retro
description: "Post-mortem analysis of completed Salesforce campaigns. Calculates ROI, response rates, cost efficiency, and compares against peer campaigns. Argument: campaign name for analysis, or omit for a leaderboard of all completed campaigns."
allowed-tools:
  - Bash
  - Write
  - Read
---

# Campaign Retro — Post-Mortem Analysis

## Live Data

Completed/inactive campaigns with final metrics:
!`sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT Id, Name, Type, Status, IsActive, StartDate, EndDate, NumberOfContacts, NumberOfLeads, NumberOfConvertedLeads, NumberOfResponses, NumberOfWonOpportunities, AmountWonOpportunities, AmountAllOpportunities, BudgetedCost, ActualCost, ExpectedRevenue, NumberSent, Description FROM Campaign WHERE IsActive = false ORDER BY EndDate DESC NULLS LAST" --result-format json`

## User Request

$ARGUMENTS

## Instructions

### If `$ARGUMENTS` names a specific campaign:

**Step 1:** Find the named campaign in the data above and identify its Type.

**Step 2:** Run a member status breakdown query:
```
sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT Status, HasResponded, COUNT(Id) member_count FROM CampaignMember WHERE Campaign.Name = '<campaign name>' GROUP BY Status, HasResponded ORDER BY COUNT(Id) DESC" --result-format json
```

**Step 3:** Run a peer comparison query using the campaign's Type:
```
sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT Name, Type, NumberOfContacts, NumberOfLeads, NumberOfConvertedLeads, NumberOfResponses, NumberOfWonOpportunities, AmountWonOpportunities, ActualCost FROM Campaign WHERE Type = '<type>' ORDER BY EndDate DESC NULLS LAST" --result-format json
```

**Step 4:** Provide the full post-mortem:

1. **Campaign Scorecard:**
   - Total reach (contacts + leads)
   - Response rate: NumberOfResponses / (NumberOfContacts + NumberOfLeads)
   - Lead conversion rate: NumberOfConvertedLeads / NumberOfLeads
   - Won opportunities and pipeline generated (AmountAllOpportunities)
   - Revenue closed (AmountWonOpportunities)
   - ROI: (AmountWonOpportunities - ActualCost) / ActualCost
   - Cost per response: ActualCost / NumberOfResponses
   - Cost per won opportunity: ActualCost / NumberOfWonOpportunities

2. **Member Funnel:** Status breakdown with HasResponded overlay

3. **Peer Comparison:** How this campaign performed vs. other campaigns of the same Type on key metrics (response rate, conversion rate, ROI, cost efficiency). Call out where it over/underperformed.

4. **Key Takeaways:** 3-5 bullet points on what worked, what didn't, and what to do differently next time.

5. **Visualization:** Generate a Python matplotlib script and run it to create a horizontal bar chart comparing this campaign vs. the average of its peer campaigns on: response rate, conversion rate, and ROI. Use colors `#2E86AB` (this campaign) and `#CCCCCC` (peer average). Save to `/Users/epetersen/claudecodeprojects/april10project/campaign_retro_chart.png` at 150 DPI. Print "Chart saved." when complete.

### If `$ARGUMENTS` is empty:

Provide a **Campaign Leaderboard** of all completed campaigns, ranked by ROI (where cost data exists). Show:

| Rank | Campaign | Type | Response Rate | Conversion Rate | ROI | Revenue |
|------|----------|------|---------------|-----------------|-----|---------|

Then highlight the top 3 and bottom 3, with brief notes on what distinguished them.

Generate a chart showing the top 10 campaigns by ROI as a horizontal bar chart. Save to `/Users/epetersen/claudecodeprojects/april10project/campaign_retro_chart.png` at 150 DPI.

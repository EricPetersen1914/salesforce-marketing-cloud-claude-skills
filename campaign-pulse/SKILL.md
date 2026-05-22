---
name: campaign-pulse
description: "Check current status of active Salesforce campaigns. Shows engagement rates, member status funnels, budget burn, and flags underperformers. Optional argument: specific campaign name for deep-dive."
allowed-tools:
  - Bash
  - Write
  - Read
---

# Campaign Pulse — Active Campaign Monitor

## Live Data

Active campaigns with current metrics:
!`sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT Id, Name, Type, Status, StartDate, EndDate, NumberOfContacts, NumberOfLeads, NumberOfConvertedLeads, NumberOfResponses, NumberOfWonOpportunities, AmountWonOpportunities, BudgetedCost, ActualCost, ExpectedRevenue, NumberSent FROM Campaign WHERE IsActive = true ORDER BY StartDate DESC" --result-format json`

Member status breakdown across active campaigns:
!`sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT Campaign.Name, Status, COUNT(Id) member_count FROM CampaignMember WHERE Campaign.IsActive = true GROUP BY Campaign.Name, Status ORDER BY Campaign.Name, COUNT(Id) DESC" --result-format json`

## User Request

$ARGUMENTS

## Instructions

Analyze the live Salesforce campaign data above and provide:

1. **Dashboard Summary Table** for each active campaign:
   - Campaign name, type, start/end dates
   - Total members (contacts + leads)
   - Response rate: NumberOfResponses / (NumberOfContacts + NumberOfLeads)
   - Conversion rate: NumberOfConvertedLeads / NumberOfLeads (if leads > 0)
   - Budget burn: ActualCost vs BudgetedCost (percent spent)
   - Won opportunities and revenue

2. **Member Status Funnel** — For each campaign, show the breakdown of member statuses from the CampaignMember query. Display as a clear funnel (e.g., Sent -> Responded -> Converted).

3. **Alerts** — Flag any campaigns that have:
   - Response rate below 20%
   - Budget burn above 80% with response rate below average
   - EndDate within 14 days of today (2026-04-10) but engagement below average
   - Zero responses despite having members

4. **Visualization** — Generate a Python matplotlib script and run it to create a stacked horizontal bar chart showing member status distribution across active campaigns. Use the style from the existing `campaign_members_chart.py` (colors: `#2E86AB`, `#F6511D`, plus `#A23B72` and `#57A773` for additional statuses). Save to `/Users/epetersen/claudecodeprojects/april10project/campaign_pulse_chart.png` at 150 DPI. Print "Chart saved." when complete.

### If a specific campaign is named in `$ARGUMENTS`:

Run an additional targeted query:
```
sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT Status, HasResponded, COUNT(Id) member_count FROM CampaignMember WHERE Campaign.Name = '<campaign name>' GROUP BY Status, HasResponded ORDER BY COUNT(Id) DESC" --result-format json
```

Then provide a deep-dive on that specific campaign:
- Detailed member status funnel with HasResponded breakdown
- Engagement trajectory assessment (is momentum building or stalling?)
- Specific recommendations for improving performance

If `$ARGUMENTS` is empty, analyze all active campaigns.

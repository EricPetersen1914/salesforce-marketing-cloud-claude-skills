---
name: campaign-landscape
description: "Analyze historical Salesforce campaigns to inform new campaign planning. Shows campaign types, performance metrics, conversion rates, and ROI. Optional argument: campaign type to filter (e.g., 'Email', 'Conference')."
allowed-tools:
  - Bash
  - Write
  - Read
---

# Campaign Landscape — Planning Intelligence

## Live Data

All campaigns with performance metrics:
!`sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT Id, Name, Type, Status, IsActive, StartDate, EndDate, NumberOfContacts, NumberOfLeads, NumberOfConvertedLeads, NumberOfResponses, NumberOfWonOpportunities, AmountWonOpportunities, AmountAllOpportunities, BudgetedCost, ActualCost, ExpectedRevenue, NumberSent, Description FROM Campaign ORDER BY StartDate DESC NULLS LAST" --result-format json`

Aggregate performance by campaign type:
!`sf data query --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" --query "SELECT Type, COUNT(Id) cnt, SUM(NumberOfContacts) total_contacts, SUM(NumberOfLeads) total_leads, SUM(NumberOfConvertedLeads) total_converted, SUM(NumberOfResponses) total_responses, SUM(NumberOfWonOpportunities) total_won_opps, SUM(AmountWonOpportunities) total_won_amount FROM Campaign GROUP BY Type ORDER BY COUNT(Id) DESC" --result-format json`

## User Request

$ARGUMENTS

## Instructions

Analyze the live Salesforce campaign data above and provide:

1. **Campaign Type Summary Table** — For each campaign type, show:
   - Number of campaigns
   - Total members (contacts + leads)
   - Response rate: total_responses / (total_contacts + total_leads)
   - Lead conversion rate: total_converted / total_leads (if leads > 0)
   - Won opportunities and revenue
   - ROI: (total_won_amount - total cost) / total cost (where cost data exists)

2. **Top Performing Campaigns** — Rank individual campaigns by response rate and conversion rate. Highlight the top 5.

3. **Type-Level Insights** — Which campaign types produce:
   - Best lead-to-conversion ratios
   - Highest response rates
   - Best revenue per campaign

4. **Recommendations** — Based on the patterns, suggest:
   - Which campaign types to invest more in
   - Which types are underperforming and may need rethinking
   - Any gaps (types not being used that could be valuable)

5. **Visualization** — Generate a Python matplotlib script and run it to create a grouped bar chart comparing campaign types on response rate and conversion rate. Use these colors: `#2E86AB` (primary), `#F6511D` (secondary), `#A23B72` (tertiary). Save the chart to `/Users/epetersen/claudecodeprojects/april10project/campaign_landscape_chart.png` at 150 DPI. Print "Chart saved." when complete.

If `$ARGUMENTS` specifies a campaign type, filter the analysis to focus on that type and compare individual campaigns within it.

If `$ARGUMENTS` is empty, analyze all campaign types.

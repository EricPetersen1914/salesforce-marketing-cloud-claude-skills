---
name: campaign-members
description: "Manage Salesforce Campaign Members. Query contacts/leads, check saturation, add to campaigns with smart recommendations, update member statuses. Argument: describe what you need (e.g., 'find VP contacts at enterprise accounts', 'add Jane Doe to Spring Campaign as Sent', 'update Sent to Responded on Email Blast')."
allowed-tools:
  - Bash
  - Read
  - Write
---

# Campaign Members — Audience Management & Campaign Assignment

## User Request

$ARGUMENTS

## Instructions

You are helping a marketing team member manage Salesforce Campaign Members. This skill supports three modes of operation. Follow the instructions for the detected mode exactly.

---

### Mode Detection

Inspect `$ARGUMENTS` to determine the mode:

- **Mode 1 — Query & Add to Campaign:** The user describes an audience or filter criteria. Keywords: "find", "search", "query", "who", "contacts with", "leads where", "people at", "audience", or any natural language description of filtering criteria. Also triggered when `$ARGUMENTS` is empty (ask the user to describe their audience).
- **Mode 2 — Single Record Add:** The user names a specific person and a campaign. Pattern: "add [person name] to [campaign name]", often with "set status to" or "as [status]".
- **Mode 3 — Bulk Status Update:** The user wants to change statuses on existing campaign members. Keywords: "update", "change status", "move from [status] to [status]", "set all [status] to [status]". References an existing campaign plus status transitions.

If ambiguous, ask the user which mode they intend.

---

### Mode 1: Query & Add to Campaign

#### Phase 1: Audience Discovery & Campaign Selection

##### Step 1 — Build & Run the Audience Query

Translate the user's natural language description into a SOQL query. Use these cross-object patterns (SOQL does not support JOINs — use relationship fields and subqueries instead):

**Contact queries:**

```sql
SELECT Id, FirstName, LastName, Title, Email, Account.Name, Account.Industry, Account.Type
FROM Contact
WHERE <user_criteria>
```

Common cross-object patterns for Contacts:

- Filter by Account fields: `Account.Type = 'Customer - Direct'`, `Account.Industry = 'Technology'`, `Account.NumberOfEmployees > 500`
- Contacts at accounts with open opportunities:
  ```sql
  Account.Id IN (SELECT AccountId FROM Opportunity WHERE IsClosed = false)
  ```
- Contacts at accounts with opportunities above a value:
  ```sql
  Account.Id IN (SELECT AccountId FROM Opportunity WHERE Amount > 50000 AND IsClosed = false)
  ```
- Title filtering: `Title LIKE '%VP%'`, `Title LIKE '%Director%'`, `Title LIKE '%Chief%'`
- Exclude contacts already in a specific campaign:
  ```sql
  Id NOT IN (SELECT ContactId FROM CampaignMember WHERE Campaign.Name = 'Campaign Name')
  ```

**Lead queries:**

```sql
SELECT Id, FirstName, LastName, Title, Email, Company, Industry, Status
FROM Lead
WHERE <user_criteria> AND IsConverted = false
```

Common Lead patterns:
- Company size: `NumberOfEmployees > 100`
- Status filtering: `Status = 'Open - Not Contacted'`
- Industry: `Industry = 'Technology'`

**Important SOQL notes:**
- Always include `Id`, `FirstName`, `LastName`, `Title`, `Email` in the SELECT
- For Contacts, include `Account.Name`. For Leads, include `Company`.
- Use `LIKE '%keyword%'` for partial text matching
- Use subqueries for cross-object filtering (e.g., Contacts at Accounts with Opportunities)
- SOQL `IN` clauses support up to ~2,000 IDs
- Add `LIMIT 200` to avoid excessively large result sets

Run the query:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "<SOQL_QUERY>" \
  --result-format json
```

Present results in a numbered table:

> **Found [N] matching contacts:**
>
> | # | Name | Title | Account | Email |
> |---|------|-------|---------|-------|
> | 1 | Jane Smith | VP Sales | Acme Corp | jane@acme.com |
> | 2 | Bob Jones | VP Marketing | Beta Inc | bob@beta.com |
> | ... | ... | ... | ... | ... |

If zero results, suggest adjustments to the criteria and ask the user to refine.

---

##### Step 2 — Saturation Analysis

For all Contact IDs from Step 1, query how many active campaigns each person is already in:

```sql
SELECT ContactId, Contact.Name, COUNT(Id) active_campaign_count
FROM CampaignMember
WHERE Campaign.IsActive = true
  AND ContactId IN ('<id1>', '<id2>', '<id3>')
GROUP BY ContactId, Contact.Name
```

For Lead IDs, use `LeadId` and `Lead.Name` instead.

**Batching:** If there are more than 200 IDs, split into multiple queries of 200 IDs each and combine the results.

**Saturation thresholds:**

| Level | Active Campaigns | Action |
|-------|-----------------|--------|
| Undersaturated | 0 | No flag |
| Moderate | 1-2 | Note |
| Oversaturated | 3+ | Warning flag |

People not found in the saturation query have 0 active campaigns (undersaturated).

---

##### Step 3 — Present Saturation-Annotated Results

Re-present the audience list with saturation data:

> **Audience with Saturation Analysis:**
>
> | # | Name | Title | Account | Active Campaigns | Saturation |
> |---|------|-------|---------|-----------------|------------|
> | 1 | Jane Smith | VP Sales | Acme Corp | 4 | Oversaturated |
> | 2 | Bob Jones | VP Marketing | Beta Inc | 1 | Moderate |
> | 3 | Alice Lee | VP Eng | Gamma LLC | 0 | Undersaturated |
>
> **Saturation Alert:** [N] of [total] contacts are in 3+ active campaigns. Adding them to another campaign risks audience fatigue.
>
> **How would you like to handle oversaturated contacts?**
> - **(a) Exclude all** — Remove all oversaturated contacts from the list
> - **(b) Review individually** — I'll show each oversaturated contact's current campaigns so you can decide one by one
> - **(c) Include everyone** — Add all contacts regardless of saturation

If the user chooses **(b)**, for each oversaturated contact, query and show their current campaigns:

```sql
SELECT Campaign.Name, Campaign.Type, Status
FROM CampaignMember
WHERE ContactId = '<contact_id>' AND Campaign.IsActive = true
ORDER BY Campaign.Name
```

Present as:
> **Jane Smith** — currently in 4 active campaigns:
> - Annual Customer Conference (Status: Responded)
> - Q2 Email Nurture (Status: Sent)
> - Executive Engagement Series (Status: Sent)
> - Product Launch Webinar (Status: Sent)
>
> **Include or exclude?**

Wait for the user's decision on each oversaturated contact before proceeding.

---

##### Step 4 — Campaign Recommendation

After the saturation review, query active campaigns with performance data:

```sql
SELECT Id, Name, Type, Status, Description, StartDate, EndDate,
       NumberOfContacts, NumberOfLeads, NumberOfResponses,
       NumberOfWonOpportunities, AmountWonOpportunities
FROM Campaign
WHERE IsActive = true
ORDER BY StartDate DESC
```

Recommend the top 3 campaigns based on these criteria (in priority order):

1. **Contextual relevance** (most important) — Match the campaign's `Description` and `Type` against the user's original audience query. If the user searched for "VP contacts at enterprise accounts," a campaign described as "Executive engagement for enterprise customers" is highly relevant. Use your judgment to assess semantic fit.
2. **Campaign capacity** — Prefer campaigns with a future `EndDate` and relatively fewer existing members (room to grow).
3. **Campaign effectiveness** — Among relevant campaigns, prefer those with higher response rates: `NumberOfResponses / (NumberOfContacts + NumberOfLeads)`.

Present recommendations:

> **Recommended Campaigns:**
>
> | # | Campaign | Type | Response Rate | Members | Why |
> |---|----------|------|---------------|---------|-----|
> | 1 | Enterprise Exec Engagement | Email | 45% | 23 | Matches executive audience; strong engagement |
> | 2 | Q2 Product Launch | Multi-Channel | 32% | 45 | Active, room for growth |
> | 3 | Customer Conference Invite | Event | 78% | 89 | Highest response rate |
>
> **Which campaign would you like to add these contacts to?** Enter a number above, or provide any campaign name.

Wait for the user to select a campaign.

---

##### Step 5 — Final Confirmation

After the user selects a campaign, present a final confirmation:

> **Ready to add [N] members to "[Campaign Name]":**
>
> | # | Name | Type | Status |
> |---|------|------|--------|
> | 1 | Bob Jones | Contact | Sent |
> | 2 | Alice Lee | Contact | Sent |
> | 3 | Tom Chen | Lead | Sent |
>
> **Default member status:** Sent
>
> **Confirm? Let me know to proceed, or adjust the status/list.**

**STOP HERE.** Do not create any records until the user confirms.

---

#### Phase 2: Add Campaign Members (after user confirms)

##### Step 1 — Check for Duplicates

Before creating records, check which people are already members of the selected campaign:

```sql
SELECT ContactId, LeadId
FROM CampaignMember
WHERE CampaignId = '<campaign_id>'
  AND (ContactId IN ('<id1>', '<id2>') OR LeadId IN ('<id3>', '<id4>'))
```

If any duplicates are found, report them and exclude from creation:

> **Note:** 2 contacts are already members of this campaign and will be skipped: Jane Smith, Mark Taylor.

##### Step 2 — Create Records

**If 10 or fewer records** — loop individual creates:

```bash
sf data create record \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --sobject CampaignMember \
  --values "CampaignId='<campaign_id>' ContactId='<contact_id>' Status='Sent'" \
  --json
```

Use `LeadId` instead of `ContactId` for Lead records. Use the user-specified status or default to "Sent".

**If more than 10 records** — write a CSV and use bulk import:

Step 2a — Generate the CSV file. If the list contains **only Contacts**:

```csv
CampaignId,ContactId,Status
<campaign_id>,<contact_id_1>,Sent
<campaign_id>,<contact_id_2>,Sent
```

If the list contains **only Leads**:

```csv
CampaignId,LeadId,Status
<campaign_id>,<lead_id_1>,Sent
<campaign_id>,<lead_id_2>,Sent
```

If the list contains **both Contacts and Leads**, create two separate CSV files — one for Contacts and one for Leads — and run two bulk imports.

Write the CSV to `/Users/epetersen/claudecodeprojects/april10project/campaign_members_import.csv` (or `_import_contacts.csv` and `_import_leads.csv` if split).

Step 2b — Run the bulk import:

```bash
sf data import bulk \
  --sobject CampaignMember \
  --file /Users/epetersen/claudecodeprojects/april10project/campaign_members_import.csv \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --wait 5 \
  --json
```

If the bulk job does not complete within the wait period, use `sf data bulk results --job-id <job_id>` to check status.

##### Step 3 — Verify

Query the campaign to confirm the new members:

```sql
SELECT Status, COUNT(Id) member_count
FROM CampaignMember
WHERE CampaignId = '<campaign_id>'
GROUP BY Status
ORDER BY COUNT(Id) DESC
```

##### Step 4 — Report

> **Campaign members added successfully!**
>
> - **Campaign:** [Campaign Name]
> - **Members added:** [N]
> - **Duplicates skipped:** [N]
> - **Oversaturated excluded:** [N]
> - **Member status:** Sent
>
> **Updated Campaign Member Funnel:**
>
> | Status | Count |
> |--------|-------|
> | Sent | 47 |
> | Responded | 12 |
> | ... | ... |

---

### Mode 2: Single Record Add

#### Phase 1: Find & Check

##### Step 1 — Find the Person

Search across both Contact and Lead objects:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, FirstName, LastName, Title, Email, Account.Name FROM Contact WHERE Name LIKE '%<person_name>%'" \
  --result-format json
```

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, FirstName, LastName, Title, Email, Company FROM Lead WHERE Name LIKE '%<person_name>%' AND IsConverted = false" \
  --result-format json
```

If multiple matches are found, present them and ask the user to choose:

> **I found multiple matches for "[person name]":**
>
> | # | Name | Type | Title | Account/Company | Email |
> |---|------|------|-------|-----------------|-------|
> | 1 | Jane Doe | Contact | VP Sales | Acme Corp | jane@acme.com |
> | 2 | Jane Doe | Lead | Director | Beta LLC | jane@beta.com |
>
> **Which one?**

If no matches are found, inform the user and suggest alternate spellings.

##### Step 2 — Find the Campaign

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Type, Status, IsActive FROM Campaign WHERE Name LIKE '%<campaign_name>%'" \
  --result-format json
```

If multiple matches, present and ask. If no matches, suggest alternatives.

##### Step 3 — Saturation Check

Query all active campaigns this person is currently a member of:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Campaign.Name, Campaign.Type, Status FROM CampaignMember WHERE ContactId = '<contact_id>' AND Campaign.IsActive = true ORDER BY Campaign.Name" \
  --result-format json
```

Use `LeadId` instead of `ContactId` for Leads.

Present the saturation status:

> **Saturation check for Jane Doe:**
> - Currently in **[N] active campaigns**
>   - Campaign A (Status: Sent)
>   - Campaign B (Status: Responded)
>   - Campaign C (Status: Sent)
>
> **Saturation level:** [Undersaturated / Moderate / Oversaturated]

If oversaturated (3+):

> **Warning:** Jane Doe is already in [N] active campaigns. Adding to "[Campaign Name]" would increase this to [N+1]. Proceed anyway?

##### Step 4 — Duplicate Check

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Status FROM CampaignMember WHERE CampaignId = '<campaign_id>' AND ContactId = '<contact_id>'" \
  --result-format json
```

If already a member:

> **Jane Doe is already a member of "[Campaign Name]" with status "[current_status]".**
> Would you like to update her status to "[requested_status]" instead?

If the user says yes, update the existing record (see Mode 3 logic) instead of creating a new one.

##### Step 5 — Confirm

> **Ready to add:**
> - **Person:** Jane Doe (Contact)
> - **Campaign:** [Campaign Name]
> - **Status:** [Sent or user-specified]
> - **Current active campaigns:** [N] (will become [N+1])
>
> **Confirm?**

**STOP HERE.** Do not create the record until the user confirms.

---

#### Phase 2: Execute (after user confirms)

Create the CampaignMember record:

```bash
sf data create record \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --sobject CampaignMember \
  --values "CampaignId='<campaign_id>' ContactId='<contact_id>' Status='<status>'" \
  --json
```

Use `LeadId` instead of `ContactId` for Leads. Default status is "Sent" unless the user specified otherwise.

Report:

> **Campaign member added!**
> - **Person:** Jane Doe (Contact)
> - **Campaign:** [Campaign Name]
> - **Status:** [Status]
> - **Active campaigns now:** [N+1]

---

### Mode 3: Bulk Status Update

#### Phase 1: Query & Preview

##### Step 1 — Find the Campaign

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name, Type, Status, IsActive FROM Campaign WHERE Name LIKE '%<campaign_name>%'" \
  --result-format json
```

If multiple matches, present and ask.

##### Step 2 — Query Campaign Members with the Current Status

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Contact.Name, Lead.Name, Status FROM CampaignMember WHERE CampaignId = '<campaign_id>' AND Status = '<current_status>'" \
  --result-format json
```

If the user didn't specify a current status filter (e.g., "update all members of X to Responded"), query all members:

```sql
SELECT Id, Contact.Name, Lead.Name, Status FROM CampaignMember WHERE CampaignId = '<campaign_id>'
```

##### Step 3 — Present the Change Preview

> **Bulk Status Update Preview:**
>
> - **Campaign:** [Campaign Name]
> - **Current status:** [current] **-->** **New status:** [new]
> - **Records affected:** [N]
>
> | # | Name | Type | Current Status |
> |---|------|------|----------------|
> | 1 | Jane Smith | Contact | Sent |
> | 2 | Bob Jones | Contact | Sent |
> | 3 | Alice Lee | Lead | Sent |
> | ... | ... | ... | ... |
>
> _(showing first 25 of [N] records)_
>
> **Confirm this update?**

**STOP HERE.** Do not update any records until the user confirms.

---

#### Phase 2: Execute (after user confirms)

##### Step 1 — Update Records

**If 10 or fewer records** — loop individual updates:

```bash
sf data update record \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --sobject CampaignMember \
  --record-id "<member_id>" \
  --values "Status='<new_status>'" \
  --json
```

**If more than 10 records** — write a CSV and use bulk update:

Step 1a — Generate the CSV file:

```csv
Id,Status
<member_id_1>,Responded
<member_id_2>,Responded
<member_id_3>,Responded
```

The `Id` column must be the first column. Write the CSV to `/Users/epetersen/claudecodeprojects/april10project/campaign_members_update.csv`.

Step 1b — Run the bulk update:

```bash
sf data update bulk \
  --sobject CampaignMember \
  --file /Users/epetersen/claudecodeprojects/april10project/campaign_members_update.csv \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --wait 5 \
  --json
```

If the bulk job does not complete within the wait period, use `sf data bulk results --job-id <job_id>` to check status.

##### Step 2 — Verify

Query the updated status distribution:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Status, COUNT(Id) member_count FROM CampaignMember WHERE CampaignId = '<campaign_id>' GROUP BY Status ORDER BY COUNT(Id) DESC" \
  --result-format json
```

##### Step 3 — Report

> **Bulk update complete!**
>
> - **Campaign:** [Campaign Name]
> - **Records updated:** [N]
> - **Status change:** [old] --> [new]
>
> **Updated Member Status Funnel:**
>
> | Status | Count |
> |--------|-------|
> | Responded | 47 |
> | Sent | 12 |
> | ... | ... |

---

### Important Notes

- **Escape single quotes** in field values by doubling them (e.g., `it''s`)
- **SOQL has no JOINs.** Use relationship field traversal (e.g., `Contact.Account.Name`) and semi-join subqueries (e.g., `Id IN (SELECT ContactId FROM ...)`) for cross-object filtering.
- **CampaignMember unique constraint:** A Contact or Lead can only be a member of a given Campaign once. The combination of `CampaignId + ContactId` (or `CampaignId + LeadId`) must be unique. Always check for duplicates before creating.
- **CampaignMember requires either ContactId or LeadId** — never both on the same record.
- **Default member status** is "Sent" unless the user specifies otherwise. Valid statuses depend on the campaign's configuration, but "Sent" and "Responded" are standard defaults.
- **Saturation thresholds:** 0 = Undersaturated, 1-2 = Moderate, 3+ = Oversaturated. These are appropriate for a demo org. The guardrail is advisory — the user always has the final decision.
- **Bulk threshold:** Use individual CLI commands for 10 or fewer records. Use CSV + bulk API for more than 10.
- **CSV file locations:** `campaign_members_import.csv` for adds, `campaign_members_update.csv` for status updates. These are written to the project root.
- **SOQL LIMIT:** Always add `LIMIT 200` to audience queries to prevent excessively large result sets. If the user needs more, they can request a higher limit.
- **Batching saturation queries:** If the audience has more than 200 IDs, split the `IN` clause into batches of 200 IDs per query.
- If `$ARGUMENTS` is empty or too vague to determine the mode, ask the user what they'd like to do with campaign members.
- If a `sf data create record` or `sf data update record` command fails, report the error clearly and suggest fixes.

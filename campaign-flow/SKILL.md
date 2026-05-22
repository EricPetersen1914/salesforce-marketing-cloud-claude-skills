---
name: campaign-flow
description: "Build and deploy a Salesforce marketing Journey flow (segment-triggered) from a flow description. Generates flow XML with email sends, waits, engagement-based path splits, A/B experiments, and CRM updates. Argument: describe your flow journey."
allowed-tools:
  - Bash
  - Read
  - Write
  - Skill
---

# Campaign Flow — Build & Deploy a Marketing Journey Flow

## User's Flow Description

$ARGUMENTS

## Instructions

You are helping a marketing team member build a Salesforce Journey flow (segment-triggered) and deploy it to their org. Follow this two-phase process exactly.

---

### Phase 1: Design & Present for Review

Using the flow description in `$ARGUMENTS`, design a complete journey flow. Use your marketing expertise to choose the right step types, timing, and branching logic. The flow should use a **segment-triggered Journey** as the default template.

Present the proposal in two parts:

**1. Flow Summary Table:**

| Field | Value |
|-------|-------|
| Flow Label | _Human-readable name for the flow_ |
| Flow API Name | _Label with spaces replaced by underscores, alphanumeric only_ |
| Description | _1-2 sentence description of the journey_ |
| Process Type | Journey |
| Trigger Type | Segment |
| Campaign | _If the user mentioned a campaign, include the name here. Otherwise "None specified — configure in Flow Builder"_ |
| Segment | _To be configured in Phase 1c_ |
| Email Content | _To be configured in Phase 1b_ |
| Schedule | _To be configured in Phase 1d_ |
| Re-Entry | _To be configured in Phase 1e_ |

**2. Flow Steps Table:**

| Step # | Type | Label | Connects To | Notes |
|--------|------|-------|-------------|-------|
| 1 | Start (Segment Trigger) | _Entry point_ | Step 2 | Segment configured in Phase 1c |
| 2 | Send Email | _Email label_ | Step 3 | Content configured in Phase 1b |
| 3 | Wait (Duration) | _Wait label_ | Step 4 | _e.g., 2 Days_ |
| ... | ... | ... | ... | ... |

Use these step types as needed:
- **Send Email** — sends an email message
- **Wait (Duration)** — pauses for a set time (Hours, Days, Weeks)
- **Wait (Until Event)** — waits for an engagement event (email open, link click, bounce, or reply) on a prior email action, with a configurable timeout fallback. **This is the preferred step for engagement-based branching.** Requires: the prior email action to monitor, a timeout duration, and (for clicks) a link selection (specific link or any link).
- **Decision** — branches based on Data Cloud data graph attributes (e.g., record field values, segment membership). **Do not use for engagement-based branching (opens, clicks) — use Wait (Until Event) instead.**
- **Experiment** — A/B test split with percentage-based paths
- **Update Record** — updates a CRM record (e.g., Lead, Contact, CampaignMember)
- **Exit Rule** — removes contacts from the flow based on a condition

**3. Path Diagram:**

Show a simple ASCII diagram of the flow paths. Example:

```
[Start] --> [Send Email 1] --> [Wait 2 Days] --> [Check Click?]
                                                      |
                                            Yes ------+------ No
                                             |                  |
                                      [Send Demo Invite]  [Send Follow-up]
```

After presenting all three parts, ask the user:

> **Does this flow structure look good? Let me know if you'd like to adjust any steps, or confirm and I'll move on to email content and segment configuration.**

Wait for the user to confirm the flow structure before proceeding to Phase 1b.

---

#### Phase 1b: Email Content Strategy

Once the flow structure is confirmed, ask the user how they want to handle email content for the Send Email steps in the flow:

> **How would you like to configure the email content for this flow?**
>
> **(a) Use existing CMS emails** — I'll search the CMS library for emails that match your flow steps and let you assign them.
> **(b) Create new emails** — I'll use the /cms-content skill to create new email content for each step. You can choose to create them before or after deploying the flow.
> **(c) Use placeholders** — Deploy with empty email activities (configure content later in Flow Builder).

Handle each option as follows:

**Option (a) — Use existing CMS emails:**

1. List existing email content from CMS:

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --list-content --channel 0apHx0000005N2PIAU --content-type sfdc_cms__email --page-size 50
```

2. Read the returned list of emails (each has a `title` and `contentKey`). Match email titles against the flow step names and descriptions based on relevance. Present a mapping table:

> **Available CMS Emails:**
>
> | # | CMS Email Title | Content Key |
> |---|----------------|-------------|
> | 1 | _title_ | _key_ |
> | 2 | _title_ | _key_ |
> | ... | ... | ... |
>
> **Suggested Assignments:**
>
> | Flow Step | Suggested CMS Email | Content Key |
> |-----------|-------------------|-------------|
> | _Send Email 1 label_ | _matched title_ | _key_ |
> | _Send Email 2 label_ | _matched title_ | _key_ |
>
> **Does this mapping look right?** You can reassign by specifying the step and email number, or ask me to show more emails.

If the user asks for more options, re-run with a larger `--page-size` (e.g., 100). If the user wants to see the full content of a specific email, fetch it with:

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/cms_content.py --get <contentKey>
```

3. Record the selected `contentKey` for each email step for use in Phase 2.

**Option (b) — Create new emails:**

1. Ask the user:

> **Would you like to create the emails now (before deploying the flow), or after?**
> - **Before:** I'll invoke the /cms-content skill to create each email, then embed the content keys in the flow XML.
> - **After:** I'll deploy the flow with placeholders first, then create the emails separately.

2. If "before": note that the /cms-content skill will be invoked for each Send Email step during Phase 2 (Step 1d). Record the step labels and any context from the flow description for email creation.

3. If "after": treat as option (c) for flow deployment, but note in the final report that emails still need to be created via the /cms-content skill.

**Option (c) — Use placeholders:**

No additional action. The flow will be deployed without email content configured (current default behavior).

---

#### Phase 1c: Segment Selection

After email content strategy is resolved, ask about the entry segment:

> **Would you like to assign an entry segment to this flow?**
> - **Yes** — Tell me the segment name (or part of the name) and I'll look it up.
> - **No** — Skip for now (you can configure the segment later in Flow Builder).

If the user provides a segment name, record it for lookup in Phase 2.

---

#### Phase 1d: Schedule Configuration

After segment selection, ask about the flow schedule:

> **How should this flow be scheduled?**
> - **(a) Run once — start on activation** — The flow runs once and begins as soon as it is activated.
> - **(b) Run once — specific date and time** — The flow runs once at a scheduled date and time. Tell me the date and time.
> - **(c) Recurring** — The flow runs on a repeating schedule. Tell me the start date/time and frequency (Hourly, Daily, Weekly, Monthly, or Yearly).

Record the schedule type, and if applicable, the start date, start time, and frequency for use in the `<start>` element during Phase 2.

---

#### Phase 1e: Re-Entry Logic

After schedule configuration, ask about re-entry:

> **Can contacts re-enter this flow?**
> - **(a) Always** — Contacts can re-enter at any time, even while already in the flow.
> - **(b) After completion** — Contacts can re-enter only after they've exited/completed the flow.
> - **(c) Never** — Contacts can only enter the flow once.

Record the re-entry selection for use in the `<start>` element during Phase 2.

---

**STOP HERE.** Do not generate XML or deploy until all Phase 1 decisions (flow structure, email content strategy, segment, schedule, and re-entry) are confirmed.

---

### Phase 2: Generate XML & Deploy (after user confirms)

Once the user approves (or after incorporating changes), follow these steps in order:

---

#### Step 1 — Look Up Campaign (if applicable)

If the user referenced a campaign by name, query for its Id:

```
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name FROM Campaign WHERE Name = '<campaign name>'" \
  --result-format json
```

Note the Campaign Id for the post-deploy summary. Campaign linkage is configured in Flow Builder, not in the flow XML.

---

#### Step 1b — Resolve Org Configuration IDs (if email content is configured)

If the user chose option (a) or (b) for email content in Phase 1b (not placeholders), query the org for the required sender and subscription IDs. These values are the same for all email steps in the flow.

**Query the "no reply" sender:**

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, DisplayName, Address FROM OrgWideEmailAddress WHERE DisplayName = 'no reply'" \
  --result-format json
```

Record the `Id` value — this is the `senderId` for all email steps.

**Query the "Marketing" communication subscription:**

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name FROM CommunicationSubscription WHERE Name LIKE '%Marketing%'" \
  --result-format json
```

Record the `Id` — this is the `communicationSubscriptionId` for all email steps.

**Query the subscription's channel type:**

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name FROM CommSubscriptionChannelType WHERE CommunicationSubscriptionId = '<RESOLVED_COMM_SUB_ID>'" \
  --result-format json
```

Replace `<RESOLVED_COMM_SUB_ID>` with the Id from the previous query. Record the `Id` — this is the `commSubscriptionChannelTypeId` for all email steps.

If any query returns no results, warn the user and fall back to placeholder mode for that parameter:

> **Warning:** Could not find a "no reply" sender in OrgWideEmailAddress. The flow will be deployed without sender configuration — set it manually in Flow Builder.

---

#### Step 1c — Resolve Segment (if requested)

If the user specified a segment name in Phase 1c, query for it:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name FROM Segment WHERE Name LIKE '%SEGMENT_NAME%'" \
  --result-format json
```

If the query fails (e.g., `Segment` object not found), try alternative object names:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT Id, Name FROM MarketSegmentDefinition WHERE Name LIKE '%SEGMENT_NAME%'" \
  --result-format json
```

If multiple results are returned, present them and ask the user to choose:

> **I found multiple segments matching that name:**
>
> | # | Segment Name | Id |
> |---|-------------|-----|
> | 1 | _name_ | _id_ |
> | 2 | _name_ | _id_ |
>
> **Which one should I use?**

Record the selected Segment `Id` for use in the `<start>` element.

---

#### Step 1d — Create Emails via /cms-content (if option b, "before" was chosen)

If the user chose to create emails before deploying the flow (option b, "before"), invoke the /cms-content skill for each Send Email step in the flow.

For each email step, use the Skill tool. **Include the campaign topic, industry, and theme** in the args so that `/cms-content` can semantically match appropriate images from the CMS library:

```
Skill: cms-content
Args: "Create a new email for the flow step '<STEP_LABEL>'. This is part of a <CAMPAIGN_TOPIC/INDUSTRY> campaign. <Include any context from the flow description about what this email should contain.>"
```

After each /cms-content invocation completes, record the returned content key. The content key format for the flow XML is:

```
marketing--Default_Content_Workspace_1.sfdc_cms__email--<CONTENT_KEY>
```

Wait for all emails to be created and confirmed before proceeding to XML generation.

---

#### Step 2 — Generate the Flow XML

Build the `.flow-meta.xml` file using the templates below. Every flow must include:
- The **Flow Skeleton** (start element, metadata, processType)
- One or more **Flow Elements** wired together via `<connector><targetReference>`

##### Flow Skeleton Template

Every Journey flow uses this exact skeleton. Fill in the label, description, API name, and wire the start connector to the first step:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Flow xmlns="http://soap.sforce.com/2006/04/metadata">

    <!-- === ACTION CALLS go here === -->

    <apiVersion>66.0</apiVersion>
    <areMetricsLoggedToDataCloud>false</areMetricsLoggedToDataCloud>
    <dataSpace>default</dataSpace>
    <description>FLOW_DESCRIPTION_HERE</description>

    <!-- === DECISIONS go here === -->

    <environments>Default</environments>

    <!-- === EXIT RULES go here === -->

    <!-- === EXPERIMENTS go here === -->

    <interviewLabel>FLOW_LABEL_HERE {!$Flow.CurrentDateTime}</interviewLabel>
    <label>FLOW_LABEL_HERE</label>

    <processMetadataValues>
        <name>BuilderType</name>
        <value>
            <stringValue>LightningFlowBuilder</stringValue>
        </value>
    </processMetadataValues>
    <processMetadataValues>
        <name>CanvasMode</name>
        <value>
            <stringValue>AUTO_LAYOUT_CANVAS</stringValue>
        </value>
    </processMetadataValues>
    <processMetadataValues>
        <name>OriginBuilderType</name>
        <value>
            <stringValue>LightningFlowBuilder</stringValue>
        </value>
    </processMetadataValues>

    <processType>Journey</processType>

    <!-- === RECORD UPDATES go here === -->

    <start>
        <locationX>0</locationX>
        <locationY>0</locationY>
        <connector>
            <targetReference>FIRST_STEP_API_NAME</targetReference>
        </connector>
        <doesRequireRecordChangedToMeetCriteria>RE_ENTRY_VALUE</doesRequireRecordChangedToMeetCriteria>
        <object>UnifiedssotIndividual1__dlm</object>
        <!-- Include <schedule> based on Phase 1d selection -->
        <!-- <schedule>
            <frequency>FREQUENCY</frequency>
            <startDate>START_DATE</startDate>
            <startTime>START_TIME</startTime>
        </schedule> -->
        <!-- Include <segment> ONLY if a segment was resolved in Step 1c -->
        <!-- <segment>SEGMENT_ID</segment> -->
        <triggerType>Segment</triggerType>
    </start>

    <status>Draft</status>

    <!-- === WAITS go here === -->

</Flow>
```

**Schedule in Start Element:** Configure based on the user's Phase 1d selection:
- **Run once — start on activation:** Include `<schedule>` with `<frequency>Once</frequency>`. Omit `<startDate>` and `<startTime>` — the flow starts when activated.
- **Run once — specific date/time:** Include `<schedule>` with `<frequency>Once</frequency>`, `<startDate>` (ISO format, e.g., `2026-04-15`), and `<startTime>` (24-hour format, e.g., `12:00:00.000Z`).
- **Recurring:** Include `<schedule>` with `<frequency>` set to one of: `Hourly`, `Daily`, `Weekly`, `Monthly`, `Yearly`, plus `<startDate>` and `<startTime>`.
- If the user did not configure a schedule, omit the `<schedule>` element entirely.

**Re-Entry Logic in Start Element:** Configure `<doesRequireRecordChangedToMeetCriteria>` based on the user's Phase 1e selection:
- **Always:** `<doesRequireRecordChangedToMeetCriteria>false</doesRequireRecordChangedToMeetCriteria>`
- **After completion:** `<doesRequireRecordChangedToMeetCriteria>true</doesRequireRecordChangedToMeetCriteria>`
- **Never:** Omit the element (default behavior — contacts enter once only).
- If the user did not configure re-entry, omit the element.

**Segment in Start Element:** If a segment was resolved in Step 1c, include the `<segment>` element inside `<start>`. Place it after `<schedule>` (if present) and before `<triggerType>`. If no segment was selected, omit the `<segment>` element entirely. Example with all three configured:

```xml
<start>
    <locationX>0</locationX>
    <locationY>0</locationY>
    <connector>
        <targetReference>FIRST_STEP_API_NAME</targetReference>
    </connector>
    <doesRequireRecordChangedToMeetCriteria>false</doesRequireRecordChangedToMeetCriteria>
    <object>UnifiedssotIndividual1__dlm</object>
    <schedule>
        <frequency>Once</frequency>
        <startDate>2026-04-15</startDate>
        <startTime>12:00:00.000Z</startTime>
    </schedule>
    <segment>1sgHx0000005o2bIAA</segment>
    <triggerType>Segment</triggerType>
</start>
```

##### Element Templates

Use these exact XML patterns for each element type. Replace placeholder values in CAPS.

**Send Email (Placeholder — option c):**

Use this template when no email content is configured:

```xml
<actionCalls>
    <name>STEP_API_NAME</name>
    <label>STEP_LABEL</label>
    <locationX>0</locationX>
    <locationY>0</locationY>
    <actionName>sendEmailMessage</actionName>
    <actionType>sendEmailMessage</actionType>
    <connector>
        <targetReference>NEXT_STEP_API_NAME</targetReference>
    </connector>
    <flowTransactionModel>CurrentTransaction</flowTransactionModel>
    <inputParameters>
        <name>clickTracking</name>
        <value>
            <booleanValue>true</booleanValue>
        </value>
    </inputParameters>
    <inputParameters>
        <name>openTracking</name>
        <value>
            <booleanValue>true</booleanValue>
        </value>
    </inputParameters>
    <nameSegment>sendEmailMessage</nameSegment>
    <storeOutputAutomatically>true</storeOutputAutomatically>
</actionCalls>
```

**Send Email (Configured — options a/b):**

Use this template when email content, sender, and subscription IDs have been resolved in Steps 1b-1d:

```xml
<actionCalls>
    <name>STEP_API_NAME</name>
    <label>STEP_LABEL</label>
    <locationX>0</locationX>
    <locationY>0</locationY>
    <actionName>sendEmailMessage</actionName>
    <actionType>sendEmailMessage</actionType>
    <connector>
        <targetReference>NEXT_STEP_API_NAME</targetReference>
    </connector>
    <flowTransactionModel>CurrentTransaction</flowTransactionModel>
    <inputParameters>
        <name>contentId</name>
        <value>
            <stringValue>CONTENT_ID</stringValue>
        </value>
    </inputParameters>
    <inputParameters>
        <name>isTemplate</name>
        <value>
            <booleanValue>false</booleanValue>
        </value>
    </inputParameters>
    <inputParameters>
        <name>senderId</name>
        <value>
            <stringValue>SENDER_ID</stringValue>
        </value>
    </inputParameters>
    <inputParameters>
        <name>clickTracking</name>
        <value>
            <booleanValue>true</booleanValue>
        </value>
    </inputParameters>
    <inputParameters>
        <name>openTracking</name>
        <value>
            <booleanValue>true</booleanValue>
        </value>
    </inputParameters>
    <inputParameters>
        <name>communicationSubscriptionId</name>
        <value>
            <stringValue>COMM_SUBSCRIPTION_ID</stringValue>
        </value>
    </inputParameters>
    <inputParameters>
        <name>commSubscriptionChannelTypeId</name>
        <value>
            <stringValue>COMM_SUBSCRIPTION_CHANNEL_TYPE_ID</stringValue>
        </value>
    </inputParameters>
    <nameSegment>sendEmailMessage</nameSegment>
    <offset>0</offset>
    <storeOutputAutomatically>true</storeOutputAutomatically>
</actionCalls>
```

Notes:
- Always include `clickTracking` and `openTracking` set to true.
- Always include `storeOutputAutomatically` so downstream decisions can reference engagement data (e.g., `STEP_API_NAME.clickCount`).
- Omit the `<connector>` block if this is a terminal step (end of a path).
- **CONTENT_ID** uses the format `marketing--Default_Content_Workspace_1.sfdc_cms__email--<ContentKey>` where `<ContentKey>` is the CMS content key from Phase 1b.
- **SENDER_ID** is the `Id` of the OrgWideEmailAddress record for "no reply" (resolved in Step 1b).
- **COMM_SUBSCRIPTION_ID** is the `Id` of the CommunicationSubscription record for "Marketing" (resolved in Step 1b).
- **COMM_SUBSCRIPTION_CHANNEL_TYPE_ID** is the `Id` of the CommSubscriptionChannelType record linked to the Marketing subscription (resolved in Step 1b).
- **isTemplate** is always `false` (the content is a complete email, not a template).
- When using the placeholder template, email content, From address, and subscription settings are configured in Flow Builder after deployment.

**Wait (Duration):**

```xml
<waits>
    <name>STEP_API_NAME</name>
    <elementSubtype>WaitDuration</elementSubtype>
    <label>STEP_LABEL</label>
    <locationX>0</locationX>
    <locationY>0</locationY>
    <defaultConnectorLabel>Default Path</defaultConnectorLabel>
    <waitEvents>
        <conditionLogic>and</conditionLogic>
        <connector>
            <targetReference>NEXT_STEP_API_NAME</targetReference>
        </connector>
        <label>WAIT_EVENT_LABEL</label>
        <offset>DURATION_NUMBER</offset>
        <offsetUnit>UNIT</offsetUnit>
    </waitEvents>
</waits>
```

Notes:
- `offsetUnit` must be one of: `Hours`, `Days`, `Weeks`
- Use `WaitDuration` subtype only (not `WaitAttribute` — it is NOT supported in Journey flows)
- The `WAIT_EVENT_LABEL` can be a simple identifier like `el_0`, `wait_event_1`, etc.

**Wait (Until Event — engagement-based branching):**

This is the preferred step type for branching based on email engagement (opens, clicks, replies). It monitors a prior email action for a specific engagement event and includes a timeout fallback. **Always use this instead of Decision for engagement-based branching.**

Choose the appropriate variant based on the engagement type:

**Variant A — Wait for Email Open:**

```xml
<waits>
    <name>STEP_API_NAME</name>
    <elementSubtype>WaitUntilEvent</elementSubtype>
    <label>STEP_LABEL</label>
    <locationX>0</locationX>
    <locationY>0</locationY>
    <defaultConnectorLabel>Default Path</defaultConnectorLabel>
    <waitEvents>
        <name>Event_Occurs_STEP_API_NAME</name>
        <automationEventName>default__trgrOnEmailOpenEngagement</automationEventName>
        <automationEventType>trgrOnEmailOpenEngagement</automationEventType>
        <conditionLogic>and</conditionLogic>
        <connector>
            <targetReference>OPENED_PATH_STEP</targetReference>
        </connector>
        <inputParameters>
            <name>associatedContent</name>
            <value>
                <elementReference>EMAIL_STEP_API_NAME</elementReference>
            </value>
        </inputParameters>
        <label>Event_Occurs_STEP_API_NAME</label>
        <recordTriggerType>Create</recordTriggerType>
    </waitEvents>
    <waitEvents>
        <name>Timeout_STEP_API_NAME</name>
        <conditionLogic>and</conditionLogic>
        <connector>
            <targetReference>TIMEOUT_PATH_STEP</targetReference>
        </connector>
        <label>Timeout_STEP_API_NAME</label>
        <offset>TIMEOUT_DURATION</offset>
        <offsetUnit>TIMEOUT_UNIT</offsetUnit>
    </waitEvents>
</waits>
```

**Variant B — Wait for Email Link Click:**

```xml
<waits>
    <name>STEP_API_NAME</name>
    <elementSubtype>WaitUntilEvent</elementSubtype>
    <label>STEP_LABEL</label>
    <locationX>0</locationX>
    <locationY>0</locationY>
    <defaultConnectorLabel>Default Path</defaultConnectorLabel>
    <waitEvents>
        <name>Event_Occurs_STEP_API_NAME</name>
        <automationEventName>default__trgrOnEmailLinkClickEngagement</automationEventName>
        <automationEventType>trgrOnEmailLinkClickEngagement</automationEventType>
        <conditionLogic>and</conditionLogic>
        <connector>
            <targetReference>CLICKED_PATH_STEP</targetReference>
        </connector>
        <inputParameters>
            <name>associatedContent</name>
            <value>
                <elementReference>EMAIL_STEP_API_NAME</elementReference>
            </value>
        </inputParameters>
        <inputParameters>
            <name>specificLink</name>
            <value>
                <stringValue>ANY</stringValue>
            </value>
        </inputParameters>
        <label>Event_Occurs_STEP_API_NAME</label>
        <recordTriggerType>Create</recordTriggerType>
    </waitEvents>
    <waitEvents>
        <name>Timeout_STEP_API_NAME</name>
        <conditionLogic>and</conditionLogic>
        <connector>
            <targetReference>TIMEOUT_PATH_STEP</targetReference>
        </connector>
        <label>Timeout_STEP_API_NAME</label>
        <offset>TIMEOUT_DURATION</offset>
        <offsetUnit>TIMEOUT_UNIT</offsetUnit>
    </waitEvents>
</waits>
```

Notes:
- **Supported engagement event types:**
  - Email Open: `automationEventName`: `default__trgrOnEmailOpenEngagement`, `automationEventType`: `trgrOnEmailOpenEngagement`
  - Email Link Click: `automationEventName`: `default__trgrOnEmailLinkClickEngagement`, `automationEventType`: `trgrOnEmailLinkClickEngagement`
  - Email Reply: `automationEventName`: `default__trgrOnEmailResponseEngagement`, `automationEventType`: `trgrOnEmailResponseEngagement`
- **`associatedContent`** — The `elementReference` must match the `<name>` of the prior email `actionCalls` element whose engagement you're monitoring. This tells the flow which email to watch.
- **`specificLink`** — Only include this `inputParameter` for **click** events. Set to `ANY` to match any link in the email, or a specific URL to match a single link. Omit entirely for open and reply events.
- **Timeout behavior** — The timeout `waitEvent` fires if the engagement event doesn't occur within the offset period. The `offset` and `offsetUnit` control how long to wait (e.g., 1 Day, 2 Hours). Omit the timeout's `<connector>` if you want the timeout to be a dead end (flow exit).
- **When a user describes checking if someone opened, clicked, or engaged with an email — always use Wait (Until Event), not Decision.**

**Decision (Path Split based on Data Cloud attributes):**

**Important:** Do not use Decision for engagement-based branching (e.g., opened vs. didn't open an email). Use **Wait (Until Event)** instead — it natively monitors engagement events with a timeout fallback. Decision is best suited for branching based on Data Cloud data graph attributes (e.g., record field values, account tier, segment membership).

When a Decision split is needed, query the Data Cloud data graph to discover available attributes for the flow's entry object (`UnifiedssotIndividual1__dlm`). Use those attributes in the `<conditions>` `<leftValueReference>` fields to ensure you reference valid, queryable fields. You can query available fields with:

```bash
sf data query \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com" \
  --query "SELECT QualifiedApiName, Label FROM FieldDefinition WHERE EntityDefinition.QualifiedApiName = 'UnifiedssotIndividual1__dlm'" \
  --result-format json
```

```xml
<decisions>
    <name>STEP_API_NAME</name>
    <label>STEP_LABEL</label>
    <locationX>0</locationX>
    <locationY>0</locationY>
    <defaultConnector>
        <targetReference>DEFAULT_PATH_STEP</targetReference>
    </defaultConnector>
    <defaultConnectorLabel>DEFAULT_PATH_LABEL</defaultConnectorLabel>
    <rules>
        <name>RULE_API_NAME</name>
        <conditionLogic>and</conditionLogic>
        <conditions>
            <leftValueReference>DATA_CLOUD_FIELD_REFERENCE</leftValueReference>
            <operator>OPERATOR</operator>
            <rightValue>
                <stringValue>MATCH_VALUE</stringValue>
            </rightValue>
        </conditions>
        <connector>
            <targetReference>RULE_MATCH_STEP</targetReference>
        </connector>
        <label>RULE_LABEL</label>
    </rules>
</decisions>
```

Notes:
- **Do not use Decision for engagement-based branching.** If the user wants to check if someone opened or clicked an email, use Wait (Until Event) instead.
- Decision conditions should reference Data Cloud data graph attributes (e.g., `$Record.fieldName`, record relationships).
- Add multiple `<rules>` blocks for multi-way splits. The `<defaultConnector>` is the fallback ("else") path.
- Available operators: `EqualTo`, `NotEqualTo`, `GreaterThan`, `GreaterThanOrEqualTo`, `LessThan`, `LessThanOrEqualTo`, `Contains`, `StartsWith`, `EndsWith`
- For value types in `<rightValue>`, use `<stringValue>`, `<numberValue>`, `<booleanValue>`, or `<elementReference>` as appropriate.

**Experiment (A/B Test):**

```xml
<experiments>
    <name>STEP_API_NAME</name>
    <label>STEP_LABEL</label>
    <locationX>0</locationX>
    <locationY>0</locationY>
    <duration>EXPERIMENT_DURATION_NUMBER</duration>
    <durationUnit>DURATION_UNIT</durationUnit>
    <fallbackMode>BestPerformer</fallbackMode>
    <paths>
        <name>Path_A</name>
        <connector>
            <targetReference>PATH_A_FIRST_STEP</targetReference>
        </connector>
        <label>Path A</label>
        <percentage>50</percentage>
    </paths>
    <paths>
        <name>Path_B</name>
        <connector>
            <targetReference>PATH_B_FIRST_STEP</targetReference>
        </connector>
        <label>Path B</label>
        <percentage>50</percentage>
    </paths>
    <primaryMetric>Flow_Email_Click_Rate</primaryMetric>
    <testGroupPercentage>20</testGroupPercentage>
    <type>Automatic</type>
</experiments>
```

Notes:
- `durationUnit`: `Hours`, `Days`, `Weeks`
- `primaryMetric` options: `Flow_Email_Click_Rate`, `Flow_Email_Open_Rate`
- `fallbackMode`: `BestPerformer` (automatically picks the winner after the test period)
- `testGroupPercentage`: percentage of audience used for testing (e.g., 20 means 80% get the winner)
- Path percentages must add up to 100
- You can have more than 2 paths

**Update CRM Record:**

```xml
<recordUpdates>
    <name>STEP_API_NAME</name>
    <label>STEP_LABEL</label>
    <locationX>0</locationX>
    <locationY>0</locationY>
    <connector>
        <targetReference>NEXT_STEP_API_NAME</targetReference>
    </connector>
    <filterLogic>and</filterLogic>
    <filters>
        <field>Id</field>
        <operator>EqualTo</operator>
        <value>
            <elementReference>RECORD_REFERENCE</elementReference>
        </value>
    </filters>
    <inputAssignments>
        <field>FIELD_API_NAME</field>
        <value>
            <stringValue>NEW_VALUE</stringValue>
        </value>
    </inputAssignments>
    <object>SOBJECT_NAME</object>
</recordUpdates>
```

Notes:
- Common objects: `Lead`, `Contact`, `CampaignMember`, `Account`
- Omit the `<connector>` block if this is a terminal step.
- For value types, use `<stringValue>`, `<numberValue>`, `<booleanValue>`, or `<elementReference>` as appropriate.

**Exit Rule:**

```xml
<exitRules>
    <name>EXIT_RULE_API_NAME</name>
    <conditions>
        <aggregationOperator>Count</aggregationOperator>
        <conditionLogic>and</conditionLogic>
        <conditionType>Container</conditionType>
        <conditions>
            <leftValueReference>FIELD_REFERENCE</leftValueReference>
            <operator>EqualTo</operator>
            <rightValue>
                <stringValue>MATCH_VALUE</stringValue>
            </rightValue>
        </conditions>
        <leftValueReference>RELATED_OBJECT_PATH</leftValueReference>
        <operator>GreaterThanOrEqualTo</operator>
        <rightValue>
            <numberValue>1.0</numberValue>
        </rightValue>
    </conditions>
    <label>EXIT_RULE_LABEL</label>
    <logicalOperator>and</logicalOperator>
    <ruleOrder>1</ruleOrder>
</exitRules>
```

Notes:
- Exit rules check Data Cloud relationships. A common pattern is to exit when a CampaignMember status is "Responded".
- The `RELATED_OBJECT_PATH` uses the Data Cloud path like `$Record.UnifiedLinkssotIndividual1__dlm.ssot__Individual__dlm.ssot__CampaignMember__dlm`.
- Exit rules are optional. Only include them if the user's flow description implies an exit condition.

---

#### Step 3 — Write the Flow XML File

Write the generated XML to:
```
sfdc-campaign-flows/force-app/main/default/flows/FLOW_API_NAME.flow-meta.xml
```

Use the Write tool. Make sure the API name matches the `<label>` converted to a valid Salesforce API name (alphanumeric and underscores only, no leading numbers).

---

#### Step 4 — Deploy

Deploy the flow from inside the SFDX project directory:

```bash
cd /Users/epetersen/claudecodeprojects/april10project/sfdc-campaign-flows && sf project deploy start \
  --source-dir force-app/main/default/flows/FLOW_API_NAME.flow-meta.xml \
  --target-org "next-gen.demo-org@ng69f697ef3c5744398c9e86cf6d11e07e.com"
```

---

#### Step 5 — Report

Present a deployment summary. The report content varies based on the email content strategy chosen in Phase 1b:

**If emails were configured (options a or b, "before"):**

> **Journey Flow deployed successfully!**
>
> - **Flow:** `<Flow Label>` (API Name: `<API_NAME>`)
> - **Status:** Draft
> - **Steps:** _list count of each step type (e.g., 3 emails, 2 waits, 1 decision)_
> - **Campaign:** `<Campaign Name>` (configure linkage in Flow Builder) _or "None specified"_
> - **Segment:** `<Segment Name>` (Id: `<Segment Id>`) _or "None — configure in Flow Builder"_
> - **Sender:** "no reply" (Id: `<Sender Id>`)
> - **Subscription:** Marketing (Id: `<Subscription Id>`)
>
> **Email Content Assignments:**
>
> | Step | Email Title | Content Key |
> |------|-----------|-------------|
> | _step label_ | _email title_ | _content key_ |
> | ... | ... | ... |
>
> **Next steps in Flow Builder:**
> - _If no segment:_ Select the entry segment
> - Review email content assignments
> - Activate when ready

**If emails will be created after (option b, "after"):**

> **Journey Flow deployed successfully!**
>
> - **Flow:** `<Flow Label>` (API Name: `<API_NAME>`)
> - **Status:** Draft (or InvalidDraft)
> - **Steps:** _list count of each step type_
> - **Campaign:** `<Campaign Name>` _or "None specified"_
> - **Segment:** `<Segment Name>` _or "None — configure in Flow Builder"_
>
> **Next steps:**
> - Create email content for each Send Email step using the /cms-content skill
> - Configure email content, From address, and subscription settings in Flow Builder
> - _If no segment:_ Select the entry segment
> - Activate when ready

**If placeholders were used (option c):**

> **Journey Flow deployed successfully!**
>
> - **Flow:** `<Flow Label>` (API Name: `<API_NAME>`)
> - **Status:** Draft
> - **Steps:** _list count of each step type_
> - **Campaign:** `<Campaign Name>` _or "None specified"_
>
> **Next steps in Flow Builder:**
> - Select the entry segment
> - Configure email content for each Send Email step
> - Set From address and subscription settings
> - _Any other step-specific notes_
> - Activate when ready

---

### Important Notes

- **Element ordering in XML:** Salesforce metadata API expects elements in alphabetical order by element type. The skeleton template above follows this order: `actionCalls`, `apiVersion`, `areMetricsLoggedToDataCloud`, `dataSpace`, `description`, `decisions`, `environments`, `exitRules`, `experiments`, `interviewLabel`, `label`, `processMetadataValues`, `processType`, `recordUpdates`, `start`, `status`, `variables`, `waits`.
- **Connector wiring is critical.** Every `<connector><targetReference>` must reference the exact `<name>` of another element in the flow. Double-check all references before generating the final XML.
- **All coordinates are 0.** Set `locationX` and `locationY` to `0` for all elements — Flow Builder auto-layouts on open.
- **Name uniqueness.** Every element `<name>` must be unique within the flow. Use descriptive snake_case names.
- **Deployment status depends on configuration completeness.** If email content, sender, and subscription are all configured (options a/b), the flow should deploy as `Draft`. If using placeholders (option c) or if any required parameter could not be resolved, the flow may deploy as `InvalidDraft` — this is expected. Report the status clearly.
- **Content ID format.** When embedding a CMS email content key into the flow XML, use the format: `marketing--Default_Content_Workspace_1.sfdc_cms__email--<ContentKey>`. The `<ContentKey>` is the value returned by `cms_content.py --list-content` or `--create`.
- **Sender and subscription are constant.** The "no reply" sender and "Marketing" communication subscription are org-level settings that apply to all email steps in the flow. Query them once in Step 1b and reuse the IDs across all email `actionCalls`.
- **If `$ARGUMENTS` is empty or too vague,** ask the user to describe their journey flow in more detail. At minimum, you need to know: what emails to send, what waits/timing to use, and whether there are any branches or experiments.
- Today's date is 2026-04-13 — use this for date calculations if needed.

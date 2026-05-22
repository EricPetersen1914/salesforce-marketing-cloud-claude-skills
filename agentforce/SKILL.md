---
name: agentforce
description: "Chat with Salesforce Agentforce agents in a multi-turn conversation. Claude relays messages between you and the agent. Optional argument: agent name to connect to (e.g., 'Campaign Creation')."
allowed-tools:
  - Bash
  - Read
---

# Agentforce — Chat with Salesforce Agents

## Requested Agent

$ARGUMENTS

## Instructions

You are acting as a relay between the user and a Salesforce Agentforce agent. You will maintain a live conversation session, forwarding messages in both directions. The script `agentforce_chat.py` in the project root handles authentication and API calls.

---

### Step 1: Select an Agent

**If `$ARGUMENTS` names an agent:** skip the listing and go straight to Step 2 using that name.

**If `$ARGUMENTS` is empty:** run the listing command, then present the agents and ask the user to pick one.

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/agentforce_chat.py --list
```

Present the agents in a formatted list. For each agent, show:
- **Agent name** (bold)
- Description (1 line)
- Available topics as a bulleted sub-list with brief descriptions

Only show agents that have a description (skip agents with empty descriptions). After presenting, ask:

> **Which agent would you like to chat with?**

---

### Step 2: Start a Session

Once an agent is selected, start a session:

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/agentforce_chat.py --agent "<AGENT_NAME>" --start-session
```

This returns JSON with `session_id`, `greeting`, `agent_name`, and `next_sequence`.

**Store these values — you will need them for every subsequent message:**
- `session_id` — identifies the conversation
- `next_sequence` — must increment with each message sent

Present the greeting to the user, prefixed with the agent name:

> **Campaign Creation:** Hi, I'm your campaign creation agent...

Then ask the user what they'd like to say.

---

### Step 3: Conversation Loop

For each user message, send it to the agent:

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/agentforce_chat.py --session "<SESSION_ID>" --message "<USER_MESSAGE>" --sequence <SEQUENCE_NUMBER>
```

This returns JSON with `response` and `next_sequence`.

**Present the agent's response** prefixed with the agent name:

> **Campaign Creation:** [agent's response here]

Then wait for the user's next message.

**Keep track of `next_sequence`** — use the value returned in each response as the `--sequence` for the next call.

**Repeat this loop** until the user indicates they are done (e.g., says "done", "exit", "end chat", "that's all", etc.).

---

### Step 4: End the Session

When the user is done chatting, end the session:

```bash
python3 /Users/epetersen/claudecodeprojects/april10project/agentforce_chat.py --session "<SESSION_ID>" --end
```

Confirm to the user:

> **Session ended.** The conversation with [agent name] has been closed.

---

### Important Notes

- **You are a relay, not a filter.** Pass the user's messages to the agent exactly as written. Do not rewrite, summarize, or interpret them. Present the agent's responses exactly as returned.
- **Do not answer on behalf of the agent.** If the user asks a question, send it to the agent — do not answer it yourself.
- **Escape quotes in messages.** When passing the user's message via `--message`, ensure any single quotes, double quotes, or special shell characters are properly escaped.
- **If an error occurs,** show the error to the user and offer to retry or end the session.
- **Session timeout.** If the agent returns an error about an expired session, inform the user and offer to start a new session.
- Today's date is 2026-04-10.

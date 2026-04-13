# Mage — AI Intake Agent for Magellan Immigration Consulting

Mage is a Telegram-based AI intake agent built for [Magellan Immigration Consulting](https://www.magellanimmigration.com) in Vancouver, BC. It handles the full client intake conversation — from first message to qualified lead brief — without any human involvement until the handoff.

Built with n8n and Claude (Anthropic).

---

## What it does

A prospective client messages Magellan on Telegram. Mage handles the conversation end-to-end:

1. Greets the client by name and establishes why they're reaching out
2. Runs a structured discovery across immigration pathways — Express Entry, spousal sponsorship, work permits, study permits, visitor visas, and more
3. Assesses fit and delivers a clear, honest qualification — no generic responses, no promises
4. Sends the client a booking link for a paid consultation with the firm's RCIC
5. Fires a one-time alert to the consultant with a structured lead brief
6. Handles all post-handoff follow-up without re-triggering the alert

The consultant receives a ready-to-act brief. The client gets a responsive, professional experience at any hour.

---

## Architecture

| Layer | Detail |
|---|---|
| Channel | Telegram (private chat + supergroup support) |
| Orchestration | n8n |
| AI model | Claude (Anthropic API) — dynamic model selection |
| Memory | Workflow static data (per-user conversation history, last 20 turns) |
| Output format | Structured XML — parsed with regex for reliable field extraction |
| Knowledge base | Magellan services, 2026 IRCC policy facts, consultation details |

---

## Node pipeline

```
Telegram Trigger
    → Input Processor
    → Prompt Builder
    → Mage AI Agent (Claude)
    → Output Parser
    → Routing — Handoff?
        → [No]  → Send Reply to Client
        → [Yes] → Send Reply (Handoff) + Alert Builder → Alert DM → Update DB
```

### Input Processor
Extracts user data from the Telegram message (`chatId`, `userId`, `firstName`, `username`, `text`), loads the user's conversation history from static workflow memory, and selects the Claude model based on current conversation state.

**Dynamic model selection:**
- `claude-haiku` → Greeting and Discovery states (speed, low cost)
- `claude-sonnet` → Qualification, Handoff, and Escalation states (reasoning quality)

### Prompt Builder
Assembles the full prompt: system instructions + trimmed conversation history (last 20 turns) + current user message. Injects the client's first name into the system prompt for personalised greetings.

### Mage AI Agent (Claude)
Runs the conversation using a 4-state machine defined in the system prompt. Claude decides autonomously when to advance states — no explicit triggers required.

**States:**
- `GREETING` — warm welcome, one open question
- `DISCOVERY` — structured data collection across pathway-specific field sets
- `QUALIFICATION` — honest fit assessment + booking close
- `HANDOFF` — brief generated, alert fired, conversation closed cleanly

**Escalation triggers (AI-judged):** prior removal orders, criminal record, multiple refusals, refugee claims, client requesting the consultant directly, 3+ unresolved exchanges

### Output Parser
Extracts structured fields from Claude's XML output: `reply`, `escalate`, `escalationReason`, `intent`, `briefData`. Saves turn history to memory. Manages the **one-time handoff gate** — once `escalate: true` fires for a user, the `handoffAlertSent` flag is set and the alert never re-fires for that session, even if Claude sets `escalate: true` again.

### Alert Builder
Formats the consultant alert with client name, Telegram contact, intent state, full handoff brief, and booking link. Sent as an HTML-formatted Telegram DM to the decision maker.

---

## System prompt design

The system prompt encodes:

- **Personality frame** — warm, plain English, max 3 short paragraphs per response, no bullet points in client-facing replies
- **State machine rules** — entry/exit conditions, field requirements, and output format per state
- **Client psychology model** — 5 register types (Exploratory, Goal-oriented, Anxious, Overwhelmed, Frustrated) with specific handling instructions per type
- **Knowledge base** — confirmed active firm services, 2026 IRCC policy facts, consultation format and fee, booking URL
- **Guardrails** — no eligibility confirmation, no fixed timelines, no non-Canadian immigration advice, no invented services
- **Proactive value rules** — flags PGWP field-of-study rules, LMIA CRS point changes, PGP freeze, refusal track record when contextually relevant

---

## Output format (Claude → workflow)

Every Claude response uses this structure — no text outside the tags:

```xml
<reply>Client-facing message</reply>
<escalate>false</escalate>
<escalationReason></escalationReason>
<intent>discovery</intent>
<briefData></briefData>
```

When escalating, `briefData` carries a structured JSON object:

```json
{
  "pathway": "",
  "citizenship": "",
  "summary": "",
  "complexity_flags": "",
  "assessment_given": ""
}
```

---

## Stack

- [n8n](https://n8n.io) — workflow orchestration
- [Anthropic Claude API](https://anthropic.com) — `claude-haiku-4-5` / `claude-sonnet-4-5`
- Telegram Bot API — client channel
- n8n Workflow Static Data — conversation memory (swap for Supabase/Postgres for production scale)

---

## Notes

- Credentials (Telegram bot token, Anthropic API key) are not included. Replace the placeholder `webhookId` and credential references in the JSON before importing.
- Memory is scoped to the n8n instance. For multi-instance or production deployments, replace static data with a persistent database layer.
- Built for Magellan Immigration Consulting. Adapt the knowledge base, services list, and booking URL for other clients.

---
name: smartlead-autoreply
description: Auto-generate intelligent replies to SmartLead campaign emails using knowledge bases and web research. Use when setting up auto-replies for SmartLead campaigns, handling campaign responses, or automating email reply workflows.
argument-hint: [campaign-id or webhook-payload]
disable-model-invocation: true
---

# SmartLead Auto-Reply

Automatically generate and send intelligent replies to incoming emails from SmartLead campaigns, using campaign-specific knowledge bases and web research.

## SmartLead API Reference

- **Base URL**: `https://server.smartlead.ai/api/v1`
- **Auth**: `?api_key={SMARTLEAD_API_KEY}` as query parameter
- **Rate limit**: 10 requests per 2 seconds

### Key Endpoints

| Action | Method | Endpoint |
|--------|--------|----------|
| Get message history | GET | `/campaigns/{campaign_id}/leads/{lead_id}/message-history` |
| Reply to thread | POST | `/campaigns/{campaign_id}/reply-email-thread?api_key={key}` |
| Get lead by email | GET | `/leads?email={email}&api_key={key}` |
| Get campaign leads | GET | `/campaigns/{campaign_id}/leads?api_key={key}` |

### Reply Endpoint Body
```json
{
  "email_stats_id": "unique id per lead per sequence per campaign (from message-history)",
  "email_body": "HTML reply content",
  "reply_message_id": "message_id to reply to (from message-history)"
}
```

## Webhook Payload (EMAIL_REPLY Event)

```json
{
  "event_type": "EMAIL_REPLY",
  "campaign_id": "...",
  "campaign_name": "...",
  "sequence_number": 1,
  "sl_email_lead_id": "...",
  "to_email": "original recipient",
  "from_email": "sender (prospect)",
  "subject": "...",
  "preview_text": "...",
  "message_id": "...",
  "time_replied": "ISO 8601",
  "leadCorrespondence": {
    "targetLeadEmail": "...",
    "replyReceivedFrom": "...",
    "repliedCompanyDomain": "SameCompany|DifferentCompany|Unknown"
  }
}
```

## Prerequisites

- `SMARTLEAD_API_KEY` — SmartLead API key
- `ANTHROPIC_API_KEY` — for generating replies with extended thinking
- Google OAuth configured for accessing the knowledge base sheet

## Inputs

This skill operates in two modes:

**Mode A — Process a single reply** (manual trigger):
- Campaign ID
- Lead email or lead ID
- The reply content to respond to

**Mode B — Set up webhook handler** (automated):
- Webhook URL to receive SmartLead EMAIL_REPLY events
- Knowledge base sheet URL

If arguments were provided: `$ARGUMENTS`

## Process

### Step 1: Parse Incoming Reply

**If webhook payload**: Extract from the payload:
- `campaign_id`, `campaign_name`
- `from_email` (the prospect who replied)
- `sl_email_lead_id` (lead ID)
- `subject`, `preview_text`
- `message_id`

**If manual trigger**: Use the provided campaign_id and lead email.

### Step 2: Get Full Conversation History

Retrieve the complete email thread using SmartLead API:

```python
import httpx

resp = httpx.get(
    f"https://server.smartlead.ai/api/v1/campaigns/{campaign_id}/leads/{lead_id}/message-history",
    params={"api_key": SMARTLEAD_API_KEY}
)
messages = resp.json()
```

Extract the full thread: who said what, in order. Identify:
- The latest reply content
- The `email_stats_id` needed for sending reply
- The `message_id` to reply to

### Step 3: Lookup Knowledge Base

Access the knowledge base Google Sheet (ID: `YOUR_GOOGLE_SHEET_ID`) to find the row where column "ID" matches the campaign ID.

```python
from google.oauth2.credentials import Credentials
from googleapiclient.discovery import build

creds = get_google_creds(token_data)
service = build("sheets", "v4", credentials=creds)

result = service.spreadsheets().values().get(
    spreadsheetId="YOUR_GOOGLE_SHEET_ID",
    range="Sheet1!A:D"
).execute()

rows = result.get("values", [])
headers = [h.lower() for h in rows[0]]
id_idx = headers.index("id")
kb_idx = headers.index("knowledge base")
examples_idx = headers.index("reply examples")

# Search for matching campaign ID
for row in rows[1:]:
    if len(row) > id_idx and row[id_idx] == campaign_id:
        knowledge_base = row[kb_idx] if len(row) > kb_idx else ""
        reply_examples = row[examples_idx] if len(row) > examples_idx else ""
        break
```

Extract:
- **Knowledge Base**: Campaign-specific context, talking points, service details
- **Reply Examples**: Example replies to match tone and style

**If no knowledge base entry exists for this campaign, SKIP — do not reply.**

### Step 4: Research the Prospect

Use web search to research the sender before replying:
- The sender's company/clinic/business
- Any products, tools, or locations mentioned in their reply
- Their LinkedIn or company website

Use findings to personalize the reply without explicitly mentioning you searched.

### Step 5: Generate Reply with Extended Thinking

Use Claude Opus with extended thinking to generate an intelligent reply:

```python
import anthropic

client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

prompt = f"""Write a sales email reply.

FROM: {sender_email}
MESSAGE: {incoming_email_text}

CONTEXT (your company/offering):
{knowledge_base_content}

TONE EXAMPLES:
{reply_examples}

CONVERSATION HISTORY:
{formatted_thread_history}

PROSPECT RESEARCH:
{web_research_findings}

RULES:
- Reply as {sending_account_email} (use first name to sign off: "{{YOUR_NAME}}" or "Bo")
- Match the lead's communication style. If they write casually, reply casually. If formal, be professional but still warm
- Be concise (3-8 sentences unless more needed), confident, friendly
- No em dashes (—), no over-explaining, no hype, no filler
- No corporate jargon (incentivize, comprehensive, ROI, streamline, engage)

REPLY CLASSIFICATION — Handle differently based on reply type:

1. INTERESTED (e.g. "yes", "tell me more", "sounds interesting", "try it"):
   - Respond with enthusiasm but stay casual
   - Include the Calendly link: https://{{YOUR_BOOKING_URL}}
   - Also offer 2 specific time slots (e.g. "Tuesday at 2pm CT or Thursday at 10am CT")
   - Flag this lead for demo site generation (output GENERATE_DEMO_SITE in metadata)
   - If a demo site URL is available ({demo_site_url}), include it with this framing:
     "I put together a quick preview of what your website could look like: {demo_site_url} — heads up, it's just a demo so not all buttons work and the info isn't final yet. Click the 'Talk to us' button to test the AI phone system live. Right now it's just a web demo, but when we build it for your business it runs on your actual phone number, calls your leads proactively, and plugs into your calendar and CRM."
   - IMPORTANT: Position the demo as a preview/mockup, NOT a finished product. One sentence on what it is now, one on what it becomes when built for real.

2. PRICING QUESTION (e.g. "how much", "what's the cost", "pricing"):
   - Do NOT give exact pricing upfront
   - Say something like: "depends on your call volume and setup, but most roofers pay around $X/month. Easiest to hop on a quick call so I can give you an exact number based on your situation"
   - Include Calendly link: https://{{YOUR_BOOKING_URL}}

3. SKEPTICAL / QUESTIONS (e.g. "how does it work", "is this real", "what's the catch"):
   - Answer their specific question directly using the knowledge base
   - Be transparent and honest
   - Offer a quick demo or call to show it live
   - Include Calendly link

4. NOT INTERESTED (e.g. "no thanks", "not interested", "we're good", "pass"):
   - Return SKIP — do NOT reply to these

5. UNSUBSCRIBE (e.g. "unsubscribe", "remove me", "stop emailing", "DO NOT EMAIL"):
   - Return SKIP

6. OUT OF OFFICE / AUTO-REPLY:
   - Return SKIP

7. WRONG PERSON / REFERRAL (e.g. "talk to John about this", "I'm not the right person"):
   - Thank them, ask for the right person's contact info if not provided
   - Keep it short and appreciative

CALENDLY LINK: https://{{YOUR_BOOKING_URL}}
Always include this when suggesting a call. Format: "Here's my calendar if you want to grab a time: https://{{YOUR_BOOKING_URL}}"

OUTPUT FORMAT:
- HTML with <br> for line breaks, <br><br> between paragraphs
- No <html>, <body>, or <p> wrapper tags
- Sign off with first name only

Return ONLY the single word SKIP if:
- They said "unsubscribe", "remove me", "DO NOT EMAIL"
- They said "not interested", "no thanks", "pass", "we're good"
- It's an out-of-office auto-reply
- The conversation is clearly finished (call booked, deal closed, logistics done)
- An additional email would be needless

Otherwise, write the reply now:"""

response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=16000,
    thinking={
        "type": "enabled",
        "budget_tokens": 10000
    },
    messages=[{"role": "user", "content": prompt}]
)

# Extract text from response
reply_text = ""
for block in response.content:
    if hasattr(block, "text"):
        reply_text = block.text
        break
```

**Tone & Style Rules:**
- Write as the email_account (first person: 'I', 'we')
- Concise, confident, friendly, non-corporate, outcome-focused
- No em dashes (—)
- No over-explaining, no hype, no filler phrases
- If this is a follow-up: be light but persistent, illustrate value propositions
- 3-8 sentences unless the thread requires more
- HTML with `<br>` for line breaks, `<br><br>` between paragraphs
- No `<html>`, `<body>`, `<p>` wrapper tags
- Sign off with first name from the sending account

### Step 6: Filter Empty Replies

Check if reply should be skipped:

```python
cleaned = reply_text.strip()

# Check if Claude decided to skip
if cleaned.upper() == "SKIP" or cleaned.upper().startswith("SKIP"):
    logger.info("Claude decided to SKIP")
    return {"status": "success", "skipped": True, "reason": "claude_skip"}

# Also skip if empty
if not cleaned:
    logger.info("Claude returned empty response")
    return {"status": "success", "skipped": True, "reason": "empty_reply"}
```

**When to Return Empty (no reply):**
- If they said "not interested", "no thanks", "pass", "we're good" — do NOT try to convince them
- If explicitly negative: "DO NOT EMAIL", "UNSUBSCRIBE", "remove me from list"
- If it's an out-of-office or auto-reply
- If no knowledge base found for this campaign
- If the conversation is clearly finished (call booked, deal closed, logistics done)
- If an additional email would be needless

**When to trigger demo site generation:**
- If the lead replied with interest (e.g. "yes", "show me", "interested")
- Include `GENERATE_DEMO_SITE` in the response metadata
- This triggers the `/generate-demo-site` skill to build a personalized demo website for the lead

If skipped, return `{status: "success", skipped: true}` and do NOT send.

### Step 7: Send Reply via SmartLead API

If the generated reply passed filtering, send it:

```python
import httpx
import time

# Rate limiting: SmartLead allows 10 req/2s
time.sleep(0.2)

resp = httpx.post(
    f"https://server.smartlead.ai/api/v1/campaigns/{campaign_id}/reply-email-thread",
    params={"api_key": SMARTLEAD_API_KEY},
    json={
        "email_stats_id": email_stats_id,  # from message history
        "email_body": reply_text,
        "reply_message_id": reply_message_id  # message_id of the email to reply to
    },
    timeout=30
)

if resp.status_code not in [200, 201]:
    logger.error(f"SmartLead reply error: {resp.status_code} - {resp.text}")
    return {"status": "error", "error": f"SmartLead API error: {resp.status_code}"}

logger.info(f"Reply sent to {lead_email}")
return {"status": "success", "reply_sent": True}
```

## Knowledge Base Sheet Structure

**Spreadsheet ID**: `YOUR_GOOGLE_SHEET_ID`

| ID | Campaign Name | Knowledge Base | Reply Examples |
|----|---------------|----------------|----------------|
| abc123 | Dental Outreach | [context about your service, value props, pricing, process, FAQs...] | [2-3 example replies showing tone and style...] |
| xyz789 | Roofing Campaign | [campaign-specific knowledge...] | [examples...] |

**Columns:**
- **ID**: Campaign identifier (must match SmartLead campaign_id)
- **Campaign Name**: Human-readable campaign name
- **Knowledge Base**: Detailed context about your offering, value propositions, pricing, process, common objections
- **Reply Examples**: 2-3 sample replies demonstrating the desired tone and style

## Webhook Setup (Automated Mode)

To automate this skill, set up a webhook receiver:

### Option A: Flask/FastAPI Webhook

```python
from flask import Flask, request, jsonify
import os
import json

app = Flask(__name__)

@app.route("/webhook/smartlead", methods=["POST"])
def smartlead_webhook():
    payload = request.json

    # Only process EMAIL_REPLY events
    if payload.get("event_type") != "EMAIL_REPLY":
        return jsonify({"status": "ignored"}), 200

    # Load Google OAuth token
    with open("config/token.json") as f:
        token_data = json.load(f)

    # Process the reply (Steps 1-7)
    result = process_smartlead_reply(payload, token_data)

    return jsonify(result), 200

if __name__ == "__main__":
    app.run(port=5000)
```

### Option B: Modal Webhook

```python
import modal

app = modal.App("smartlead-autoreply")

@app.function(
    secrets=[
        modal.Secret.from_name("smartlead-api-key"),
        modal.Secret.from_name("anthropic-api-key"),
        modal.Secret.from_name("google-oauth-token")
    ]
)
@modal.web_endpoint(method="POST")
def webhook(payload: dict):
    if payload.get("event_type") != "EMAIL_REPLY":
        return {"status": "ignored"}

    # Process the reply
    result = process_smartlead_reply(payload)
    return result
```

### Configure SmartLead Webhook

In SmartLead dashboard or via API:
1. Go to Settings > Webhooks
2. Add new webhook URL: `https://your-domain.com/webhook/smartlead`
3. Subscribe to `EMAIL_REPLY` event type
4. Save and test

## Error Handling

- **SmartLead API fails**: Log error, return error status, do NOT retry sending
- **Knowledge base lookup fails**: Skip this email (no KB = no reply)
- **AI generation fails**: Log error, do NOT send a partial reply
- **Rate limits**: SmartLead allows 10 req/2s — add 200ms delays between API calls
- **Empty reply**: Intentional skip, return `{status: "success", skipped: true}`
- **Missing email_stats_id**: Cannot reply without this ID from message history
- **Invalid reply_message_id**: Cannot thread reply properly

## Output

Return structured result:

```json
{
  "status": "success|error",
  "skipped": true/false,
  "reply_sent": true/false,
  "campaign_id": "...",
  "lead_email": "...",
  "reply_preview": "first 100 chars of reply...",
  "reason": "skip reason if applicable",
  "error": "error message if status=error"
}
```

**Success with reply sent:**
```json
{
  "status": "success",
  "skipped": false,
  "reply_sent": true,
  "campaign_id": "abc123",
  "lead_email": "prospect@example.com",
  "reply_preview": "Thanks for your interest! We specialize in...",
  "reply_length": 487
}
```

**Success but skipped:**
```json
{
  "status": "success",
  "skipped": true,
  "reply_sent": false,
  "reason": "no_knowledge_base",
  "campaign_id": "unknown-campaign"
}
```

**Error:**
```json
{
  "status": "error",
  "error": "SmartLead API error: 401",
  "campaign_id": "abc123",
  "lead_email": "prospect@example.com"
}
```

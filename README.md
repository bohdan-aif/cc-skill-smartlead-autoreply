# SmartLead Auto-Reply

> A Claude Code skill for auto-generating intelligent replies to SmartLead campaign emails

## What This Does

Automatically processes incoming email replies from SmartLead campaigns by retrieving conversation history, looking up a campaign-specific knowledge base from Google Sheets, researching the prospect via web search, and generating a contextual reply using Claude with extended thinking. Classifies replies (interested, pricing question, skeptical, not interested, unsubscribe, out-of-office) and handles each appropriately. Can run manually or via webhook automation.

## Installation

```bash
git clone https://github.com/{{your_name}}-aif/cc-skill-smartlead-autoreply.git ~/.claude/skills/smartlead-autoreply
```

Then invoke with `/smartlead-autoreply` in Claude Code.

## Prerequisites

- Python 3
- `pip install httpx anthropic google-auth-oauthlib google-api-python-client`
- Google OAuth configured for accessing knowledge base Google Sheet

## Required API Keys

| Variable | Purpose |
|----------|---------|
| `SMARTLEAD_API_KEY` | SmartLead API for reading threads and sending replies |
| `ANTHROPIC_API_KEY` | Claude for generating intelligent replies |

## Usage Examples

```bash
# Process a single reply manually
/smartlead-autoreply --campaign-id abc123 --lead-email prospect@example.com

# Set up webhook handler for automated processing
/smartlead-autoreply --setup-webhook

# Process a webhook payload
/smartlead-autoreply --webhook-payload '{"event_type": "EMAIL_REPLY", ...}'
```

## License

MIT

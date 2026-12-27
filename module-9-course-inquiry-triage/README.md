# Module 9: Course Inquiry Auto-Triage Bot (n8n + Claude)

**Status: Built step by step and tested, with failure logs kept.** This workflow runs locally; a hosted run is not yet done. Known open issues are listed in the Fixing note.

A webhook receives a course inquiry (name, phone, email, course interest, message). Claude classifies the inquiry, scores the lead, and routes it: hot, medium, low, support escalation, or spam. Each run is logged to a Google Sheet.

## What it does

1. The webhook receives the inquiry and checks the `X-Course-Token` header.
2. Phone numbers and emails are masked before the text goes to Claude.
3. Claude returns a JSON result: intent, lead score, language, summary, suggested reply, and whether a human is needed.
4. A code node validates that JSON and retries once if it fails.
5. A routing node sends the inquiry to the right branch and logs the run with token counts and estimated cost.

Thresholds and token prices are set in one `Triage Config` node.

## Known limits

- **Runs locally.** It is exposed through ngrok, so the URL changes when ngrok restarts.
- **Timeouts.** The webhook times out after 25 seconds. Slow Claude responses can fail.
- **Open test cases.** Some test cases are not yet passed or documented.
- **Not hosted.** No stable public endpoint exists, so it has not run unattended.

## Setup

1. In n8n, create a Header Auth credential for the webhook token.
2. Add Google Sheets, Slack, Gmail, and Anthropic credentials. Re-select them after import.
3. Set your sheet ID and Slack channel in the nodes.
4. Activate the workflow and copy the webhook URL it generates.

Webhook IDs, the n8n instance ID, and credential IDs are replaced with placeholders in this export.

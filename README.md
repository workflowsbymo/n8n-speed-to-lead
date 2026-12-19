# Speed to Lead: instant AI lead reply (n8n)

**Workflow 1 of 5** in a series where I build the five automations businesses actually pay for.

## The problem

A lead who gets a reply within 5 minutes is far more likely to convert than one who waits 30 minutes, yet many businesses take hours or days to answer. By then the prospect has already booked with a competitor. More ad spend doesn't fix this; responding faster does.

## What it does

A lead fills in a form. Within seconds:

1. **AI qualifies them** as Hot, Warm or Cold, based on service, budget and location, with a one-line reason.
2. **The lead gets a personal email**, written for them, with a booking link (Hot and Warm leads).
3. **The team gets an alert** with every detail and the AI's reason, so they can call while the lead is still interested. Hot leads are marked "call within 15 min".
4. **Every lead is logged** to Google Sheets with its score.

The demo business is a fictional dental clinic in Lagos, Bright Smile Dental.

```mermaid
flowchart LR
    A[Lead form] --> B[Clean lead]
    B --> C[AI qualifies<br/>Hot / Warm / Cold]
    C --> D[Parse result]
    D --> E[(Google Sheet log)]
    D --> F{Route by score}
    F -->|Hot| G[Reply + booking link] --> H[Team alert:<br/>call within 15 min]
    F -->|Warm| I[Reply + booking link] --> J[Team alert:<br/>follow up today]
    F -->|Cold| K[Polite reply]
```

## The example math

Say a clinic gets 100 leads a month from ads and closes 12%. If instant replies lift that to 25%, that's **13 extra patients a month for the same ad spend**. That is the number to show a business owner.

## Built with

- n8n Cloud (Form Trigger, Edit Fields, Basic LLM Chain, Code, Switch, Google Sheets, Gmail)
- OpenAI `gpt-4o-mini`, in JSON mode, with temperature 0.2
- Safety net: if the AI's answer can't be read, the lead defaults to Warm, so no lead is ever dropped

## Set it up

1. Create a Google Sheet with a tab named `Leads` and the headers from [`sheet-headers.csv`](sheet-headers.csv) in row 1.
2. In n8n, choose **Import from File** and select `workflow.json`.
3. Connect your OpenAI, Google Sheets and Gmail credentials.
4. Replace the placeholders: `PASTE_YOUR_SHEET_URL`, `YOUR_TEAM_EMAIL` (2 nodes) and `YOUR_BOOKING_LINK` (2 nodes).
5. Test with the cases below, then set the workflow to Active and share the form's production URL.

## Test cases

| Lead | Service | Budget | Location | Expected |
| --- | --- | --- | --- | --- |
| Ada Okafor: "Severe toothache since last night" | Pain or emergency | N50k - N200k | Lekki / Ajah | Hot: reply + urgent team alert |
| Tunde Bello: "Routine cleaning this month" | Check-up and cleaning | Under N50k | Ikeja | Warm: reply + team alert |
| Grace Eze: "How much are implants?" | Dental implants | Under N50k | Outside Lagos | Cold: polite reply, no alert |

## Results

<!-- TODO: fill in from the live test run -->
- Time from form submit to lead's inbox: _TBD_
- All three test leads were routed correctly: _TBD_

## Ideas for a next version

- An SMS or WhatsApp reply alongside the email, for markets where people reply faster on their phones
- Pass Warm leads into a follow-up sequence (workflow 3 in this series)

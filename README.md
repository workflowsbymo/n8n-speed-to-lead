# Speed to Lead: instant AI lead reply (n8n)

**Workflow 1 of 5** in a series where I build the five automations businesses actually pay for.

## The problem

A lead who gets a reply within 5 minutes is far more likely to convert than one who waits 30 minutes, yet many businesses take hours or days to answer. By then the prospect has already booked with a competitor. More ad spend doesn't fix this; responding faster does.

## What it does

A lead fills in a form. Within seconds:

1. **The lead is scored** Hot, Warm or Cold by fixed rules on service, budget and location, with a one-line reason. AI checks the message for spam and writes a personal opening line.
2. **The lead gets a personal email**, written for them, with a booking link (Hot and Warm leads).
3. **The team gets an alert** with every detail and the reason for the score, so they can call while the lead is still interested. Hot leads are marked "call within 15 min".
4. **Every lead is logged** to Google Sheets with its score.

The demo business is a fictional dental clinic in Lagos, Bright Smile Dental.

```mermaid
flowchart LR
    A[Lead form] --> B[Clean lead]
    B --> C[AI: spam check +<br/>personal opening]
    C --> D[Rules score<br/>Hot / Warm / Cold]
    D --> E[(Google Sheet log)]
    D --> F{Route by score}
    F -->|Hot| G[Reply + booking link] --> H[Team alert:<br/>call within 15 min]
    F -->|Warm| I[Reply + booking link] --> J[Team alert:<br/>follow up today]
    F -->|Cold| K[Polite reply]
```

## The example math

Say a clinic gets 100 leads a month from ads and closes 12%. If instant replies lift that to 25%, that's **13 extra patients a month for the same ad spend**. That is the number to show a business owner.

## Why the rules aren't in the AI prompt

The first version asked the AI to apply the budget rules. Even with "check-up: any budget is fine" written into the prompt, it scored a routine check-up as Cold twice. Fully specified business rules now run as plain code, which gives the same answer every time. The AI only does the language work: spotting spam and writing the reply.

## Built with

- n8n Cloud (Form Trigger, Edit Fields, Basic LLM Chain, Code, Switch, Google Sheets, Gmail)
- OpenAI `gpt-4o-mini`, in JSON mode, with temperature 0.2
- Safety net: if the AI's answer can't be read, the rules still score the lead and a standard opening line is used, so no lead is ever dropped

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

Tested live on n8n Cloud on 19 Dec 2026, through the production form URL:

| Lead | Scored | Reply in the lead's inbox | Team alert |
| --- | --- | --- | --- |
| Ada (toothache, Lekki) | Hot | about 8 s | Yes, 1 s after the reply |
| Tunde (check-up, Ikeja) | Warm | about 3 s | Yes |
| Grace (implants, outside Lagos) | Cold | about 5 s | None, by design |

- **Every lead got a personal reply in under 10 seconds.** The industry average quoted in the video is 47 hours.
- Earlier runs, where the AI applied the scoring rules, scored the Warm lead as Cold twice. Moving the rules into code fixed it (see above).

## Screenshots

![Workflow canvas](screenshots/1-workflow-canvas.png)

*The full workflow in n8n*

![Google Sheet with logged leads](screenshots/5-sheet-all-rows.png)

*Every lead logged with its score and reason*

![Hot lead reply](screenshots/3-hot-reply-email.png)

![Hot lead team alert](screenshots/4-hot-team-alert.png)

*Hot lead: personal reply in about 8 seconds, then an urgent team alert*

![Warm lead reply](screenshots/6-warm-reply-email.png)

![Warm lead team alert](screenshots/7-warm-team-alert.png)

*Warm lead: reply with booking link, team asked to follow up today*

## Ideas for a next version

- An SMS or WhatsApp reply alongside the email, for markets where people reply faster on their phones
- Pass Warm leads into a follow-up sequence (workflow 3 in this series)

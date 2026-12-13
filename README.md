# Tally to Google Sheets and Gmail confirmation (n8n)

An n8n workflow that takes a submission from a Tally form, appends it as a row in Google Sheets, and sends the submitter a styled HTML confirmation email through Gmail.

## How it works

The exported workflow is three nodes in a single line:

```text
Webhook (POST) ──▶ Google Sheets: Append row ──▶ Gmail: Send message
```

| # | Node name | Type | What it does |
| :-- | :--- | :--- | :--- |
| 1 | `Webhook` | `n8n-nodes-base.webhook` v2.2 | Receives the Tally submission as a `POST` on the path stored in the node's `path` / `webhookId`. |
| 2 | `Append row in sheet` | `n8n-nodes-base.googleSheets` v4.7 | Appends one row to the `Tally Leads` spreadsheet, tab `Sheet1` (`gid=0`). |
| 3 | `Send a message` | `n8n-nodes-base.gmail` v2.2 | Sends the HTML confirmation email to the address in the submission. |

There are no branches, no IF nodes and no error path: each node feeds the next one directly.

## Screenshots

### n8n editor canvas

The three nodes connected left to right, with one item passed along each connection.

<img src="./WhatsApp%20Image%202026-11-27%20at%2010.36.11%20PM.jpeg" alt="n8n editor canvas showing the Webhook, Append row in sheet and Send a message nodes" width="800" />

### Confirmation email as it arrives

<img src="./WhatsApp%20Image%202026-11-27%20at%2010.42.59%20PM.jpeg" alt="Gmail inbox showing the HTML confirmation email" width="800" />

### Tally form

Four questions, all required: Name, Email, Phone number, Message.

<img src="./WhatsApp%20Image%202026-11-27%20at%2010.56.15%20PM.jpeg" alt="Tally form with Name, Email, Phone number and Message fields" width="800" />

## Field mapping

The form's four questions are read **by position** from the Tally payload, not by name: the Sheets node uses `body.data.fields[0]` through `body.data.fields[3]`. The order of the questions in the form is therefore what decides the mapping.

| Tally question | Sheet column | Expression in the Sheets node |
| :--- | :--- | :--- |
| Name | `Name` | `{{ $json.body.data.fields[0].value }}` |
| Email | `Email` | `{{ $json.body.data.fields[1].value }}` |
| Phone number | `Phone ` | `{{ $json.body.data.fields[2].value }}` |
| Message | `Message` | `{{ $json.body.data.fields[3].value }}` |

Two details matter when you build the sheet:

- The third column is named `Phone ` **with a trailing space**, and the node's column key keeps that space. A column headed `Phone` without the space will not match.
- Because of that trailing space, the email body reaches the value with bracket notation, `{{ $json['Phone '] }}`. Dot notation (`$json.Phone`) would return nothing.

## Confirmation email

- **To:** `{{ $json.Email }}`, taken from the row the Sheets node returns.
- **Subject:** `Thank You for Contacting Us` and `Message Received`, separated by an em dash in the stored string.
- **Body:** HTML with inline CSS (a bordered card, a heading, a details block and a footer). The submitted values are injected as `{{ $json.Name }}`, `{{ $json.Email }}`, `{{ $json['Phone '] }}` and `{{ $json.Message }}`.

## Files in this repository

| File | Contents |
| :--- | :--- |
| `My-workflow-clean.json.txt` | The exported workflow. It is a JSON file with a `.txt` extension. |
| `WhatsApp Image 2026-11-27 at 10.36.11 PM.jpeg` | n8n editor canvas |
| `WhatsApp Image 2026-11-27 at 10.42.59 PM.jpeg` | The confirmation email in Gmail |
| `WhatsApp Image 2026-11-27 at 10.56.15 PM.jpeg` | The Tally form |

## Setup

1. **Import the workflow.** In n8n, open the workflow menu and choose **Import from File**, then select `My-workflow-clean.json.txt`. If your file picker filters for `.json`, rename the file to `.json` first or paste its contents into **Import from Clipboard**.
2. **Replace the placeholders.** The export keeps `WEBHOOK-ID-REMOVED` in the Webhook node's `path` and `webhookId`, and `SHEET-ID-REMOVED` in the Google Sheets node's document ID and cached URL. Point the Sheets node at your own spreadsheet and tab.
3. **Relink credentials.** Attach your own Google Sheets OAuth2 credential to `Append row in sheet` and your own Gmail OAuth2 credential to `Send a message`. The export contains no tokens or keys, only credential references that do not resolve in another n8n instance.
4. **Prepare the sheet.** Create a tab named `Sheet1` with a header row of `Name`, `Email`, `Phone ` (trailing space kept) and `Message`.
5. **Activate and connect Tally.** Activate the workflow, copy the **Production URL** from the Webhook node, and paste it in Tally under **Form → Integrations → Webhooks**.
6. **Test end to end.** Submit the form once and check that a row appears in the sheet and the confirmation email arrives at the address you entered.

## Behaviour and limits

- **No error handling and no retry.** Neither the Sheets node nor the Gmail node has `retryOnFail` or `continueOnFail` set, and the workflow has no error workflow attached, so a failure at either node ends the execution at that point.
- **Positional mapping.** Reordering the Tally questions, or adding one in the middle, writes values into the wrong columns until the node expressions are updated.
- **Every delivery appends.** The Sheets node has no matching column, so each webhook delivery adds a new row with no duplicate check.
- **One recipient.** The confirmation always goes to the address submitted in the form, which is the value in the `Email` field.

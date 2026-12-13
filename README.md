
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

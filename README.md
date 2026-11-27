# Tally to Google Sheets & Gmail Automation (n8n)

An automated **n8n** workflow that captures submissions from a **Tally** form via Webhook, appends the data as a new row in **Google Sheets**, and sends a dynamically styled **HTML** confirmation email through **Gmail**.

## Workflow Architecture

```text
[Tally Form Submission] ──▶ [n8n Webhook Node] ──▶ [Google Sheets: Append Row] ──▶ [Gmail: Send HTML Email]
```

<img src="./WhatsApp%20Image%202026-11-27%20at%2010.42.59%20PM.jpeg" alt="n8n Workflow" width="800" />

## Form & Data Fields

The Tally form collects four fields mapped directly to Google Sheets (`Name`, `Email`, `Phone`, `Message`) and dynamically injected into the HTML email body using n8n expressions (`{{ $json.Name }}`, `{{ $json.Email }}`, `{{ $json.Phone }}`, `{{ $json.Message }}`):

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `Name` | Text | Recipient name & sheet column A |
| `Email` | Email | Target address (`To` in Gmail) & sheet column B |
| `Phone` | Text/Phone | Contact number & sheet column C |
| `Message` | Text | User inquiry/message & sheet column D |

### Tally Form Preview
<img src="./WhatsApp%20Image%202026-11-27%20at%2010.56.15%20PM.jpeg" alt="Tally Form Preview" width="800" />

### HTML Email Output Preview
<img src="./WhatsApp%20Image%202026-11-27%20at%2010.36.11%20PM.jpeg" alt="HTML Email Output Preview" width="800" />

## Setup & Usage

1. **Import Workflow into n8n:**
   * Open n8n and import the exported workflow JSON file (`My workflow.json`) via **Import JSON**.
2. **Configure Credentials:**
   * Connect your **Google Sheets** account and select your target spreadsheet and sheet.
   * Connect your **Gmail** account in the **Send a message** node.
3. **Connect Tally Webhook:**
   * Copy the **Production Webhook URL** from the n8n Webhook node (ensure the workflow is **Published** / active).
   * Paste the URL into **Tally → Form → Integrations → Webhooks**.
4. **Test End-to-End:**
   * Submit a test entry through the public Tally form link and verify that a new row appears in Google Sheets and an HTML confirmation email is delivered.

## Security Note

* No API keys, OAuth tokens, or personal credentials are stored inside the exported workflow JSON file; credentials must be re-linked in your own n8n instance.

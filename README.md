# Tally to Google Sheets & Gmail Automation (n8n)

An automated **n8n** workflow that captures submissions from a **Tally** form via Webhook, appends the data as a new row in **Google Sheets**, and sends a dynamically styled **HTML** confirmation email through **Gmail**[cite: 2, 4, 5, 6, 12].

## Workflow Architecture

```text
[Tally Form Submission] ──▶ [n8n Webhook Node] ──▶ [Google Sheets: Append Row] ──▶ [Gmail: Send HTML Email]
```

## Form & Data Fields

The Tally form collects four fields mapped directly to Google Sheets (`Name`, `Email`, `Phone`, `Message`) and dynamically injected into the HTML email body using n8n expressions (`{{ $json.Name }}`, `{{ $json.Email }}`, `{{ $json.Phone }}`, `{{ $json.Message }}`)[cite: 2, 4, 5, 6, 9]:

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `Name` | Text | Recipient name & sheet column A[cite: 2, 3, 6] |
| `Email` | Email | Target address (`To` in Gmail) & sheet column B[cite: 2, 3, 6, 9] |
| `Phone` | Text/Phone | Contact number & sheet column C[cite: 2, 3, 6] |
| `Message` | Text | User inquiry/message & sheet column D[cite: 2, 3, 6] |

## Setup & Usage

1. **Import Workflow into n8n:**
   * Open n8n and import the exported workflow `.json` file (`Import JSON`)[cite: 15].
2. **Configure Credentials:**
   * Connect your **Google Sheets** account and select your target spreadsheet (`Tally Leads`) and sheet (`Sheet1`)[cite: 1, 2, 3].
   * Connect your **Gmail** account in the **Send a message** node[cite: 5].
3. **Connect Tally Webhook:**
   * Copy the **Production Webhook URL** from the n8n Webhook node (ensure the workflow is **Published** / active)[cite: 9, 12].
   * Paste the URL into **Tally → Form → Integrations → Webhooks**[cite: 4, 7].
4. **Test End-to-End:**
   * Submit a test entry through the public Tally form link and verify that a new row appears in Google Sheets and an HTML confirmation email is delivered[cite: 4, 6, 12].

## Security Note

* No API keys, OAuth tokens, or personal credentials are stored inside the exported workflow JSON file; credentials must be re-linked in your own n8n instance.

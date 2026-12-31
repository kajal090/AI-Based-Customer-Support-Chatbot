# AI-Based Customer Support Chatbot

An n8n workflow that receives customer queries through a webhook, uses an AI model to draft a response and classify the request, saves the ticket to Google Sheets, and routes urgent requests to human support.

## Workflow

Customer Query Webhook → Normalize Customer Query → AI Customer Support Assistant → Parse AI Response → Save Customer Support Ticket → Check Query Priority

- **Urgent:** Notify Human Support
- **Normal:** Send Customer Support Reply

## Tools Used

- n8n Cloud
- OpenAI GPT-4o-mini
- Google Sheets
- Gmail
- Postman (for webhook testing)

## Input Fields

- `customer_name`
- `customer_email`
- `customer_query`

## AI Output Fields

- `AI_response`
- `priority` (`Normal` or `Urgent`)
- `category` (`Billing`, `Technical`, `General`, or `Other`)

## Repository Files

- `workflow-sanitized.json` — sanitized workflow export for portfolio review.
- `screenshots/` — add screenshots of the workflow and successful test executions (with personal information hidden).

## Setup Notes

This is a portfolio/demo workflow, not a production deployment. Before running an imported copy:

1. Import the JSON into n8n.
2. Connect your own OpenAI, Google Sheets, and Gmail credentials.
3. Replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_SHEET_TAB_NAME`, and `YOUR_SUPPORT_EMAIL`.
4. Confirm the Google Sheet has these columns: `customer_name`, `customer_email`, `customer_query`, `AI_response`, `priority`, `category`.
5. Test both Normal and Urgent routes with sample data before using it.

Credentials and private execution data have intentionally been excluded from this public workflow file.

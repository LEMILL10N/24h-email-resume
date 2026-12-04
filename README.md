# 24h Email Resume

An n8n workflow that creates a daily summary of recent Gmail messages with Google Gemini, saves the summary to Google Docs, and sends a reminder email.

## Workflow

1. Runs every day at 21:00.
2. Retrieves emails from Gmail.
3. Builds a summarization prompt.
4. Summarizes the messages with Google Gemini.
5. Creates a Google Doc and writes the summary to it.
6. Sends a reminder email.

## Import into n8n

1. Open n8n and choose **Import from File**.
2. Select [`24h-email-resume.json`](./24h-email-resume.json).
3. Configure credentials for Gmail, Google Docs, and Google Gemini.
4. Review the recipient, document, and schedule settings before activating the workflow.

## Schedule

The workflow uses the cron expression `0 21 * * *`, which runs daily at 21:00 according to the n8n instance timezone.

## Notes

- Credentials are not included in this repository; configure them in n8n after import.
- Review the workflow's email filters and recipient addresses before enabling it in production.

# Email to Webhook

Give a support inbox an HTTP endpoint. echoValue creates a mailbox and sends a JSON POST with the sender, subject and message body for each incoming email.

## Receive inbound email as JSON

Replace the sample URL with your HTTPS endpoint. Leave format unset to receive the original email fields. This example disables attachment forwarding.

Set `ECHOVALUE_TOKEN` in your shell. Keep tokens and private webhook URLs out of shared code.

```sh
curl 'https://api.echovalue.dev/webhook' \
  -H "x-token: $ECHOVALUE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
  "webhookId": "support-inbox",
  "url": "https://example.com/hooks/support",
  "includeAttachments": false
}'
```

## Incoming JSON excerpt

```
{
  "externalMessageId": "<ticket-42@example.com>",
  "from": {
    "email": "sam@example.com"
  },
  "subject": "Ticket 42",
  "text": "My export is ready."
}
```

Send a sample to the email address in the API response. Inspect the POST and use externalMessageId to identify the message. Parsed email has a 1 MiB limit. With attachments disabled each message costs 2 credits.

[Setup guide](https://docs.echovalue.dev/guides/webhook-inbound-email/) · [Webhook API](https://www.echovalue.dev/webhook-api/) · [Dashboard](https://dash.echovalue.dev)

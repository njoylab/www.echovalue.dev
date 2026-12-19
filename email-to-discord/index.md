# Email to Discord

Forward release notes to a Discord channel. The webhook turns each subject into a bold heading and includes the sender and plain text.

## Post release emails to Discord

In the destination channel, open Edit Channel → Integrations → Webhooks. Create a webhook and paste its URL into the request.

Set `ECHOVALUE_TOKEN` in your shell. Keep tokens and private webhook URLs out of shared code.

```sh
curl 'https://api.echovalue.dev/webhook' \
  -H "x-token: $ECHOVALUE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
  "url": "https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN",
  "format": "discord",
  "includeAttachments": false
}'
```

## Discord message preview

```
Version 2.4 is live
From: Releases <releases@example.com>
The new export format is available.
```

Send a release email to the address returned by echoValue. Check the channel before enabling a forwarding rule. HTML styling is stripped, so include release links in the text.

[Setup guide](https://docs.echovalue.dev/webhook/formats/discord/) · [Webhook API](https://www.echovalue.dev/webhook-api/) · [Dashboard](https://dash.echovalue.dev)

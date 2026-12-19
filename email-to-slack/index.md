# Email to Slack

Route build failures from an email-only service into Slack. Each message includes the subject, sender and plain text body.

## Send email alerts to a Slack channel

Enable Incoming Webhooks in your Slack app. Authorize the destination channel and replace the example URL with the webhook Slack gives you.

Set `ECHOVALUE_TOKEN` in your shell. Keep tokens and private webhook URLs out of shared code.

```sh
curl 'https://api.echovalue.dev/webhook' \
  -H "x-token: $ECHOVALUE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
  "url": "https://hooks.slack.com/services/TEAM/CHANNEL/SECRET",
  "format": "slack",
  "includeAttachments": false
}'
```

## Slack message preview

```
Build #184 failed
From: CI <ci@example.com>
The checkout test timed out.
```

Forward one test email to the returned email address. Check the authorized channel for the subject and sender. For an HTML-only message, check that the plain text still makes sense.

[Setup guide](https://docs.echovalue.dev/webhook/formats/slack/) · [Webhook API](https://www.echovalue.dev/webhook-api/) · [Dashboard](https://dash.echovalue.dev)

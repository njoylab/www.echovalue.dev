# Cron to HTTP Request

Trigger a heartbeat endpoint from cron. Inspect the JSON body and compare the planned time with the time echoValue executed the request.

## Run an HTTP POST every 15 minutes

Use a test endpoint you control. To reuse a schedule from Crontab, replace the schedule field with the one from Copy schedule JSON. Runs must start within 30 days and stay at most 30 days apart.

Set `ECHOVALUE_TOKEN` in your shell. Keep tokens and private webhook URLs out of shared code.

```sh
curl 'https://api.echovalue.dev/webhook' \
  -H "x-token: $ECHOVALUE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
  "webhookId": "heartbeat",
  "url": "https://example.com/hooks/heartbeat",
  "schedule": {
    "cron": "*/15 * * * *",
    "timezone": "UTC"
  }
}'
```

## Scheduled POST excerpt

```
{
  "type": "scheduled_webhook_run",
  "webhookId": "heartbeat",
  "scheduledFor": "2026-12-21T12:15:00Z",
  "executedAt": "2026-12-21T12:15:01Z"
}
```

Read scheduledFor and executedAt in the incoming POST. In this example the difference is one second. A 15-minute schedule runs four times an hour at 2 credits per run. Disable your test schedule when finished.

[Setup guide](https://docs.echovalue.dev/guides/webhook-scheduled-jobs/) · [Webhook API](https://www.echovalue.dev/webhook-api/) · [Dashboard](https://dash.echovalue.dev)

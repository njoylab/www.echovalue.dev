# Scheduled Webhook

Start a weekday sync at 09:00 in Europe/Rome. Set a cron expression and time zone, then check the next run before the first POST.

## Schedule a recurring webhook

Replace the sync URL with your endpoint. Use a five-field cron expression and an IANA time zone. The first run must be within 30 days and no gap may exceed 30 days.

Set `ECHOVALUE_TOKEN` in your shell. Keep tokens and private webhook URLs out of shared code.

```sh
curl 'https://api.echovalue.dev/webhook' \
  -H "x-token: $ECHOVALUE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
  "webhookId": "weekday-sync",
  "url": "https://example.com/hooks/sync",
  "schedule": {
    "cron": "0 9 * * 1-5",
    "timezone": "Europe/Rome"
  }
}'
```

## Creation response excerpt

```
{
  "webhookId": "weekday-sync",
  "schedule": {
    "cron": "0 9 * * 1-5",
    "timezone": "Europe/Rome",
    "active": true,
    "nextRunAt": "2026-12-21T08:00:00.000Z"
  }
}
```

Check schedule.nextRunAt in the creation response. The example shows Monday at 09:00 in Rome during winter, or 08:00 UTC. Each execution costs 2 credits. A scheduled webhook sends JSON and cannot use an email format adapter.

[Setup guide](https://docs.echovalue.dev/guides/webhook-scheduled-jobs/) · [Webhook API](https://www.echovalue.dev/webhook-api/) · [Dashboard](https://dash.echovalue.dev)

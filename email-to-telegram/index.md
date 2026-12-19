# Email to Telegram

Turn monitoring emails into Telegram bot messages. Choose a chat with its ID and preview how the subject, sender and body will appear.

## Send email notifications to Telegram

Create a bot with @BotFather and start a conversation with it. Replace BOT_TOKEN after the bot prefix. Use the chat.id from getUpdates as the value of options.chat_id.

Set `ECHOVALUE_TOKEN` in your shell. Keep tokens and private webhook URLs out of shared code.

```sh
curl 'https://api.echovalue.dev/webhook' \
  -H "x-token: $ECHOVALUE_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{
  "url": "https://api.telegram.org/botBOT_TOKEN/sendMessage",
  "format": "telegram",
  "options": {
    "chat_id": "CHAT_ID"
  },
  "includeAttachments": false
}'
```

## Telegram message preview

```
Temperature warning
From: Sensors <alerts@example.com>
Storage room > 25 °C
```

Email the returned address. If the chat stays quiet, check the chat ID and whether the bot can post there. The Telegram adapter escapes HTML characters in the message.

[Setup guide](https://docs.echovalue.dev/webhook/formats/telegram/) · [Webhook API](https://www.echovalue.dev/webhook-api/) · [Dashboard](https://dash.echovalue.dev)

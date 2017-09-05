Here are described two basic ways to deploy your bot.

TODO: add examples for rails/non-rails apps.

## Receiving webhooks

Pros:
- Scalable.
- No need for separate process for bot.

Cons:
- Requires HTTPS on server.
  P.S. Telegram supports [self-signed](https://core.telegram.org/bots/self-signed) certificates.

## Poller

Pros:
- No need to setup HTTPS.

Cons:
- Not scalable: only one process can poll for updates at the moment.
- Requires separate process for bot.

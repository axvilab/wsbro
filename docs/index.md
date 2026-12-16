---
title: WSBro
summary: A WebSocket server for Laravel in one binary that speaks the Pusher protocol.
order: 1
---

# WSBro

A WebSocket server for Laravel broadcasting. It speaks the Pusher protocol, so Laravel, Laravel Echo and every Pusher SDK work with it as
they are.

```bash
docker run -d --name wsbro -p 6001:6001 \
  -e WSBRO_APP_ID=my-app \
  -e WSBRO_APP_KEY=my-key \
  -e WSBRO_APP_SECRET=my-secret \
  -e WSBRO_DASHBOARD_PASSWORD=change-me \
  ghcr.io/axvilab/wsbro
```

It is one program of 20 MB. There is no PHP process to keep alive, no Node.js and no database.

## What it does

- Takes the place of [Reverb or Pusher](start/laravel.md) by a change in `.env`.
- Serves [every kind of channel](guide/channels.md): public, private, presence, encrypted and cache.
- Sends [webhooks](guide/webhooks.md) in Pusher's format.
- Shows what goes on, live, on [a dashboard](guide/dashboard.md).
- Holds [many applications](reference/configuration.md#applications) on one server, each with its own limits.
- Grows to [several instances](guide/scaling.md) with Redis or NATS.

One instance held [100,000 connections in 3.3 GB of memory](reference/benchmarks.md).

## Begin here

[Run the server](start/installation.md), then [point Laravel at it](start/laravel.md).

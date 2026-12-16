---
title: Troubleshooting
summary: What to check when a WebSocket doesn't connect, a private channel is refused or an event never arrives.
order: 4
---

# Troubleshooting

Begin with the **Debug console** of the [dashboard](dashboard.md). It shows every connection, subscription, refused
authorization and event as it happens. If an event isn't there, it never left Laravel.

| Symptom | Likely cause |
|---|---|
| `connected`, but private channels fail with 403 | `routes/channels.php` returns false, or the user is not logged in |
| Private channel fails with "Invalid signature" | Laravel and WSBro use different app secrets |
| Browser cannot connect | `VITE_*_HOST`/`PORT` point to an address the browser cannot reach, or `WSBRO_ALLOWED_ORIGINS` blocks the site |
| Events from `php artisan serve` never arrive | `artisan serve` hides container environment variables; check `php artisan config:show broadcasting` |
| Events arrive late or not at all, and the console is empty | `ShouldBroadcast` events go through the queue and no worker runs |

## Events and the queue

Run `php artisan queue:work`, or use `ShouldBroadcastNow` for events that must go out at once.

## What the server says

Set `WSBRO_LOG_LEVEL=debug` to see each step in the log. Wrong settings stop the server when it starts, with a message that names
the variable.

The codes a client gets are in [the API](../reference/api.md#error-codes).

# olostep-skill

Olostep skill for AI coding agents — covers all Olostep API products including the monitors product.

## Products

- **Scrapes** — extract markdown/HTML/JSON from any URL
- **Batches** — scrape up to 100k URLs asynchronously
- **Crawls** — follow links from a starting URL
- **Maps** — discover all URLs on a site
- **Searches** — web search returning structured links
- **Answers** — AI answers grounded in live web data
- **Monitors** — schedule recurring page watches and get change alerts

## Monitors

`POST /v1/monitors` — create a monitor from a natural-language query.

Key fields: `query` (required), `frequency` (default "every hour", min 10 min), `source_policy.include_urls`, `notification.channels` (email/slack/sms), `webhook.url`.

Returns `status: provisioning` immediately, then `active` once the shadow agent is ready.

Other endpoints:
- `GET /v1/monitors` — list
- `GET /v1/monitors/{id}` — get with `last_run` and `total_count`
- `POST /v1/monitors/{id}` — update (frequency/notification/webhook/metadata)
- `POST /v1/monitors/{id}/pause` and `/resume`
- `DELETE /v1/monitors/{id}` — soft-delete
- `GET /v1/monitors/{id}/events` — paginated snapshot history

Full reference: https://docs.olostep.com/features/monitors
# Authoritative Platform Sources & References

This index provides links to authoritative documentation and contracts for Telegram Serverless bots.

---

## 1. Telegram Official Documentation

- **Telegram Serverless Overview**: [https://core.telegram.org/bots/serverless](https://core.telegram.org/bots/serverless)
- **Telegram Bot API Reference**: [https://core.telegram.org/bots/api](https://core.telegram.org/bots/api)
- **Telegram Bot Features (Keyboards, Commands, Inline Mode)**: [https://core.telegram.org/bots/features](https://core.telegram.org/bots/features)
- **Telegram Stars (XTR) Documentation**: [https://core.telegram.org/bots/payments-stars](https://core.telegram.org/bots/payments-stars)
- **Telegram Bot Payments API**: [https://core.telegram.org/bots/payments](https://core.telegram.org/bots/payments)

---

## 2. Serverless Runtime & SDK Modules (`@tgcloud/cli@0.3.0`)

- `sdk`: Top-level entrypoint exporting `db`, `api`, `fetch`, `cache`, `kv`, `tasks`, `InputFile`, `BotApiError`, `EndpointError`, `TaskError`.
- `sdk/api`: Telegram Bot API wrapper exposing methods like `sendMessage`, `sendPhoto`, `sendInvoice`, `answerCallbackQuery`, and `answerPreCheckoutQuery` (`BotApiError` on failure).
- `sdk/db`: Built-in SQLite interface providing Drizzle-style query builder (`db.select().from(...)`, `db.insert(...)`, `db.update(...)`, `db.delete(...)`, `db.$count(...)`), raw SQL (`db.run`, `db.all`, `db.get`, `db.values`), and declarative schema helpers (`table`, `integer`, `text`, `boolean`, `json`, `blob`, `sql`). No foreign keys.
- `sdk/fetch`: Standard `fetch` and `FormData` implementation for outbound HTTPS calls (30 MB response cap).
- `sdk/cache`: Volatile, LRU-evicting key-value store (`get`, `getMany`, `set`, `add`, `replace`, `delete`, `incr`, `decr`, `compareAndSwap`, `CacheError`) for short-lived locks, rate limits, and API caches.
- `sdk/kv`: Persistent key-value store (`get`, `getMany`, `set`, `add`, `replace`, `delete`, `incr`, `decr`, `compareAndSwap`, plus `list`, `entries`, `{ consistent: true }`, `KvError`) for dialog sessions and per-chat state.
- `sdk/tasks`: Background task queue (`tasks.enqueue(name, input?, { delay | at })`, `TaskError`) invoking deployed `tgcloud/tasks/<name>.js` modules at-most-once (up to 24h ahead, 10 enqueues/run), paired with `schedules` (5-field UTC cron) in `tgcloud.jsonc`.
- `tgcloud`: Official CLI tool (`@tgcloud/cli`) for authentication, diffing, running sandbox tests (`run`), inspecting queues/schedules (`tasks`), migrating SQLite schemas (`migrate`), and deploying (`push`).

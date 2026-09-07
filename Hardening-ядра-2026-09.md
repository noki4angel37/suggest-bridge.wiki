# Hardening ядра (сентябрь 2026)

Дата: 2026-09-07 (дополнение к 2026-09-02)

## Что сделано

### 2026-09-07 — устойчивость Telegram и host-sync

- Bot API session: timeout, `TELEGRAM_PROXY`, `TELEGRAM_FORCE_IPV4`.
- Polling retry шире (сеть / Conflict / RetryAfter / server); Discord не гасится на сетевом обрыве TG.
- `/healthz` `checks.telegram` = живой polling (после успешного `get_me`), не «объект Bot есть».
- Host-sync: stale JSON unlink + debounce логов; `host_id` в подписи command/ack; durable nonce; подписанный `state.json`.
- Lease lost → остановка TG polling; `HOST_FORCE_CLAIM` только на handover `go_primary`.
- Discord `/host` — только админы бота; mod-команды guild-scoped.
- `safe_fetch`: redact bot-token в URL; DNS fail = reject.
- Убраны leftover debug-зонды из публичного ядра.

### 2026-09-02

- Честный UX после auto-reject (TG/DS): не «в очереди», а причина отклонения.
- `publish_target=both` в TG-only / DS-only: пропуск отсутствующей платформы.
- Фильтры domain / automod link: `www.` без схемы.
- SLA: без чужих гильдий и `@here` без ролей.
- TG `/appeals`, `/unpublish`; карточки обновляются на `SubmissionUnpublished`.
- Публичные артефакты: zip без `private/`, `HOST_SYNC_SECRET` placeholder = unset.

## Как устроено

- TG: `build_telegram_bot()` → `AiohttpSession`; флаг `Bridge.polling_alive`; lease `on_lease_lost` отменяет poll-loop.
- Host-sync: `verify_signed_payload(record_nonce=…)` — peek без записи nonce; `remember_nonce` при `clear_*`.

## Как проверить

```bash
python -m pytest tests -q
```

Сеть TG: без доступа к `api.telegram.org` процесс не должен гасить Discord; `/healthz` → `telegram:false`.  
Stale: положить JSON с `ts` старше 300 с в `HOST_SYNC_DIR` → один warning, файл исчезает.

Опционально: `TELEGRAM_PROXY=…` / `TELEGRAM_FORCE_IPV4=1` в `.env`.

## Ограничения

- Модули (`SB_MODULES*`) — доверенный код в процессе бота (нет sandbox); write в `SB_MODULES_DIR` = код с токенами.
- `/automod rule` CRUD, cross-platform block, bare `evil.com` без URL-токена — в backlog.
- `DISCORD_BOT_NEWS_CHANNEL_ID` обязателен для `/bot_news`.

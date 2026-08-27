# Разработка: operator event audit

Дата: 2026-08-27

## Что сделано

Операторский JSONL (`data/events.jsonl`) пишет **полный снимок** того, что бот получил, а не только одну строку summary.

- Telegram: каждое входящее сообщение, правка, channel post и callback (текст, чат, автор, медиа-id).
- Discord: каждое входящее сообщение, правка и interaction (slash, кнопки) — без webhook-токена.
- Заявки и модерация: полный снимок заявки (текст, медиа-метаданные, guild/chat/message id).
- Секреты в ключах (`token`, `password`, …) заменяются на `[redacted]`. Байты файлов не пишутся.
- Переменная: `SUGGEST_EVENT_LOG` (иначе путь по умолчанию рядом с пакетом). Ротация ~2 MiB → `.1`.

## Как устроено

- `bot/core/event_log.py` — `json_safe`, снимок заявки, запись JSONL.
- Telegram middleware на message / edited_message / callback_query / channel_post.
- Discord listeners: `on_message`, `on_message_edit`, `on_interaction`.
- Формат строки: `ts`, `svc`, `type`, `actor`, `summary`, `data` (все поля события в `data`).
- Локальная панель оператора (вкладка events) показывает заголовок и JSON целиком.

## Как проверить

1. Запустите бота, напишите ему текст и фото в Telegram.
2. В `data/events.jsonl` должна появиться запись `message.telegram` с `text` / `photo` / `from_user` / `chat`.
3. Сообщение в Discord, которое бот видит — `message.discord` с `content`, `author`, `channel_id`.
4. Slash-команда — `interaction.discord` с именем и опциями, без токена.
5. После отправки заявки — `submission.submitted` с полным текстом заявки.

```bash
pytest tests/test_event_log.py -q
```

## Ограничения

- Audit локальный для оператора; не замена Discord audit log.
- Свои сообщения бота в Discord не пишутся (чтобы публикации не зациклили лог).
- В мультисерверной установке TG→DS карточки идут в первую гильдию с каналом модерации, если у заявки нет `guild_id`.

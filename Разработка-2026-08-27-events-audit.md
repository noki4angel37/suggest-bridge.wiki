# Разработка: operator event audit

Дата: 2026-08-27

## Что сделано

- Добавлен опциональный JSONL audit доменных и командных событий бота (data/events.jsonl).
- Типы: command.telegram / command.discord, submission.submitted, moderation.approved / 
ejected, post.published, admin/block.
- Переменная окружения: SUGGEST_EVENT_LOG (иначе путь по умолчанию рядом с пакетом).
- Ротация файла при росте (~2 MB → .1).
- Документация: эта страница + [[Feature-gap]].

## Как устроено

- Подписка на in-process EventBus пишет JSONL без токенов.
- Middleware Telegram логирует сообщения, начинающиеся с /.
- Discord: listener on_interaction для application commands.
- Формат строки: 	s, svc, 	ype, ctor, summary, data.

## Как проверить

1. Запустить бот, вызвать /queue или отправить заявку.
2. Убедиться, что в data/events.jsonl появились строки JSON.
3. Перезапуск не обязан создавать файл заранее — создаётся при первом событии.

## Ограничения

- Audit локальный для оператора; не замена Discord audit log и не веб-панель.
- В мультисерверной установке TG→DS карточки идут в первую гильдию с каналом модерации, если у заявки нет guild_id.
- Фичи голосования / CSV / status board из [[Feature-gap]] **не** реализованы в этой сессии.

# Feature gap — аналоги vs Suggest Bridge

Дата: 2026-08-27

Сравнение **публичного** Suggest Bridge с типичными ботами предложки. Это **не** бэклог на реализацию — карта пробелов для продукта и Roadmap.

Уже есть у Suggest Bridge: очередь модерации, approve/reject/reply/schedule, dual-publish TG↔Discord, анонимность автора, зеркало ленты, antiflood/blacklist, Multi-PC /host, /setup_suggest, pass rooms / decorate (по релизу), JSONL operator audit с полным снимком входящих сообщений (`data/events.jsonl`).

## Discord-предложки

Ориентиры: [suggestions.gg](https://suggestions.gg/), [Aethor](https://aethor.xyz/), [Phantom](https://phantombot.gg/features/suggestions), Suggester.

| Фича у аналогов | У Suggest Bridge |
|-----------------|------------------|
| Голосование сообщества (upvote/downvote) на опубликованной идее | Нет (фокус — модерация → канал) |
| Авто-треды обсуждения на suggestion | Нет |
| Публичные статусы: in-progress / planned / implemented / archived | Нет (есть pending / approved / rejected / scheduled / published) |
| Staff comments на публичном suggestion | Частично: ответ автору в ЛС, не публичный тред |
| Staff review queue отдельно от публичного канала | Да (карточки модерации) |
| Анонимная подача | Да |
| Role ping при новой заявке | Нет (отдельной настройки нет) |
| Поиск / фильтры / CSV export истории | Нет |
| Cooldown / blocked words / ban только из предложки | Антифлуд и blacklist есть; word-filter/CSV — нет |
| Dashboard веб-панель | Нет (осознанно self-hosted CLI/бот) |
| Несколько независимых suggestion-систем на сервере | Один контур на гильдию |

## Telegram-предложки

Ориентиры: kartoshka_bot (голосование редакторов), telegram-suggestion-bot, конструкторы / Lvinobot.

| Фича у аналогов | У Suggest Bridge |
|-----------------|------------------|
| Коллективное голосование модераторов (N из M) | Нет (один модератор решает) |
| Urgent / интервал очереди публикации ночью | Отложенная публикация есть; ночной pause — нет |
| Админ-группа как единственный inbox | Есть карточки в ЛС админам + Discord mod channel |
| Broadcast / рассылка всем пользователям бота | Нет |
| Проверка подписки на канал перед подачей | Нет |
| Анонимная предложка «как в конструкторе» | Да (кнопка анонимности) |
| Статистика / отчёты | Нет отдельной аналитики |

## Итог

Suggest Bridge сильнее как **мост TG↔Discord** и self-hosted dual-publish. Слабее как **community voting / status board** (типичный Discord suggestion SaaS) и как **коллективная редколлегия** (kartoshka).

См. также: [[Модерация-UX-аналоги]], [[Roadmap]], [[Разработка-2026-08-27-events-audit]].

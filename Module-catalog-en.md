# Module catalog

Date: 2026-09-13

What stays in the **vanilla kernel**, what is already bundled, and which **local** modules we will generate **on a separate command** (not implemented yet).

Author guide: [[Модули]] · [[Add-module-en]]. Russian catalog: [[Каталог-модулей]].

## Vanilla kernel (not SB_MODULES)

This is the Suggest Bridge product. These cannot be turned off with `SB_MODULES` (see [[Roadmap]] out of scope).

| Subsystem | Why it is kernel | Code |
|-----------|------------------|------|
| Config, run mode, healthz | Process boot | `bot/config.py` |
| SQLite + schema | Shared guild/submission state | `bot/core/db.py` |
| EventBus + domain models | Adapters without raw SQL in UI | `events.py`, `models.py` |
| Suggest intake → queue → approve/reject | Core user journey | `services.py`, suggest adapters |
| Dual-publish of submissions | One submission → TG and/or Discord | `publish_router.py` |
| Submission moderation (filters, policy, strikes, cases, report/unpublish) | Suggest queue | `filters.py`, `moderation_policy.py`, `strikes.py`, `cases.py` |
| Discord server automod | Guild rules, not a plugin | `bot/core/automod.py`, `adapters/discord/automod/` |
| Pass / temporary roles | Same moderation stack | `pass_*` |
| Multi-PC / host lease / `/host` | Who owns polling | `host_lease.py` |
| Bot admins, guild config | Who can press buttons | `AdminService`, `GuildConfigService` |
| Scheduled publish | Part of the suggest queue | `scheduler.py` |
| Adapter composition roots | SuggestCog, TG handlers | `bot_app.py`, `handlers_*.py` |
| `SB_MODULES` loader | API for *your* modules | `module_loader.py`, `modules.py` |
| `/download` pack | New admin PC | `pack_dist.py` |

There is **no casino** in this repository and it will not join vanilla.

## Bundled (same loader)

| `name` | Purpose | Disable |
|--------|---------|---------|
| `tg-ds` | Channel **feed** mirror TG↔Discord (not submission dual-publish) | `SB_BUNDLED_TG_DS=0` |

File: `bot/modules/tg_ds_mirror.py`. Same hooks as a local module. Alternative disable: `SB_MODULES_DISABLE=tg-ds`.

## Extract from adapters (not new features)

These already live in the composition root. **Do not scaffold from scratch** — extract only on an explicit “extract” command. Until then they stay vanilla (Roadmap: no env kill-switch for bundled product features).

| Order | slug | What to extract | Size | Blocker |
|-------|------|-----------------|------|---------|
| 1 | `automod` | Discord server automod cog + `/automod` | M | Hardcoded in `bot_app.setup_hook` |
| 2 | `pass` | Temporary roles (3 cogs) | M | Channel-name helpers in decorate |
| 3 | `moderation-tools` | Wave2: cases/warn/SLA/report/filter UI | L | Fat `handlers_settings` / admin slash |
| 4 | `host-ops` | `/host` UI over lease | L | Sticky panel on ready |
| 5 | `guild-layout` | `/decorate_server` | M | Suggest channel-name imports |
| later | `bot-news` / `agent-pack` | `/bot_news`, `/download` | S | Slash inside admin |

The new modules below (`welcome`, `tickets`, …) are **separate** files, not an automod extract.

## Most-needed local modules (create on command)

Do not put these in `bot/modules/` or open a “for our server” PR. Scaffold: `python -m bot.core.module_scaffold --name <slug>`.

**Not loaded by default.** Files: `examples/needed_modules/`. Enable: `SB_MODULES_DIR=examples/needed_modules`.

### First wave

| slug | Why | Platform | Size |
|------|-----|----------|------|
| `welcome` | Greet joiners; point at suggest rules | Discord (+ optional TG) | S |
| `autorole` | Role on join | Discord | S |
| `reaction-roles` | Self-serve roles | Discord | M |
| `tickets` | Support threads | Discord | M |
| `announce` | Admin scheduled posts **outside** the suggest queue | TG + Discord | M |
| `starboard` | Highlight messages by reactions | Discord | M |

### Next wave

| slug | Why | Platform | Size |
|------|-----|----------|------|
| `polls` | Polls without a second bot | Discord | S |
| `custom-commands` | Simple `/faq` replies | TG + Discord | S |
| `temp-voice` | Temporary voice rooms | Discord | M |
| `stats` | Submission / member counters | TG + Discord | M |
| `reminders` | Moderator reminders | TG + Discord | S |

### Later / local only

| slug | Why not kernel |
|------|----------------|
| `levels` | XP is entertainment, not suggest |
| `casino` | Explicitly out of product; keep as your file |
| `alerts` | YouTube/Twitch is a different product |
| `backup` | Operator convenience |

## When the create command arrives

1. `python -m bot.core.module_scaffold --name <slug> --out-dir <folder outside the clone>`
2. Use `ctx.attach_*` (idempotent).
3. Do not edit `bot/core/` unless a new kernel hook is required.
4. Test: `SB_MODULES_DIR` + `python -m bot.core.module_loader` + `/healthz`.

See also: [[Модули]] · [[Add-module-en]] · [[Roadmap]]

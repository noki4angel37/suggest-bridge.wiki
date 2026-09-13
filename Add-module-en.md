# Add a module (English)

Guide for **local** extensions to Suggest Bridge. You do not need to fork the core or open a PR with your feature — write a class on **your machine** and list it in `SB_MODULES`.

Russian: [[Добавить-модуль]] · Overview: [[Модули]] · Troubleshooting: [[Module-FAQ-en]] · [[FAQ-модулей]]

## Quick path (after clone + venv)

Prerequisites: cloned [suggest-bridge](https://github.com/noki4angel37/suggest-bridge), `pip install -r requirements.txt`, `.env`. Prefer `SB_MODULES_DIR` (tokens needed only to **run** the bot; loader-only check does not need them).

1. **Scaffold** (from repo root) or copy `examples/local_module_template/hello_module.py` outside this repo.

   ```bash
   python -m bot.core.module_scaffold --name hello --out-dir ~/suggest-bridge-modules
   ```

   ```powershell
   .\scripts\modules\scaffold-local-module.ps1 -Name hello -OutDir C:\path\to\modules
   ```

   ```bash
   bash scripts/modules/scaffold-local-module.sh ~/suggest-bridge-modules
   ```

   Existing files are not overwritten unless you pass `--force`. The template registers Telegram + Discord commands idempotently (`ctx.attach_*`).

2. **`.env`** — prefer a folder (ClassName optional when the file has one subclass):

   ```env
   SB_MODULES_DIR=/home/you/suggest-bridge-modules
   ```

   Allowlist still works: `SB_MODULES=/home/you/suggest-bridge-modules/hello_module.py`

   Multiple allowlist entries: one `.env` line, comma-separated.

3. **Validate** (same modules the bot loads, including bundled `tg-ds` unless `SB_BUNDLED_TG_DS=0`):

   ```bash
   python -m bot.core.module_loader
   ```

   Checks import path and class only — **not** TG/DS hooks. Prints each module `name`, version, and which hooks are implemented. Fix errors before restart.

4. **Restart** the bot process (`python -m bot.main`, Docker `compose restart`, or your systemd unit).

5. **Health check** (live process):

   ```bash
   curl -s http://127.0.0.1:8080/healthz
   ```

   JSON field `checks.modules` must be `true` when listed specs loaded. Empty allowlist still loads bundled `tg-ds` unless `SB_BUNDLED_TG_DS=0`. For debugging load errors, set `SB_MODULES_STRICT=1` (aborts boot on bad **spec**, not on hook failures).

## Recommended layout

| Location | Use |
|----------|-----|
| `~/suggest-bridge-modules/` or `C:\suggest-bridge-modules\` | Your `.py` files (outside the clone) |
| `examples/sample_module/` | In-repo loader demo only — not where you develop production modules |
| Your own GitHub / PyPI | Optional sharing with friends; **not** [noki4angel37/suggest-bridge](https://github.com/noki4angel37/suggest-bridge) |

## Module class

Inherit `BaseBridgeModule` from `bot.core.modules`:

| Hook | When |
|------|------|
| `setup` | Once per process — subscribe to `ctx.bus`, open connections |
| `setup_telegram` | Register aiogram `Router` on `ctx.dp` |
| `setup_discord` | `bot.tree.add_command` or Cogs — runs again for a **new** Discord client |
| `teardown` | Shutdown (**LIFO**) — unsubscribe from `ctx.bus` |

`ModuleContext`: `config`, `db`, `bus`, `services`, `logger`, `telegram_bot`, `dp`, `discord_bot`, `discord_ctx`.

Idempotent helpers (use these — `setup_discord` runs again on a new Discord client):

- `ctx.attach_telegram_router(router)`
- `ctx.attach_discord_command(command)`
- `await ctx.attach_discord_cog(cog)`

### Telegram

```python
from aiogram import Router
from aiogram.filters import Command
from aiogram.types import Message

async def setup_telegram(self, ctx: ModuleContext) -> None:
    router = Router(name="hello")

    @router.message(Command("hello"))
    async def hello(message: Message) -> None:
        await message.answer("Hello from module")

    ctx.attach_telegram_router(router)
```

### Discord

Register slash commands in `setup_discord` (the core syncs the tree afterwards):

```python
import discord
from discord import app_commands

async def setup_discord(self, ctx: ModuleContext) -> None:
    @app_commands.command(name="hello_module", description="Hello from module")
    async def hello_module(interaction: discord.Interaction) -> None:
        await interaction.response.send_message("Hello", ephemeral=True)

    ctx.attach_discord_command(hello_module)
```

Cog: `await ctx.attach_discord_cog(MyCog(bot))`. `discord_ctx` has `publish`, guild config, and admin checks.

### Data access

- **DB:** `ctx.db` is the same SQLite as suggest. Prefer your own file for extra tables.
- **Events:** `ctx.bus.subscribe(DomainEventSubclass, handler)` — unsubscribe in `teardown`.
- **Services:** `ctx.services` — submissions, moderation, admins. Do not bypass SQL if a service exists.

Start from `examples/local_module_template/` (hello). Copy EventBus + teardown patterns from `examples/sample_module/` when you need them.

Bundled **feed mirror** (`tg-ds`) loads by default; set `SB_BUNDLED_TG_DS=0` or `SB_MODULES_DISABLE=tg-ds` to skip it. Suggest and moderation stay in core and are not SB_MODULES switches. Your module **adds** to the running process.

What belongs in kernel vs a future local module: [[Module-catalog-en]] · [[Каталог-модулей]].

## Ready checklist

- [ ] File **outside** the clone (not `bot/modules/`)
- [ ] Exactly one `BaseBridgeModule`, unique `name`
- [ ] `SB_MODULES_DIR` or `SB_MODULES` — one comma-separated `.env` line
- [ ] `python -m bot.core.module_loader` lists your `name` and hooks
- [ ] Commands/cogs via `ctx.attach_*`
- [ ] `teardown` unsubscribes from `ctx.bus` if you subscribed
- [ ] After restart, `/healthz` `checks.modules` is true
- [ ] Temporary off switch: `SB_MODULES_DISABLE=your_name`

## Package import (optional)

```bash
pip install your-package   # your GitHub/PyPI, not upstream
```

```env
SB_MODULES=your_package.bridge:YourModule
```

## Do not PR your module here

Community-specific modules belong on **your** disk or **your** repo. PRs to suggest-bridge are for core bugs, docs, and kernel fixes — see [CONTRIBUTING.md](https://github.com/noki4angel37/suggest-bridge/blob/main/CONTRIBUTING.md).

## See also

- [[FAQ-модулей]] — path errors, healthz, Discord slash duplicates
- `examples/sample_module/` — full TG+DS+EventBus example
- [[Каталог-модулей]] · [[Module-catalog-en]] — vanilla kernel vs modules to create later
- [[Архитектура]] — process and loader wiring

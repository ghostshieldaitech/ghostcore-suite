# GhostCore — All-in-One Minecraft Server Core

**GhostCore v1.0 Compile Core** is a compile-ready Paper/Purpur/Spigot-style plugin project made for Minecraft **1.20.1** servers.

It is designed as one modular `.jar` to replace many common server plugins over time:

- Essentials commands: spawn, homes, warps, TPA, back, heal, feed, fly, gamemode, weather
- Internal ranks and permissions, so you do not need LuckPerms for the starter setup
- Moderation: ban, tempban, mute, tempmute, kick, warn, freeze, vanish
- Chat manager: staff chat, clear chat, lock chat, slow chat, anti-spam, anti-ad, anti-swear
- Economy: balance, pay, money admin, daily reward
- Land claims and basic region protection
- Sleep skip, InvSee/EnderSee, backups, Discord webhook logs, Anti-Xray mining alerts
- AuctionHouse, crates, jobs, teams/clans, holograms, tickets, mail, audit logs
- **v1.0 additions:** build/diagnostic improvements, `/gcore doctor`, safer YAML/plugin checks, updated build scripts, and clearer production handoff docs

> Honest status: GhostCore is still a large starter suite, not a mature drop-in replacement for years-old plugins like CoreProtect, Lands, LuckPerms, DiscordSRV, Citizens, TAB, Jobs, Crates, and AuctionHouse. v1.0 improves build safety and adds diagnostics, but production servers should test carefully on a backup/staging server first.

## v1.0 Compile Core additions

- Updated project version to `1.2.0-real-intermediate`.
- Fixed duplicate `votetop` description in `plugin.yml`.
- Added `/gcore doctor` and `/gcore check` to inspect runtime status in-game/console.
- Updated `/gcore help` and tab completion for diagnostic commands.
- Updated Windows/Linux build scripts to use `gradle clean shadowJar --stacktrace`.
- Added `scripts/run-basic-checks.py` for quick local sanity checks before compiling.
- Added `V10_COMPILE_CORE_NOTES.md` and `docs/PRODUCTION_STATUS.md`.
- Clarified that this package is still a prototype/starter suite, not a finished commercial replacement for every plugin.

## Target

- Minecraft: 1.20.1
- Server: Paper / Purpur / Spigot-compatible
- Java: 17+
- Build tool: Gradle with ShadowJar

## Build

```bash
gradle clean shadowJar
```

The compiled plugin should appear in:

```text
build/libs/GhostCore-2.0.3-compilefix.jar
```

Copy that `.jar` into your server's `plugins/` folder and restart the server.

## First setup

1. Start your server once with the plugin.
2. Stop the server.
3. Edit `plugins/GhostCore/config.yml` if needed.
4. Start the server again.
5. From console, give yourself owner rank:

```text
/user YourName setrank Owner
```

Example:

```text
/user Asadmsofice setrank Owner
```

## Useful first test commands

```text
/gcore help
/gcore modules
/gcore dbstatus
/gcore doctor
/setspawn
/spawn
/sethome base
/home base
/setwarp shop
/warp shop
/quest list
/quest start mine_diamonds
/bounty list
/rulesbook
/servermenu
```

## Notes

- Real packet-level Anti-Xray should still be enabled in Paper/Purpur config. GhostCore provides alerts and mining pattern tracking, not packet obfuscation.
- Folia support remains disabled. Folia needs special region/entity scheduler support.
- SQLite is packaged and table scaffolding exists, but most runtime systems still write YAML in this starter build.


## v1.0 quick test commands

After the plugin loads on your test server, run:

```txt
/gcore doctor
/gcore status
/gcore commands 1
```

For a full command list, read `docs/COMMAND_INDEX.md`. For build errors, read `docs/BUILD_TROUBLESHOOTING.md`.


## v1.0 Mega Suite note

This ZIP is the largest all-in-one source package prepared so far. It includes the core plugin, command catalog, diagnostics, starter implementations for almost every requested server-suite feature, and a comprehensive SQLite schema for production migration. Read `docs/FINAL_COMPLETION_REPORT.md` before putting it on a public server.


---

## v1.2 Basic → Intermediate Phase

This package is now organized around a realistic owner path:

1. **Basic phase**: setup, ranks, permissions, spawn, homes, warps, TPA, chat, moderation, reports, backups.
2. **Intermediate phase**: claims, regions, economy, jobs, crates, auctions, quests, bounties, portals, teams, holograms, GUI starters, SQLite schema.
3. **Advanced later**: full Discord bot bridge, CoreProtect-level rollback, Citizens-level NPCs, full SQL runtime migration, Folia-safe rewrite.

Useful new command:

```text
/gcore phase
/gcore phase basic
/gcore phase intermediate
/gcore phase checklist
```

Read:

```text
docs/BASIC_TO_INTERMEDIATE_MASTER_PLAN.md
docs/BASIC_PHASE_SETUP.md
docs/INTERMEDIATE_PHASE_SETUP.md
docs/V12_BASIC_INTERMEDIATE_STATUS.md
```

## v1.2 Real Intermediate Phase

This package adds the first real intermediate implementation layer:

- `/shop list`, `/shop buy <material> <amount>`
- `/sell`, `/sellall`, `/worth`, `/setworth`
- `/bank balance`, `/bank deposit`, `/bank withdraw`
- `/gcore sqlsync` for YAML → SQLite mirroring when SQLite is enabled

Read:

- `docs/V12_REAL_INTERMEDIATE_STATUS.md`
- `docs/REAL_INTERMEDIATE_EXECUTION_GUIDE.md`

## v1.4 Advanced Phase 1 Layer

This package includes a real intermediate implementation layer:

- GUI menus for shop, crates, auction, jobs, ranks, claims, and punish helper
- Weighted command crates with keys
- Auction sell/list/buy/cancel/claim lifecycle
- Jobs XP/levels with listener rewards
- Claim/region selection wand
- `/interstatus` status command

Build output:

```bash
gradle clean shadowJar
```

```text
build/libs/GhostCore-1.4.0-advanced-phase-1.jar
```

## v1.4 Advanced Phase 1

This package starts the Advanced Phase in three parts. Phase 1 adds production foundations:

- Advanced punishment history and appeal IDs
- Advanced rollback block logging
- Anti-Xray analytics alerts
- Discord bridge/link-code scaffold

Start with `/advstatus` after installing.

## v1.5 Advanced Phase 2

This build adds the second advanced-phase layer: advanced admin GUI panels, Discord relay queue, MySQL readiness checker, cuboid region engine, and rollback paging/restore helpers.

Important commands:

```txt
/adv2status
/advgui
/discordadmin status
/mysqlcore status
/region2 list
/rollback2 page 1
/claim2 info
```

See `docs/V15_ADVANCED_PHASE_2_REPORT.md` and `docs/ADVANCED_PHASE_2_TESTING.md`.


---

## v1.6 Advanced Phase 3 Update

Added the final advanced phase layer:

- `/adv3status` — final advanced phase status.
- `/botbridge` — Discord bot gateway scaffold with inbox/outbox/approval/linking.
- `/storage3` — runtime storage queue, flush, snapshots, and MySQL checks.
- `/rollback3` — rollback dashboard, paging, lookup and restore helpers.
- `/xrayreview` — anti-xray review dashboard, top/player/watchlist/export.
- `/npc2` — NPC registry with location and command-action scaffold.
- `/workflowgui` — production workflow GUI dashboards.
- `/perfcore` — performance/memory/runtime queue helpers.

See `docs/V16_ADVANCED_PHASE_3_REPORT.md` and `docs/ADVANCED_PHASE_3_TESTING.md`.

## v2.0 Production Candidate Finalization

This package adds the final release-gate layer for the current GhostCore build line.

New finalization commands:

```text
/prodstatus
/prodstatus all
/releasecheck hardening
/moduleaudit
/finalizecore safe
/finalizecore limits
```

Use these commands after the first boot on a copied Paper/Purpur server. They explain which systems are safe for first launch and which systems are still preview-level.

Important: v2.0 is a **production-candidate source package**. Compile and test it before using it on a public server.

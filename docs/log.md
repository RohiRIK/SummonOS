---
type: log
title: Docs update log
description: Notable changes to SummonOS documentation and verification evidence.
tags: [documentation, history]
---

# Docs update log

## 2026-12-29
* **Update**: Hosted checks and visual QA run on macOS 26 only. macOS 15 is no longer tested; the minimum version in the packages is unchanged. Updated [Features](features.md), [Tools](tools.md) and [Workflow](workflow.md).

## 2026-11-13
* **Release 0.2.6 (version bump)**: The combined preparation branch (security, manual, site) merges in one PR and `VERSION` becomes 0.2.6. Commit hashes on `main` changed after the history rewrite that removed a work email; doc links were updated in #127.

## 2026-11-12
* **Design correction**: Replaced the repeated full-width warning with a compact experimental-status disclosure beside the homepage release row, a refined footer link and a scoped purple notice before installation. Nina selected the placement and visual hierarchy; full risk text and the caffeine catchphrase are unchanged.
* **Website publication**: Added a site-wide experimental-software warning and [risk/responsibility disclaimer](disclaimer.md), linked before installation and in navigation/footer. Retained the caffeine catchphrase. Website publication is separate from app release and real-Mac acceptance.
* **Preparation**: Combined security/manual/site candidate; installation, update and troubleshooting guides now explain required signed provenance and recent `gh`. Corrected CLI JSON-shape guidance, shared plugin routes and all nine project starters, with help/navigation regressions.
* **New**: [Release preparation](release-candidate.md), [real-Mac checklist](mac-acceptance.md) and proposed [product direction](product-direction.md). Separate candidate source, packaged artifacts, real-Mac acceptance, preview publication and production qualification; no merge or publication performed.
* **Complete**: Summon command reference now covers the full command catalog — added `task new|add|list|remove|run`, `plugins list|install|fix`, `status`, `path` and `hooks list|run`, and corrected the exit-code list (no `64`), the MCP tool list (11 tools), the `default execution`/`default repos`/`project repo`/`theme set`/`showcase` behavior, and the update-channel cache file. Source-checked against `CommandCatalog.swift`, `SummonPaths.swift`, `install.sh` and `install-state.py`.
* **Configuration & state**: added `defaults/channel` and the full shared-files install-path fallback.
* **Uninstall**: replaced the unsupported preflight step with the install-lock behavior from `install-state.py`; preservation guarantees re-verified against the receipt script.
* **Getting started**: `Next` now cross-links `configuration.md` and `uninstall.md` so the manual completes the onboarding flow.

## 2026-11-11
* **Update**: Added the owner's caffeine catchphrase to the shared site footer and Vercel Web Analytics
  for deployed builds; local documentation previews remain tracking-free by default.
* **Design**: The wiki now has a Summon-branded field-guide cover, task-based entry cards, real command examples,
  five navigation groups and coordinated light/dark reading surfaces. Native search/mobile controls remain intact;
  keyboard skip/focus, narrow screens and reduced-motion behavior were exercised. [Design evidence](plans/2026-11-11-documentation-wiki.md#visual-design-pass-2026-11-11).
* **New**: [Documentation wiki](home.md), [getting started](getting-started.md), [troubleshooting](troubleshooting.md),
  [release/source status](status.md) and [website maintenance](documentation.md). MkDocs Material renders canonical
  root/component/template Markdown and the complete knowledge base with search, responsive navigation and archive notices.
* **Update**: Root, Summon, macctl, feature, install, security, contributor and tooling references audited against
  source through `18c7688`. Corrected version/agent counts, update channels, recovery boundaries, inventory health,
  theme accents and current build/CI behavior; November implementation remains explicitly unreleased.
* **New**: Strict wiki builds check local files, rendered links, heading anchors and assets.
  The read-only documentation workflow validates the site; Vercel publication targets the owner-selected
  `sumonos.rohi-lab.org` domain. Application releases are unchanged.
* **New**: [Summon command reference](cli-reference.md), [configuration and state locations](configuration.md)
  and [uninstall & data preservation](uninstall.md): the missing parts of the user manual, each written
  against the command sources, `SummonPaths`, the installer and the install receipt instead of paraphrase.
* **Fix**: the command catalog help now lists all nine `summon project new` starters; the macctl and Summon
  READMEs report the current base version 0.2.5; `tools/docs-site.py` navigation exposes the new pages under
  Get started and Use SummonOS → Summon.

## 2026-11-10
* **Update**: [Runtime audit](plans/2026-11-08-runtime-audit.md) records native About/Activity captures, the real 13-report crash-burst alert/dismissal/search proof, fixture-home isolation and outstanding profiler, heap, displayed-frame and accessibility gates. Native input uses owned PID-targeted keys rather than global System Events keystrokes.
* **Update**: [Features](features.md), [macctl catalog](../macctl/docs/settings.md) and Summon changelog distinguish live app tint, native system accent and Automatic folder color. Recorded observed AppKit apply/undo refresh on macOS 27.2; custom folder colors remain independent.
* **Update**: [Features](features.md), Summon changelog and project memory distinguish repair defects from theme/readability and optional-art recommendations. Recorded the complete nine-theme audit, corrected bundle detection, scoped `summon fix --apps`, 38 passing regressions and live-inventory light/dark content renders.
* **Update**: [Features](features.md) and [Summon changelog](../incubator/summon/CHANGELOG.md) describe the shared six-category My Apps inventory, visible built-in/custom themes and matching affected-item totals in the panel and Settings.

## 2026-11-08
* **Update**: Sustained hosted verification completed all 500 panel/search cycles and passed every non-profiling check. Runtime audit and project memory retain the three recorder stop/save failures and blocked timing coverage; no application-hang or performance claim is inferred.
* **Update**: Runtime audit/tooling now record the full requested workload under each profiler and require per-cycle interval coverage. The audit distinguishes a successful local SwiftUI control from still-unverified hosted Summon profiling.
* **Update**: Hosted revision `9bb3063` verifies 100 actual panel query values, About/Activity keyboard close and terminal delivery. Runtime audit and project memory record the remaining empty SwiftUI-data/save failure and recorder symbol-processing stack; the gate rejects empty SwiftUI recordings rather than accepting a saved directory.
* **Update**: Runtime audit distinguishes historical sent-keystroke cycles from actual search-value verification; records the hosted capture failure, retained sanitized stderr, owned recorder-group cleanup and local native helper permission boundary.
* **Update**: [runtime audit](plans/2026-11-08-runtime-audit.md) records hosted GUI100, cross-OS native UI/Swift passes, genuine panel timing samples and the remaining SwiftUI recorder-finalization failure. Local 98 behavioral Python/378 Core/21 CLI tests passed; recorder-only diagnostics preserve the failure without weakening release gates.
* **Update**: Runtime audit and project memory record the first complete hosted wave, remaining native About failures, registration-ready watcher reconciliation and local 378 Core/20 CLI/8 automation passes. MacAppArchitecture records the asynchronous Dispatch registration contract; hosted GUI acceptance remains pending.
* **Update**: [runtime audit](plans/2026-11-08-runtime-audit.md) and Summon project memory: signed stable/edge packages from clean implementation revision `8f267fb`, matching compiled identity, owned-artifact cleanup and channel-specific visual limits; [draft PR #124](https://github.com/RohiRIK/SummonOS/pull/124). MacAppBuild now records checking both Git author and committer before public pushes.
* **Update**: [runtime audit](plans/2026-11-08-runtime-audit.md), [features](features.md), [tools](tools.md), [Summon project context](../incubator/summon/PROJECT-CONTEXT.md) and [changelog](../incubator/summon/CHANGELOG.md): unreleased runtime hardening, staged build identity/native About, owned Core100 and signed installer fault evidence, same-host benchmark deltas and explicit hosted GUI/heap/VoiceOver prerequisites. The original source audit below remains a historical record.
* **New**: [Summon runtime audit and implementation roadmap](plans/2026-11-08-runtime-audit.md): measured Core baselines, completion-event and UUID-log-retention defects, About/build identity, phased menu/lifecycle improvements, and automation contracts. Application behavior is unchanged; GUI crash/leak attribution remains unconfirmed.

## 2026-10-28
* **Update**: SummonOS 0.2.4: Summon and the apps it builds use less while idle.
* **Update**: [Summon CHANGELOG](../incubator/summon/CHANGELOG.md): templates idle cheaper (permission re-check, HUD timer, launcher scan cache, stripped release binaries); the `mac-app` skill gains an Efficiency section and `mac-app-test` an idle step.
* **Update**: SummonOS 0.2.3: [features](features.md): Siri, Shortcuts and Spotlight actions; [MacAppBuild](../.claude/skills/MacAppBuild/SKILL.md) gotcha: App Intents metadata in SwiftPM apps.
* **Update**: [README](../README.md): latest-release badge and an Updating section (self-update from 0.2.0).
* **Update**: SummonOS 0.2.2: Fix with AI on a failed update row.
* **Update**: SummonOS 0.2.1: clicking an Update row installs it.

## 2026-10-26
* **Update**: SummonOS 0.2.0 (VERSION, summon, macctl, Summon.app): the app updates itself; Update folder with every outdated tool; crashes as notifications.
* **Update**: [Summon CHANGELOG](../incubator/summon/CHANGELOG.md): the 2026-10-25 work from #72 to #96 was missing; it now lists it and names the `v0.1.0` and `v0.1.1` releases.
* **Update**: [Features](features.md), [tools](tools.md), [workflow](workflow.md), [Scaffold](../.claude/skills/MacAppBuild/Scaffold.md): a `widget` template (WidgetKit countdown + its app), the one template with a small Xcode project (owner's decision); [surface 7](ux-surfaces/07-system-extensions.md).

## 2026-10-25
* **Update**: [Features](features.md): templates follow the [UX surfaces](ux-surfaces/index.md): close-only Settings, desktop app inspector/search/undo at 800 × 550, menu bar right-click menu and Show in menu bar, first-run welcome window.
* **Update**: [Features](features.md), [tools](tools.md), [workflow](workflow.md), [Scaffold](../.claude/skills/MacAppBuild/Scaffold.md): three new templates for the [UX surfaces](ux-surfaces/index.md): `launcher` (hotkey command bar), `hud` (floating always-on-top panel), `notch` (panel out of the camera housing).
* **New**: [macOS UX surfaces](ux-surfaces/index.md): the surface table (7 surfaces × 14 dimensions), one research page per surface checked against the HIG and API docs, and [findings](ux-surfaces/00-findings.md) with ten corrections and the rules every surface shares.
* **Update**: [Features](features.md), [tools](tools.md), [workflow](workflow.md), [Scaffold](../.claude/skills/MacAppBuild/Scaffold.md): one template set, `incubator/summon/templates/{menubar,menubar-panel,app,cli,screensaver}`; `examples/` is gone and `tools/mp new --kind <kind>` copies these templates. Every template has a CLT-compatible `scripts/test.sh`; UI kinds share a kit (menu rows, Summon theme, Liquid Glass controls, Open at Login, app icon, `--screenshot`). CI makes a project of every kind with `summon project new` and runs its `scripts/check.sh`.
* **Update**: [Features](features.md): minimal panel (Needs attention, Now, Recent, three actions; the rest by search or Settings › Setup), Liquid Glass, 320 pt; no agent clock in the menu bar by default.
* **Update**: [Features](features.md), [Install for agents](install-ai.md): `summon update [--channel stable|edge] [--check] [--yes]`; the release workflow publishes a rolling `edge` prerelease after every green `main`, and `install.sh --channel edge` installs it (never by default).
* **Update**: [Features](features.md) and [Tools](tools.md): more CI checks: CodeQL for Swift, a privacy scan with public patterns, Dependabot for pinned actions, and a post-release smoke test that installs the release on a clean runner.
* **Update**: [Features](features.md): the panel shows Needs attention (crashes, setup problems) and lets you choose an agent; one Settings window without header blocks or explanatory text; undo asks with "Restore N Changes" (Cancel default); orange menu bar icon for problems.
* **Update**: [Features](features.md): Visual QA screenshots every Settings page, Activity and the crash alert; `summon://settings/<section>` opens a Settings page. Phase 5 (UX/UI overhaul) plan approved.
* **Update**: [Features](features.md): `summon agents install` / `summon agents update [--check]` install coding agents with bun (npm agents) or the vendor script and update each the way it was installed (brew, cask, bun, npm, vendor updater).
* **Update**: SummonOS 0.1.1 (VERSION, summon, macctl, Summon.app): undo any agent session, hotkey with screen context, one-click Accessibility, `summon connect` hooks, whole-Mac themes with one undo, macOS 27 wallpaper fix, live Mac events.
* **Update**: [Features](features.md): `summon default repos` now defaults to `ask` (no repo until `summon project repo` and its dialog; a saved `always` is kept); projects live in `~/Summon/Apps/<name>`. The `mac-app` skill is rewritten as exact steps; [AGENTS.md](../AGENTS.md), [Workflow](workflow.md) and [MacAppBuild Scaffold](../.claude/skills/MacAppBuild/Scaffold.md) use the `~/Summon/Apps/<name>` path.
* **Update**: [README](../README.md) rewritten around "the agentic layer for the Mac": what you get (context, MCP + connect, hotkey, undo, themes), install flags and what ad-hoc preview builds mean, a 60-second tour, demo placeholders, status and credits (Omarchy).
* **Update**: [Features](features.md): live Mac events (network, VPN, low disk, battery, thermal, displays) logged by Summon.app as `mac.*`, `summon events --follow`, MCP tool `mac_events`.
* **Update**: [Features](features.md): `summon checkpoint undo` also removes the files a theme created (recorded as the `created` ref), so undoing a theme leaves no generated files behind.
* **Update**: [MacAppArchitecture](../.claude/skills/MacAppArchitecture/SKILL.md) gotchas: macOS 27 `desktopImageURL` lags behind a wallpaper write; ad-hoc builds and stale Accessibility entries.
* **Update**: [Features](features.md): `summon theme set` also sets the macOS accent (new macctl setting `appearance.accent-color`, 39 settings), VS Code/Cursor and Neovim, and takes one checkpoint so the whole look undoes at once.
* **Update**: [Features](features.md): `summon connect` records Claude Code and Codex sessions in Activity (start and end hooks), so the plugin is optional and no longer declares the MCP server; doctor asks for `summon connect claude`; Fix with AI skips crashes already handed to an agent.
* **Update**: [Features](features.md): Settings › General › Permissions asks for Accessibility in one click; `summon skills link` links only into agents that are installed.
* **Update**: [Features](features.md): the agent hotkey and Ask Agent start the agent with what is on screen (app, window, selected text, browser page, Finder selection), each field can be turned off.
* **Update**: [Features](features.md): sessions through `summon mcp` take a checkpoint before the first change and are logged under the agent's name; the panel offers "Undo &lt;Agent&gt; Session (N changes)…" only when there is something to undo.
* **New**: [Agent MCP configs](research/2026-10-25-agent-mcp-configs.md): where the eight agents `summon connect` reaches keep their MCP servers, instructions and start hooks.
* **Update**: [Features](features.md): `summon connect` adds a session-start hook (`summon context --hook <agent>`) to Claude Code, Codex, Cursor and the Antigravity CLI, so sessions start with the Mac snapshot.
* **Update**: [Features](features.md): `summon connect` / `disconnect` register the MCP server and a This Mac note with every installed agent; Hermes and OpenClaw join the agent registry.
* **Update**: [Features](features.md), [Tools](tools.md), [Install for agents](install-ai.md): `release.yml` builds a universal, ad-hoc signed SummonOS release (zip, `SHA256SUMS`, attestation, prerelease on a `v*` tag); `install.sh` installs the newest release by default, verifies its checksum, falls back to source, and offers `summon connect`.
* **Update**: [Features](features.md): `summon mcp`, an MCP server with 10 tools (Mac context, macctl settings with undo, checkpoints, crashes) for every agent; the Claude Code plugin declares it.
* **Update**: [Features](features.md): one SummonOS version (`VERSION`, 0.1.0): `summon version`/`--version`, `macctl --version`, shown by `summon doctor`. CI runs once per PR, adds `macos-15` and an informational Xcode 27 leg, and skips Swift jobs on docs-only changes.
* **Update**: [Features](features.md): `summon context` gives agents one snapshot of this Mac, with fields the user can hide in Settings › Agents; Settings lists all 7 tabs; Visual QA opens the panel (there is no launcher window).

## 2026-10-24
* **Update**: [Features](features.md): every agent prompt carries a Summon session brief; crash alerts are one style (Summon alert or banner) and never take the keyboard; task results come from Summon.app with Show Log and Ask Agent.
* **Update**: [Features](features.md): Summon's menu bar icon shows a running agent's elapsed time and tells VoiceOver; keyboard and URL panel opens are announced. New `examples/menubar-panel-starter` (`tools/mp new <name> --panel`).
* **Update**: [Menu bar and window mechanics](research/2026-10-18-mac-gui-design/03-menubar-and-window-mechanics.md): section 0, which requirement made SummonOS switch and what is still unverified.

## 2026-10-23
* **Update**: [Features](features.md): macctl declares a recovery contract per setting, previews undo (`undo --dry-run`), gates settings by `minimumOS`, adds `discover start|diff`, and grows to 38 settings (macOS 26 menu icons, macOS 27 menu bar keyboard navigation).
* **Update**: [ADR: macctl recovery](adr/ADR-macctl-recovery.md): addendum D4 (declared guarantees, undo preview, fault-schedule tests).

## 2026-10-22
* **Creation**: [Skill: summon-migrate](../incubator/summon/plugin/skills/summon-migrate/SKILL.md): guides migrating external apps and legacy plugins into `~/Summon/Apps`, adds `summon project import` and `summon project register` CLI commands, and migrated `mac-network`, `mac-calendar`, and `mac-breathe`.
* **Update**: [Features](features.md): added automated real-time health checks and "Fix with AI" triggers for all app projects, themes, and art assets (AppIcon.icns, UI screenshots, wallpapers, art jobs).
* **Update**: [Features](features.md): added dedicated "My Apps" section in Settings with category drill-down navigation matching the menu bar panel.
* **Update**: [Features](features.md): added interactive panel back button with keyboard Escape pop and Delete key navigation.
* **Update**: [Features](features.md): Settings and Activity windows now open as dedicated, foreground NSWindows centered on the active display.
* **Update**: [Security and recovery model](security-model.md): user bin directories (~/.bun/bin, ~/.local/bin) take strict precedence over Homebrew paths; child process output buffer expanded to 16MB; checkpoint error records sanitized to 2,000 chars.

## 2026-10-21
* **Update**: [Features](features.md): added Appearance Theme Preview with 16:9 wallpaper thumbnail and Undo button; added one-click Homebrew installer for Ghostty and kitty terminals in Settings.
* **Update**: [Features](features.md): added ⌘↵ quick-launch for default agent in `~/Summon` and "My Apps" section in the menu bar panel for Summon-built projects.
* **Update**: [Features](features.md) CI section lists the new Visual QA (macOS) workflow: launcher and menu bar panel screenshots in light and dark on macOS 26 and 15, as run artifacts.

## 2026-10-20
* **Update**: [features](features.md): the Summon Menu now lives in the menu bar panel (⌃⌥Space, `summon panel`); the separate launcher window is gone (PR #61).
* **Creation**: [ADR: macctl prior state, journal and recovery](adr/ADR-macctl-recovery.md): per-key prior state, write-once header plus JSONL journal, `macctl recover`, the `recovery_pending` gate and test-only failpoints.
* **Update**: [Security and recovery model](security-model.md) covers the journal, its HMAC key, safe session ids and `undo --force`; [Features](features.md) describes crash recovery and `partial_restore`.
* **Update**: SummonOS made public under the owner’s approval; live GitHub CI verified after correcting non-relocatable Swift build caching.
* **Creation**: [Design skills and public preview](plans/2026-10-20-skills-public-preview.md): controlled skill tests, rendered samples, privacy review, and publication verification.
* **Update**: six design skills retested and repaired; CI now checks routing/references and typechecks Swift examples targeting macOS 15. Provider icon provenance is pinned in Summon’s third-party notices.
* **Creation**: [Security and recovery model](security-model.md): execution authority, exact checkpoint coverage, private diagnostics, tasks, and release boundaries.
* **Update**: feature, install, contribution and tooling docs follow the implemented hardening, ownership-aware uninstall, exact-source releases, and optional signing pipeline.
* **Creation**: [SummonOS production readiness](plans/2026-10-20-production-readiness.md): source audit, README URL review, verified test baseline, release blockers, and proposed implementation gates.

## 2026-10-19
* **Update**: docs/ became an Open Knowledge Format bundle: frontmatter on every concept, generated `index.md` per folder, this log. The plans table moved from `plans/README.md` to [plans/index.md](plans/index.md).
* **Creation**: [Install SummonOS (for an AI agent)](install-ai.md), the one-line install for coding agents.
* **Update**: the workspace was renamed SummonOS; [Features](features.md), [Workspace tools](tools.md) and [App lifecycle](workflow.md) follow the new name.

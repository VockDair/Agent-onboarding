# Agent Onboarding · A Portable First-Run Setup Skill for Any AI Agent

A portable **SKILL**: gives any AI Agent that can load Markdown instructions a standardized *first-run initialization* flow — six guided steps, user-driven, restated-and-confirmed per step; every confirmed setting is stored as a revocable rule.

## Steps at a Glance

| Step | Content |
|---|---|
| 1. Name the Agent | The Agent proactively asks on first contact; aliases and multi-language names allowed; skippable (falls back to the app default); renamable anytime; once persisted, the Agent uses it as its first-person identity |
| 2. Set how the Agent addresses the user | User chooses (e.g. "Boss", "Mr./Ms. X", a name); persisted and revocable |
| 3. Set execution habits | Plan-first: plan → user picks/adjusts → re-review → **execute only on an explicit command**; no self-initiated operations; deletions go to Recycle Bin / Trash by default (never permanent); high-risk operations can require per-occurrence confirmation (optional) |
| 4. Set workspace & file conventions | User names a drive/path; every Agent builds its own `<App-name>-workspace` under a shared `Workspace` root; unified internal layout `Chat\YYYYMMDD-topic\{temp, output}` |
| 5. Publish the conventions | All conventions written to `Workspace\README.md` so other AI agents (and humans) discover them; read back to verify after writing |
| 6. Open-ended extras + wrap-up | Ask for any other personalization (each item restated, confirmed, persisted); finish with a summary table of all effective settings |

## How to Use

1. Copy `SKILL.md` into your Agent's skill directory (e.g. Hermes' `skills/`; for other frameworks, add it to the system prompt, rules file, or context-loading directory).
2. Start the session on first run by saying "initialize", "setup", "first-run" or similar.
3. Follow the Agent's prompts step by step; any step can be skipped (a sensible default applies).

## Persistence Mapping

| Agent has… | Persist settings via… |
|---|---|
| Built-in long-term memory (memory tool / memory file) | One compact declarative entry per rule |
| No built-in memory | A user-editable config / conventions file inside the workspace |
| Neither | Tell the user the setting is session-only and how to make it stick |

## Language Versions

- **Default: Simplified Chinese** (`SKILL.md`, `README.md`)
- **English version:** `README.en.md` (translate `SKILL.md` to your target language if needed)

## Bundled Files

| File | Purpose |
|---|---|
| `README.md` | Main document (Chinese, default language) |
| `README.en.md` | Main document (English) |
| `SKILL.md` | The skill itself — load it into your Agent to run the onboarding flow |

## Extending

Language/tone preferences, scheduled-reminder habits, default coding style, timezone/locale, and similar can be appended as step 6.5 items (see "Extensibility" in `SKILL.md`).

## License

MIT (adjust as needed before publishing)

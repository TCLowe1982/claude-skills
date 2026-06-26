# UI Extensions

SillyTavern UI extensions are client-side JS (+ optional CSS) loaded at runtime. They get a scoped context
object with the engine's internals, can listen to events, inject into the prompt, register slash commands,
and persist settings.

**Verify against:** `docs.sillytavern.app/for-contributors/writing-extensions/` and the live shape of
`SillyTavern.getContext()` in the user's version. ST changes often — treat exact identifiers below as a
snapshot.

## Folder & manifest

An extension lives in `data/<user-handle>/extensions/<name>/` (per-user install) with a `manifest.json` and
an entry-point JS file. "Install extension" pulls it from a **Git URL** into the third-party folder.

`manifest.json` fields:
- `display_name` (required) — shown in Manage Extensions
- `js` (required) — entry script, e.g. `"index.js"`
- `author` (required)
- `css` (optional) — stylesheet
- `loading_order` (optional) — higher loads later
- `auto_update` (optional) — update on ST version change
- `minimum_client_version` (optional)
- `hooks` (optional) — lifecycle hook function names
- `i18n` (optional) — locale → JSON map

```json
{
  "display_name": "My Extension",
  "js": "index.js",
  "css": "style.css",
  "author": "you",
  "version": "1.0.0",
  "auto_update": true
}
```

## Context — `SillyTavern.getContext()`

The stable entry point. Returns an object with (commonly used):
- `chat` — the mutable chat log array
- `characters`, `characterId` — character list + current index
- `eventSource`, `event_types` — event emitter + the type constants
- `extensionSettings` — settings object keyed by your module name
- `saveSettingsDebounced()` — persist global settings
- `chatMetadata`, `saveMetadata()` — per-chat state
- `setExtensionPrompt(key, value, position, depth, scan, role)` — inject text into the prompt (see below)
- `generateQuietPrompt({ quietPrompt })`, `generateRaw({ systemPrompt, prompt, prefill })` — background gen,
  both support `jsonSchema` for structured output
- `renderExtensionTemplateAsync(...)` — render an HTML/Handlebars template
- `SlashCommandParser`, `SlashCommand` — register slash commands
- `substituteParams(text)` — expand `{{macros}}`

```js
const ctx = SillyTavern.getContext();
const { eventSource, event_types } = ctx;
```

## Events (prompt-relevant)

Listen with `eventSource.on(event_types.X, handler)`. Useful ones:
- `APP_READY` / `APP_INITIALIZED` — startup
- `CHAT_CHANGED` — chat switched (reset per-chat state here)
- `MESSAGE_SENT` — the user's message has been recorded (good place to compute an injection for the *next*
  generation)
- `GENERATION_STARTED` — generation is beginning
- `MESSAGE_RECEIVED` — the model's reply has been recorded

Exact names can drift — confirm via the repo's `script.js` `event_types` export.

## Injecting into the prompt

Two equivalent paths:

1. **`setExtensionPrompt(key, value, position, depth, scan, role)`** — the programmatic API. Reuse the same
   `key` so each turn overwrites rather than stacks. `position`/`depth` control where it lands (in-chat at a
   depth, or before/after the main prompt); `role` (system/user/assistant) matters for chat-completion APIs.
2. **`/inject` slash command** (documented, persists to chat metadata) — run it from an extension via the
   context's slash-command executor, or let users wire it in STScript. `id` overwrites by identifier;
   `position` (default `after`) and `depth` (default 4) place it; empty text unsets it. `/flushinjects`
   clears all. See `references/stscript.md`.

For a per-turn computed/external injection, the clean pattern is: on `MESSAGE_SENT` (or `GENERATION_STARTED`),
compute the text (optionally via `fetch` to your own service — mind CORS), then `setExtensionPrompt(KEY, text,
…)` with a single stable `KEY`.

## Settings & state

- **Global:** write to `extensionSettings[MODULE_NAME]`, then `saveSettingsDebounced()`.
- **Per-chat:** write to `chatMetadata[key]`, then `await saveMetadata()`. Reset on `CHAT_CHANGED`.
- Don't keep durable state in module-level variables — chat switches and reloads wipe them.

```js
const MODULE = "my_extension";
const ctx = SillyTavern.getContext();
ctx.extensionSettings[MODULE] ??= { enabled: true, serviceUrl: "http://localhost:3777" };
ctx.saveSettingsDebounced();
```

## Slash commands

```js
const { SlashCommandParser, SlashCommand } = SillyTavern.getContext();
SlashCommandParser.addCommandObject(SlashCommand.fromProps({
  name: "mycmd",
  callback: (namedArgs, unnamedArg) => { /* ... */ return ""; },
  helpString: "what it does",
}));
```
Legacy `registerSlashCommand()` still works but is deprecated.

## External services (CORS)

Extension JS runs in the browser. `fetch` to your own localhost service works only if that service sends
permissive CORS headers (`Access-Control-Allow-Origin`). Calling third-party APIs is subject to their CORS.
For anything sensitive, proxy through your own backend.

## Limits
- Can't fundamentally rewrite the server-side request pipeline — you inject into it, you don't own it.
- Mid-stream token interception isn't exposed; you see finished messages.
- No access to stored API keys.

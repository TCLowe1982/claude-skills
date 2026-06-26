# STScript, Slash Commands & Quick Replies

STScript is SillyTavern's built-in scripting language: chains of **slash commands** with variables, pipes,
and closures. It powers **Quick Replies** (buttons / auto-triggered scripts) and anything you type starting
with `/`.

**Verify against:** `docs.sillytavern.app/usage/st-script/` and `/help slash` inside ST (the authoritative,
version-correct command list).

## Shape

- A script is a sequence of `/command arg=value unnamedArg` lines; the output of one can pipe into the next
  via `{{pipe}}`.
- Named args: `/cmd id=foo position=after`. Unnamed arg: trailing text.
- Variables: `/setvar key=name value`, read with `{{getvar::name}}` or `/getvar name`.
- Macros like `{{user}}`, `{{char}}`, `{{lastMessage}}` expand inside scripts.
- Closures `{: ... :}` and `/if`, `/while`, `/foreach` enable real control flow.

## Commands you'll use most

- `/inject id=<id> position=<before|after|chat> depth=<n> <text>` — insert text into the LLM prompt for the
  current chat. Saved to chat metadata; persists across turns. **Same `id` overwrites** the previous value;
  empty text unsets it. `depth` for in-chat position: 0 = after the last message, 1 = before it, etc.
  (default 4). This is the STScript equivalent of an extension's `setExtensionPrompt`.
- `/listinjects` — list all script injections for the current chat.
- `/flushinjects` — remove all script injections for the current chat.
- `/setvar` / `/getvar` / `/addvar` / `/flushvar` — chat-scoped variables. `/setglobalvar` etc. for global.
- `/echo` — toast a message. `/sendas name=<char> <text>` — post a message as a character.
- `/gen` / `/genraw` — run a generation from script (quiet by default).
- `/run` (call a Quick Reply), `/trigger`, `/pass`, `/abort` — flow control.

Exact argument names occasionally change — confirm with `/help slash <command>`.

## Quick Replies (the automation surface)

Quick Replies are saved STScript snippets, surfaced as buttons. A QR set can be bound to **automation
triggers** so a script runs without a button press — notably:
- **On user message / before generation** — compute and `/inject` something each turn.
- **On AI message / after generation** — post-process.
- On chat load, app start, etc.

This makes a Quick Reply the no-extension way to do per-turn prompt injection: bind a QR to the
"generation start"/"user message" trigger, have it `/inject id=mything ...`.

## When STScript vs an extension

- **STScript / Quick Reply** — declarative, user-editable, no JS file, shareable as a QR set. Great when the
  logic is "compute some text from variables/macros and inject it," or chaining existing commands. Cannot do
  arbitrary HTTP (no general `/fetch`) or complex DOM/UI.
- **UI extension** — full JS: `fetch` external services, custom UI, MutationObservers, settings panels,
  register new slash commands. Use when STScript can't express it (external calls, real computation, UI).

A common hybrid: an **extension registers a slash command** that does the heavy lifting (e.g. calls a local
service), and the user invokes it from a **Quick Reply** bound to a generation trigger.

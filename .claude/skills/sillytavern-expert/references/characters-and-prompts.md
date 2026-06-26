# Character Cards & Prompt Assembly

## Character cards (V2 / V3)

SillyTavern uses the **Character Card V2** spec (and supports V3). Cards are JSON, commonly embedded in a
PNG's metadata. Key fields:

- `name` — character name (`{{char}}`).
- `description` — the core, **always-in-context** definition (appearance, role, traits). Biggest token cost;
  keep it tight.
- `personality` — short personality summary (some presets fold it into the prompt, some don't).
- `scenario` — the situation/setting.
- `first_mes` — the opening message; `alternate_greetings` — swipeable alternates.
- `mes_example` — example dialogue (`<START>`-delimited) teaching voice/format.
- `system_prompt` — card-level system prompt override (optional).
- `post_history_instructions` — the **depth/"jailbreak"** prompt injected near the end (strong influence).
- `creator_notes`, `tags`, `creator`, `character_version`.
- `extensions` — free-form object; `depth_prompt` (character "depth prompt" at a set depth) lives here, as
  do per-extension settings.
- V3 adds assets, multiple greetings groups, and richer metadata.

**Personas** are the user-side identity (`{{user}}`) — name + description, selectable per chat. Don't hardcode
user identity into the character card; use a persona.

### What goes where
- **Stable identity/voice** → `description` (+ `personality`).
- **Situation** → `scenario` / `first_mes`.
- **Format & voice demonstration** → `mes_example`.
- **Strong always-on rules / style guardrails** → `post_history_instructions` or a depth prompt (they sit
  late in the prompt where models weight them heavily).
- **Large or situational lore** → World Info, not the card.

## Prompt assembly

How the final prompt is built depends on the API type:

- **Chat Completion** (OpenAI-style) → the **Prompt Manager**: an ordered, toggleable list of prompt
  "blocks" (main, NSFW, jailbreak, char description, personality, scenario, world info, chat history, etc.)
  each with a role (system/user/assistant). Reorder/enable blocks here.
- **Text Completion** → **Instruct mode** + a **Context template**: the instruct template wraps turns with
  the model's special tokens; the context template lays out how character defs + history are concatenated.
  Match these to the model family (Llama-3, Mistral, ChatML, etc.).

Both can be saved as **presets** and imported/exported. **Connection profiles** bundle API + model + preset +
templates so the user can switch setups in one click.

### Injection points (for extensions/scripts)
- `setExtensionPrompt` / `/inject` land text at a chosen position/depth (see `references/extensions.md`,
  `references/stscript.md`).
- The **Author's Note** is a built-in per-chat/per-character injection at a configurable depth — good for
  persistent steering the user controls in the UI.
- World Info entries inject at their own configured positions.

### Token-budget reality
Everything competes for context: card defs + persona + World Info + author's note + injections + chat
history. ST shows a token breakdown — when something "isn't being followed," check whether it's being pushed
out of budget or buried mid-context rather than assuming the model ignored it.

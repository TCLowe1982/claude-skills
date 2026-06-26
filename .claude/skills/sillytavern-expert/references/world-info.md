# World Info / Lorebooks

World Info (a.k.a. lorebooks) injects text into the prompt **when keywords match** the recent conversation.
It's ST's keyword-triggered retrieval — the right home for lore that's too big or situational for the
character card.

**Verify against:** `docs.sillytavern.app/usage/worldinfo/` (fields and behavior evolve).

## Entry anatomy

- **Keys (primary keywords)** — trigger words that activate the entry when found in the scan window.
- **Secondary keys + logic** — optional AND/NOT conditions (e.g. activate only if a primary key AND a
  secondary key both appear, or NOT a key).
- **Content** — the text injected when the entry fires.
- **Constant (🔵)** — always on, no keyword needed (costs tokens every turn — use sparingly).
- **Selective / inclusion group** — group entries so only one (by priority/order) injects, to dedupe.
- **Position & depth** — where the content lands (before/after char defs, at an in-chat depth, as
  author's-note-style, etc.).
- **Order / priority** — resolves competition when budget is tight.
- **Probability** — chance to fire when triggered.
- **Recursion** — an entry's injected content can trigger *other* entries (powerful; can also blow budget).
- **Scan depth** — how many recent messages are scanned for keys.

## Tuning knobs (mention these instead of "turn it off")
- **Token budget** — cap on total World Info tokens per prompt. Raise/lower rather than disabling entries.
- **Scan depth** — deeper catches more but costs more and risks stale triggers.
- **Min activations / max recursion** — bound recursion so it doesn't cascade.
- **Vectorized / "smart" matching** — optional embedding-based activation instead of literal keywords (via
  the Vector Storage extension), for fuzzy retrieval.

## Scope
- **Character lorebook** — bound to one character card (travels with it on export).
- **Chat lorebook** — bound to a single chat.
- **Global / world** — selectable per chat; shareable as a JSON file.

## When World Info vs other surfaces
- **Always-relevant, small** → character card, not World Info.
- **Large, keyword-shaped ("tell me about X")** → World Info. This is its sweet spot.
- **Must be computed, hold cross-turn state, or come from an external source** → an **extension** (World
  Info content is static text; it can't compute or call out).
- **Frequently changing data** → extension/tool hitting a live source, not hand-edited entries.

## Anti-patterns
- Hundreds of **constant** entries → every turn pays for all of them. Make them keyword-triggered or group them.
- Keys so generic they fire constantly (e.g. "the", a character's pronoun) → noisy, wasteful.
- Deep recursion + high budget → silent token blowups. Bound recursion.

# Function / Tool Calling

SillyTavern can expose **tools** (function definitions) to the model on backends that support
OpenAI-style tool calling. When the model emits a tool call, ST runs a registered handler and feeds the
result back.

**Verify against:** the repo's tool-calling implementation and `docs.sillytavern.app` — this area changes and
is backend-dependent.

## Hard dependency: the connection must support it
Tool calling only works when the **connected backend + model + template** actually emit tool calls:
- Frontier chat-completion APIs (OpenAI, Anthropic, Google, etc.) — generally yes.
- Local backends — only with a tool-calling-capable model and the right template/runtime flags; many setups
  don't emit tool calls at all. **Always confirm the user's backend supports it before recommending tools.**

If tool calling isn't available, fall back to: World Info (keyword retrieval), an extension that injects
data each turn, or an STScript/Quick Reply chain.

## Registering a tool (from an extension)
The context exposes a tool-registration API (commonly `registerFunctionTool` / a `ToolManager`). A tool
definition includes:
- `name` — function name the model calls.
- `description` — when/why to call it (the model reads this; be precise).
- `parameters` — JSON Schema for the arguments.
- an **action/callback** — your handler; it can `fetch` your own service and return a result.
- optional gating (only offered when relevant).

Confirm the exact registration function and signature in the user's version (`SillyTavern.getContext()` and
the repo) before writing code — the identifier has changed across versions.

## Reliability note
Tools are **model-invoked** — the model decides whether to call them. For something that must happen **every
turn** (e.g. a deterministic injection), don't rely on the model choosing to call a tool. Use an extension
that injects unconditionally on a generation event (`setExtensionPrompt`/`/inject`). Reserve tools for
on-demand actions the model should take when it judges them relevant.

## Design
- Keep tool **descriptions** sharp and parameter schemas tight (use `enum` for bounded choices) — call
  quality tracks description quality.
- Return **small, structured** results — everything returned becomes context tokens.
- Handle your own errors and return them as structured data the model can explain.

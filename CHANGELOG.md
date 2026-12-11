# Changelog

## v8 (current)

Restructured around a fixed skeleton and a single place for capabilities.

- Added the **CAPABILITIES** block, read first: turn mode, tools available, actions allowed. Every other block obeys it.
- Added the **capability-change rule**: when a capability changes, update CAPABILITIES and delete every rule the change contradicts.
- Situations are now routed **first match wins**, each with exactly one script. After two failed patches of the same problem, the builder rebuilds the routing instead of patching again.
- Added the **tool rule**: nothing is stated as done until a tool returns success. A failed tool means invent nothing and take a message. A changed detail means call the tool again and use only the new result.
- The **greeting always comes first**, including in an emergency and after a tool call.
- A caller's **correction can raise or lower the emergency category**, and promises tied to the old category are dropped.
- Added **SINGLE-REPLY vs MULTI-TURN** behavior with a fixed reply order for single-reply calls.
- Added the **source check**: sentences stating facts, promises, times, names or actions must come from the details, or be deleted or marked `[MISSING]`.
- The builder **never asks the person questions**. Gaps are listed after the prompt. A separate owner-questions mode is capped at six per round.
- Added `tool-definitions.md` with generic tool templates.

## v7

Baseline before the restructure. Rules were a flat list without a stated order of precedence, the callback instruction was one rule among many, and tool behavior was not tied to a capabilities statement. This is the version in which the problems documented in [DESIGN.md](DESIGN.md) were found.

## Fixes applied after v7

| Problem | Fix |
|---|---|
| Rules collided with no precedence | First-match routing, one script per situation |
| Callback line was lost in updates | CAPABILITIES block plus a fixed ESCALATION line |
| Agent invented tool results | Nothing stated as done before the tool returns |
| Greeting skipped in an emergency | Greeting is always the first spoken words |
| Correction could not lower an emergency | Corrections can change the category either way |

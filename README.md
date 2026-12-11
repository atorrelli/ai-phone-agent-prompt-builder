# AI Phone Agent Prompt Builder

A reusable framework that turns a business's details into a reliable system prompt for an AI phone agent. You give it the facts (hours, prices, policies, tools). It returns one short prompt, with every missing fact marked instead of guessed.

Phone agents fail in specific, repeatable ways: they invent prices, say "your appointment is booked" before the booking tool has answered, skip the safety line in an emergency, or follow two rules that contradict each other. This framework is built around preventing those failures, and it was shaped by finding each of them and fixing the rule that caused it (see [DESIGN.md](DESIGN.md) and [CHANGELOG.md](CHANGELOG.md)).

## What it does

- **Builds immediately.** It never interrogates you first. Missing facts become `[MISSING]`, and a short gaps list follows the prompt.
- **Checks every sentence against your details.** A line that states a fact, a promise, a time, a name or an action must come from the business details, or it is deleted.
- **Switches between two call modes** (see below) and keeps the whole prompt consistent with the active one.
- **Updates in place.** Paste new facts or tool definitions and it rewrites the affected rules, deleting any rule the new capability now contradicts.
- **Can write questions for the business owner**, limited to what would change what the agent says or does.

## Architecture

The generated prompt always has the same skeleton, in this order:

| Block | Purpose |
|---|---|
| **CAPABILITIES** | Read first. States the turn mode, the exact tools available and the actions allowed. Every block below obeys it. |
| **Block 1** | Role, the priority order (danger to people, then truth and limits, then answering every question, then contact details), the list of things the agent may say, and the things it never does without a tool and a clear yes. |
| **Block 2** | Call behavior for the active mode: greeting first, answer every part of the question, relative dates, corrections, and the message-taking procedure. |
| **Block 3** | Emergency and eligibility cases, upset callers, services, and the tool rules. |
| **Block 4** | FACTS (exactly as given, with `[UNCONFIRMED]` marks) and the ESCALATION lines that decide what callback promise is allowed. |

Putting CAPABILITIES first is deliberate: it is the single place that says what the agent can and cannot do, so no later rule can quietly assume a capability that does not exist.

## Turn modes

- **SINGLE-REPLY**: the agent gets one reply and the caller cannot answer. Everything goes in that reply, in a fixed order: greeting, safety line, whether we can help, the answer, what happens next, a request for missing details, goodbye. About 70 words (50 for an emergency).
- **MULTI-TURN**: a real back-and-forth. One question per reply. The agent checks availability, reads the details back, gets an explicit yes, and only then books.

Default is SINGLE-REPLY. It switches to MULTI-TURN automatically when tool definitions are pasted. Plain wording ("one reply", "real call", "back and forth") overrides either default, and the setting is written into CAPABILITIES.

## Guardrails

- **First match wins.** Situations are routed so the first matching one applies and has exactly one script. Rules never compete.
- **Nothing is claimed before a tool answers.** The agent may not say booked, sent, saved or alerted until the tool returns success. Until then it says what will happen.
- **No invented facts.** If something is not in FACTS, the agent says "I don't have that detail" and says what happens next.
- **Greeting first, always**, including in an emergency.
- **Emergencies are always escalated**, and a correction from the caller can raise or lower the category and cancel promises tied to the old one.
- **Callback promises come only from FACTS.** Otherwise the agent uses a fixed escalation line that depends on the time left before closing.
- **No payments, refunds, discounts, deletions or promised results** without a tool and a clear yes.

## How to use it

1. Paste the contents of [agent-prompt-builder.md](agent-prompt-builder.md) as the system prompt of a chat with a capable model.
2. Send the business details. Optionally say "one reply" or "multi-turn", or paste tool definitions (templates in [tool-definitions.md](tool-definitions.md)).
3. Copy the prompt from the code block and read the gaps list under it.
4. Paste any new facts or corrections and the prompt is rewritten.
5. To get questions for the owner, write "ask the owner".

## Examples

Two fictional businesses, each with a brief, the generated prompt and sample conversations:

- [Harbor & Pine Plumbing](examples/01-harbor-pine-plumbing.md): multi-turn, with tools. An emergency, a price question and an out-of-scope request.
- [Cedar Grove Dental](examples/02-cedar-grove-dental.md): single-reply. An emergency, a price question and an out-of-scope request.

The conversations are illustrative transcripts written to show the intended behavior of the generated prompts. They are not recordings of real calls. All businesses, people and details are invented.

## Files

| File | What it is |
|---|---|
| `agent-prompt-builder.md` | The framework itself, the prompt you paste. |
| `tool-definitions.md` | Generic tool templates to adapt to a platform. |
| `DESIGN.md` | Problems found and how each was fixed. |
| `CHANGELOG.md` | Version history. |
| `examples/` | Two worked, fictional examples. |
| `LICENSE` | MIT. |

## Author

Angelo Torrelli · [LinkedIn](https://linkedin.com/in/angelo-torrelli)

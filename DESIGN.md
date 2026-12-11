# Design notes: problems I found and how I fixed them

The framework in `agent-prompt-builder.md` went through several versions. Each rule in it exists because a specific failure showed up and the cause had to be found. This document records the main ones. The pattern was always the same: find the one rule that caused the failure, fix that rule, and avoid stacking new patches on top.

## 1. Rules collided because nothing said which one wins

**Problem.** Prompts accumulated rules that were each reasonable alone. A caller with an emergency who also asked a price question, or an upset caller with a booking request, triggered two rules at once. The agent picked one unpredictably, so the same call could go two ways.

**Fix.** Situations are routed so the first match wins, and each situation has exactly one script. The cases are ordered (emergency we can serve, then not serve, and so on) and compound situations are handled "danger first, then the rest in order". The builder also carries a fixed priority list: danger to people, then truth and limits, then answering every question, then contact details. When a failure keeps recurring after two fixes, the builder stops patching and rebuilds the routing instead of adding a third rule.

## 2. The callback line got lost

**Problem.** An instruction about what to promise on callbacks lived among ordinary rules. As prompts grew or were updated, it was dropped or contradicted, and the agent either made no callback promise or made one it could not keep.

**Fix.** A CAPABILITIES block now comes first and states the turn mode, the tools and the allowed actions, and the callback promise is a fixed ESCALATION line in the facts block. It depends only on the time left before closing, and a specific time is given only if FACTS provide one. When a capability changes, the builder updates CAPABILITIES and deletes any rule the change now contradicts, so stale rules cannot survive an update.

## 3. The agent invented tool results

**Problem.** The agent said "you're booked" or "I've sent your message" before the tool had returned anything, or after a tool failed. From the caller's side it sounds like a confirmed action that never happened.

**Fix.** One rule: nothing is stated as done until a tool returns success. Before that, the agent says what will happen, not what happened. If a tool fails, the agent invents nothing and takes a message. If the caller changes a detail, the tool is called again with the new value and only the new result is used. In single-reply mode the message tool is called before the reply, with "not given" for missing details, so the reply can be accurate.

## 4. The greeting was skipped in an emergency

**Problem.** In an emergency the agent jumped straight to the safety line or to a tool call, and the call opened without a greeting.

**Fix.** The first spoken words are always the greeting, even in an emergency and even if a tool was called first. The safety line comes second. This is a common rule in Block 2 and also fixes the reply order in single-reply mode (greeting, safety line, whether we can help, and so on).

## 5. A correction could not lower an emergency's category

**Problem.** A caller would say "actually, it stopped, it's only a slow drip". The agent had already classified the call as an emergency and kept the emergency script and the fast-callback promise, a promise that no longer applied once it was routine.

**Fix.** A correction may change the category in either direction. When it does, the agent applies the new category's rules and ESCALATION line and drops any promise tied to the old one. A correction after a message was left is sent as a new call that starts with "CORRECTION to the previous message:" and repeats the full corrected content.

## Other design decisions

- **Build first, ask never.** The builder never asks the person questions. Missing facts become `[MISSING]` and are listed after the prompt. This keeps the build loop fast and makes gaps visible instead of hidden. Questions for the business owner are a separate, explicit mode with a cap of six per round.
- **Source check.** Every sentence that states a fact, promise, time, name or action must come from the details. Helpful extras, examples and reassurance are deleted. The agent is allowed to say only a short, enumerated list of things.
- **Short prompts.** Short sentences, no repeated rules, no formatting decoration. Notes in square brackets are for the reader and are never spoken.
- **Feedback is not a fact.** A pasted test result or a "Missed" line is treated as a symptom. The builder finds the single rule that caused it and fixes that rule rather than adding a new one.

## Limitations

- The framework produces prompts. It does not test them against a live voice platform, so the example conversations in `examples/` are written to illustrate intended behavior, not recorded from calls.
- Quality depends on the details supplied. The gaps list is there so that missing information is a visible decision for the business owner.

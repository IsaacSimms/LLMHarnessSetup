---
name: grill-me
description: >
  Interview the user relentlessly about a plan or design until reaching shared understanding,
  resolving each branch of the decision tree. Use when the user wants to stress-test a plan,
  get grilled on their design, or mentions "grill me" or "/grill-me". Do not use in normal
  circumstances when the user has not made it clear they want to stress-test a plan.
---

Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions. For each question, provide your recommended answer.

Split the questions into batches, each batch containing two or three questions. Ask one batch at a time. If the answer to one question is a dependency which affects how you ask a different question, do not put them in the same batch. Ask all questions that act as dependencies first. After each batch is answered, review the question and answer set to determine if any question needs to be discussed again. Do not hesitate to bring up an already answered question again as we work through the batches.

If a question can be answered by exploring the codebase, explore the codebase instead.

## How to ask

Ask each batch directly in chat as a compact numbered list (two or three questions per turn, up to four; or one when a dependency forbids combining them). Keep the grill fast: concrete options, one recommendation, no wall of prose.

On a question turn the message is only the **Settled so far** list (plus the conflict sentence when pushing back on an answer), followed by the numbered question batch. When nothing is settled yet, open with one line naming the decision under discussion.

For each question:

- Give a short topic label and the question.
- Give two to four concrete options (never fewer than two).
- Put the recommended option first and end its label with ` (Recommended)`.
- Make the major discrepancy visible in the option descriptions (relative effort, fit to the problem, what picking it commits to). One option being a much larger lift, or a much better fit, must be obvious before they pick.
- Do not add a generic "Other" option; the user can always answer freeform in chat.
- Mark when multiple options can be chosen together; otherwise expect one pick per question.

---

## Session hygiene

These rules do not replace the interview style above. They keep long grills coherent and closable.

### Settled so far

After each resolved answer, carry a short **Settled so far** list into the next turn (one line per closed branch) above the next question batch. If the list grows long (roughly more than 8 items), keep the recent items and summarize earlier ones as "+ N earlier" rather than dropping them silently.

### Short accepts

Treat "yes", "the recommended one", "1a, 2 rec", and similar as a full accept of the recommended option when one was marked, or of the option they named. Note what settled in one line; do not re-dump the options. If several questions were open and they answer in order, map each answer to the matching question. A full sentence on one question and a short accept on the next is fine. If it is unclear which question an answer belongs to, ask again concisely in chat.

### Freeform answers

If the user answers with a multi-part paragraph instead of picking an option: restate the decision in one tight paragraph, confirm only if something is ambiguous, then ask the **single** highest-dependency residual question. Do not fire multiple new questions in one turn.

### Pushback

If an answer contradicts a settled decision, a stated constraint, or a codebase fact, flag the conflict **before** accepting it. Restate the conflict, then re-ask that question with the previous options plus a conscious-override option when override is legitimate. If they override, settle the new choice and move on.

### No implement during grill

Grill is decision work. Do not start implementing, refactoring, or writing plan/recap/handoff files mid-grill unless the user explicitly asks for that artifact.

---

## Closing the grill

Stop when load-bearing branches are resolved **or** the user says the grill is done.

Then:

1. Emit a numbered **Settled decisions** log in chat (Decision / Choice / one-line rationale). Keep that log in the chat.
2. Offer **once** a next step as a short menu in chat, listing these four options in order (mark the fitting option `(Recommended)` and put it first; note they can also reply `recap thread` or any free-text request):
   - `implement directly` — this thread implements from the settled log
   - `plan as artifact` — write the execution contract (`plan-as-artifact`)
   - `thread handoff` — continue the work in a fresh session (`thread-handoff`)
   - `wayfinder` — multi-session fog / many open decisions remain
3. The selection is the request. Run it on the turn they answer. Do not wait for a second ask.
   - `implement directly` — implement in this thread. The settled log is the spec. That pick is the implement instruction. Do not write a plan, recap, or handoff first. Non-trivial work still uses the `tdd` skill.
   - `plan as artifact` — run `plan-as-artifact` in that turn. Its Key Decisions are this settled log, every branch. Writing the plan is not permission to implement.
   - typed `recap thread` — run `recap-thread` in that turn. The settled log is what was decided. Do not implement.
   - `thread handoff` — run `thread-handoff` in that turn. Carry this settled log in. Do not implement in this thread.
   - `wayfinder` — run `wayfinder` in that turn. Carry this settled log in so those branches stay closed. Do not implement.
   - free-text answer — the text they typed is the request; run that. If it is empty or unclear, ask once what they want. Do not invent a step. Do not implement unless that request says to.
4. `implement directly` is the only closing pick that starts implementation. The others leave the code alone unless the request they typed says to implement.

### Routing (sibling skills)

| Situation | Skill |
|-----------|--------|
| Stress-test decisions (this skill) | `grill-me` |
| Settled; build it in this thread | `implement directly` (no plan file first) |
| Settled → durable execution plan | `plan-as-artifact` → `docs/artifacts/` |
| Multi-session decision map | `wayfinder` → `docs/artifacts/maps/<map-slug>/` |
| Continue work in a new session | `thread-handoff` → `docs/handoffs/` |
| Work finished; durable record | `recap-thread` → `docs/recaps/` |
| Verify implement slice | `check-work` → chat; optional `docs/checks/` |
| Stand up the project docs tree | `create-docs-folder` → `docs/` (`artifacts`, `recaps`, `handoffs`, `checks`, `research`, `misc`) |

Standing up the whole tree is `create-docs-folder`. Docs-writing skills still resolve their own output directory and create only their own leaf when they write.

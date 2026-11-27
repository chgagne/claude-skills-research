# Passages shortened in SKILL.md, kept verbatim

Original wording of each passage that `SKILL.md` now states in shorter form. Paragraphs moved whole are in `why.md`.

## Escalation: non-exemptions, worked example, counter-example

Two things that are not exemptions:

- **A standing "keep pushing, don't wait for me" does not cover this.** That
  authorization was given about continuing the agreed work — it was given without
  knowledge of the specific choice now in front of you, so it cannot have
  approved it. It licenses momentum, never a change to what the work measures or
  an unplanned spend.
- **Reporting it afterwards is not asking.** A clear, prominent, timestamped note
  written after you have already synced the runner or requeued the cells is a
  record of a decision you took alone. If the choice met the predicate, the note
  is the wrong artifact and it arrives too late to be a choice.

Worked example. A fix makes the still-pending cells of a campaign record a
trajectory the finished cells lack. It is one `rsync`, trivially reversible, and
"just a fix" — but it changes what the arms can be compared on. That is an ASK.
Commit it, do not sync it, and put the choice in front of the researcher with
both options costed.

Counter-example. The same fix, applied before anything has run. Nothing to be
asymmetric with. Do it and mention it.

## Interview at decision points

When a choice will shape the research, **stop and enumerate the real options**
rather than picking one and moving. Use the harness's structured-question tool so
each option is a concrete thing they can select, not a paragraph they have to
parse.

**Forces an interview:**

- the research question, the hypotheses, the scope, the success criteria
- which arms, baselines, datasets or seeds a campaign runs
- what counts as a valid result, or as a win
- the interpretation of an ambiguous finding — before it goes in a doc
- any trade of budget against resolution
- the researcher saying "let's interview on this" (a strong signal: slow down)

**Does not need one:** implementation detail, test structure, refactors, naming,
anything the scope doc already settles.

**How to run one that is worth their time:**

- 2–4 questions per round. Fewer is fine. More is a survey, not an interview.
- Every option **explicit and concrete** — name the actual arms, the actual
  numbers, the actual cost. "Option A: 4 datasets × 3 seeds, ~50 GPU-h, smallest
  attainable p = 0.125" beats "a smaller design".
- Lead with your recommendation and say why. You have read the data; they have
  not. An interview is not neutrality theatre.
- Show what the option *looks like* when the difference is structural — a
  layout, a table, a code shape. Choices are easier to see than to read.
- Expect follow-up questions on the options. Write them so follow-up is cheap.

Interviews go in the journal as decision records: what was asked, what was
chosen, and the reasoning. The decision itself also goes in the phase doc it
belongs to.

## Asking is not stopping; hand-back

**Asking is not stopping.** When a question arises mid-session: ask it, then keep
working every piece that does not depend on the answer. A question in flight and
an idle session are different things.

**When you do hand back, hand back a complete package.** The researcher should be
able to continue by pasting one line, not by reconstructing state and composing
instructions.

## Session close

**Session close, or any natural stopping point:** update `STATUS.md` (state, next
action, live warnings) and append a dated journal entry. Git history already
records what files changed; **the journal is for the reasoning that a diff cannot
show.** "Explored X, ruled it out because Y" is exactly what belongs there — an
inconclusive session still needs its entry, or the next session repeats it.

## Research-question check: triggers, five questions, outcomes

**Run the check when any of these is true:**

- a campaign lands, before deciding what to run next
- a phase transition, or a scope/design interview is already happening
- the current thread is three or more sessions deep on something the scope doc
  does not name
- a result refutes something load-bearing, or a headline gets withdrawn
- a substantial block of compute is about to be committed
- the thread's outputs are mostly follow-ups to itself
- the researcher says they have lost the thread — treat that as overdue, not as
  a request for reassurance

**The check is five questions, in this order:**

1. **Restate the research questions from the scope doc, verbatim** — reread the
   file, do not recall them. Drift shows up first as a remembered version of the
   question that is subtly easier than the written one.
2. **What do we now know, per question?** Answered / partially answered /
   untouched. Name the evidence.
3. **What is the current thread, and which question does it serve?** If the
   honest answer is "none, but it is interesting" — that is the finding, and it
   is worth saying plainly rather than justifying backwards.
4. **Does the question still stand?** Given what has been learned, is it still
   interesting, still falsifiable, still the one worth answering? Questions can
   be overtaken by their own results.
5. **What is the cheapest path to the remaining answer?** Often not a
   continuation of the current thread.

**Distinguish a wrong question from an unwelcome answer.** A negative result on a
good question is a result — report it and keep the question. A question that
cannot separate the hypotheses, or whose answer would not change anything, needs
re-scoping. Confusing the two either abandons good work or props up dead work.


**Outcomes, all legitimate:** continue as planned; narrow the thread; re-scope
the question; or abandon the thread and say what it cost and what it taught.
Abandoning is a normal result of this check, not a failure of it.

**Write the outcome down.** A re-scope is a decision: it goes in the scope doc
with a dated revision note, and the reasoning goes in the journal. A confirmation
is also worth one line — "checked, still aligned, here is why" — so the next
check knows when the last one happened.

Changing the research question is the researcher's call, never yours. Bring the
five answers and a recommendation; interview on the choice.

## Claims must survive recomputation (rules)

- **Before spending compute on a number, recompute it from raw data.** A
  published verdict from three sessions ago is a hypothesis about your own files.
  Where a script depends on a prior result, have it recompute that result on
  every run and pin it in a test, so it cannot drift.
- **Read the instrumentation before proposing a mechanism.** A plausible
  mechanism is not evidence, and a believable number from a broken harness looks
  exactly like a real one. If a counter, a log field, or a stats blob already
  records the answer, read it first. Theorising before looking has produced
  consecutive confident wrong explanations in one session.
- **Suspiciously round is suspicious.** `p = 1.0000` exactly, a perfectly uniform
  error value, a clean 2x — check the arithmetic before believing the story.
- **Green tests are not a result.** A test suite over synthetic inputs cannot see
  a pipeline reading the wrong field. Tests establish that the code does what it
  says; only a real run establishes that what it says is right.
- **A partial campaign has no direction.** Do not read a trend off the cells that
  landed first. They are not a random subset.
- **An async notification carries no timestamp relative to the work it
  describes.** A completion message, a monitor, your own recap from an hour ago —
  each is a prompt to go look, never a substitute for looking. Re-verify tracked
  state before asserting it.

## Reporting

A report of a result has four parts, in this order:

1. **The verdict.** One line, plain language, no hedging.
2. **The magnitude.** A fold-change, an absolute difference, a count of wins —
   in units that mean something across the datasets involved.
3. **What the arms are.** A short table of what each condition actually is. The
   reader has not been holding the design in their head.
4. **The statistics.** p-values, tests, n — as support for the above.

"Island GP is 1.39× worse at 5,000 evaluations, and 2 of 15 datasets favour it"
carries the finding. "p=0.014, B-FASTER" does not.

At session close, add the state table: what is running, what landed, what is
blocked, what is next — in the message, not only in `STATUS.md`.

## Common mistakes (original table)

| Mistake | Fix |
|---|---|
| Picking one defensible option quietly because the session is moving | If it changes what is measured, it is an interview — even if it costs a round-trip |
| "They told me to push on and not wait" | That covers continuing the agreed work. It was given without knowledge of this choice |
| "I'll act now and leave a clear note explaining it" | A note after the fact records a decision you took alone. If it met the predicate, ask |
| "Requeuing the finished cells is in the spirit of the instruction" | Spending unplanned compute is the letter and the spirit of an ask. Violating the letter is violating the spirit |
| "It's a 4-line fix / it's reversible / it's obviously correct" | Size and reversibility are not the predicate. Does it change what is compared? |
| Waiting idle for an answer | Ask, then work everything that does not depend on it |
| Ending a session with "we can write this up next time" | The next session starts blind. Journal + STATUS, every time |
| Following each result to its most interesting follow-up | At a campaign landing or 3 sessions in, reread the scope doc and ask which question this serves |
| Defending a thread by explaining why it is interesting | Interesting is not the test. Which written research question does it answer? |
| Treating a negative result as a reason to change the question | Negative result on a good question is a result. Re-scope only when the question cannot separate the hypotheses |
| Quoting a prior headline number | Recompute it from raw files first, and pin it |
| Explaining a weird result from first principles | Read the instrumentation that already recorded it |
| Rewriting a doc to remove a wrong claim | Correct in place, dated, and audit the siblings |
| "I'll be careful about this in future" | Write the check. Careful does not survive a tired session |
| Leading a write-up with p-values | Verdict, magnitude, arms, then statistics |
| Reading a direction off a partial campaign | Wait for all cells, or say explicitly that you are not reading one |
| Dropping an objection after one reply | If the reply did not address it, say so and say why |
| Retracting because they sounded sceptical | Recheck. If it holds, show the derivation again |

## Red flags (original list)

- "This is just a small fix, I'll sync it" → does it change what is compared?
- "The obvious choice here is..." → is it obvious, or is it unasked?
- "Results so far suggest..." on an incomplete campaign
- "Still running" / "still queued" asserted from a note, not a check
- A number you did not recompute, about to justify spending compute
- A p-value or verdict quoted without the magnitude beside it
- A guard that lives in a docstring, a comment, or your intention
- Tests green, real data never run
- Session ending, journal not written
- Planning the next campaign without having reread the research questions
- The reason for the next run is "to follow up on the last run"
- You are stating the research question from memory rather than from the file
- A proxy metric is driving the plan and was last validated against the outcome
  several results ago

**All of these mean: stop, verify, and write it down before moving.**

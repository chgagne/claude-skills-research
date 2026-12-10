# Reviewing a thesis proposal

A PhD or master's proposal (doctoral exam document, thesis proposal, research plan submitted
to a supervisory committee) is a Mode A review with three differences: most of the work is
**prospective**, the reader is a **committee** and not a venue, and the review exists to get
the document ready, not to rate it. Read this file before phase 0. Grant and scholarship
applications are a different case and are not covered here.

## What changes, phase by phase

| Phase | For a proposal |
|---|---|
| 0 Scope | Ask for the programme's rules (page limit and what counts toward it, required sections, language) and who sits on the committee. Offer bibliography verification **and** the gap sweep pre-selected: the state of the art is half of what a committee judges. |
| 1 Ground truth | Unchanged. Also record the body page count per chapter against the limit. |
| 2 Venue rules | Programme rules replace the CFP. No anonymity check. |
| 3 Rendered pages | Unchanged. Schematic figures count: check that a hypothesised curve is labelled as a hypothesis, and that the overview figure and the design figure show the same design. |
| 4 Claim audit | Split it. Preliminary results are audited like a paper (numbers against the published version, what they license). The prospective part gets the **plan audit** below. |
| 4a Baselines | Replaced by the **positioning audit** below. |
| 5 Bibliography | Unchanged: every entry. |
| 6 Write | The form below, not the twelve headings. `check-review-form.py` does not apply. |
| 7, 7b Annotate, proofread | `refs-corrected.bib` yes. Line edits only on text that will survive: if the document must be cut, proofread after the cut. |
| 8 Refute | Unchanged and not optional. |

## The plan audit

There is no headline number to recompute. What is recomputed is the plan. An unaided reviewer
already checks that hypotheses are falsifiable, that the timeline and the budget add up and
that each risk has a fallback. Do those, and add the ones that get skipped:

- **Premises stated as facts.** A premise can be a fact in the introduction or the overview
  figure and "not yet tested" two chapters later. Find the result that would count against
  the hypothesis, and the planned response to each outcome.
- **Identification.** Count the conditions. Does the design vary the factor that is claimed
  to explain the outcome independently of the factors it travels with? State the n behind
  every planned correlation or validation.
- **Does the phenomenon exist at the planned scale?** Compare the planned scale with the
  closest prior work and with the student's own preliminary work. Look for a pilot, and when
  it happens.
- **Named resources.** Models, datasets, checkpoints and what they release; the source of the
  compute. "Open trajectories" or "published reports" without a name is a finding.
- **Work with a term but no cost.** Generated data, API judging, annotation, baselines to
  re-implement. Recompute every stated total from its assumptions first.
- **What waits on what.** Which objective needs the output of another, what could start
  early, and what the last term holds.
- **A core path.** Count arms, controls and baselines. Is there a subset that makes a thesis
  by itself, with the rest marked as extensions?
- **Fallbacks that change the cause.** Usual absences in the risk table: the field moves
  faster than the plan, the effect does not survive a change of scale, a data artifact the
  plan rests on turns out invalid.
- **Readiness.** Which skills the preliminary work demonstrates, and which the plan needs for
  the first time. For jointly authored preliminary work, what is the student's own and what
  is specific to this thesis.

## The positioning audit

A proposal's novelty rests on how it describes four or five neighbouring papers. Read them.

- **Fetch the full text of the closest works, not the abstracts.** For each: what the
  proposal says the paper did, against what it did (design, scale, what was held constant).
- **Read their appendices for results on the proposal's own hypothesis.** A negative result
  on the outcome the thesis is built around can sit in an appendix of a paper the proposal
  cites several times for something else.
- **Read their related-work sections.** They are the cheapest source of what the proposal is
  missing, and they complement the gap sweep.
- **Recent preprints move.** Titles change between versions and published versions appear:
  the arXiv comment field says so.
- **A corrected novelty claim usually sharpens the contribution.** Say what remains new once
  the description is right.

## Readers and length

- The committee includes people outside the subfield. List the terms used without a gloss,
  ask for one concrete example of each new object, and check whether the introduction raises
  a question that is only answered chapters later.
- For a page limit, give a cut plan: pages per chapter now and as a target, one row per
  operation with the pages it saves, summing to the target. The usual sources are the same
  list written several times (gaps, objectives, contributions), a conclusion that restates,
  and published preliminary work described at full length.

## Form of the deliverable

Unless the advisor asks otherwise:

1. **General feedback, two pages at most**: *Overall* (does it hold, what remains); *What is
   solid* (about the project); *What needs attention* (six points at most, each pointing to
   an item section); *Before submitting, in order*.
2. **Specific items**, numbered within lettered sections: length; literature (cited work to
   correct, as *where / in the proposal / in the paper*; missing work, as *reference / why it
   matters here*; bibliography entries); gaps in the plan that can be closed quickly; clarity
   for outside readers; schedule, budget and risks; language and organisation; mechanical
   fixes.

Write it to `feedback-<YYYYMMDD>.md`, render it with `md2pdf --review --no-toc`, and check in
the PDF that the general feedback ends by page 2.

**No scores and no recommendation.** The document is addressed to the student, in the
language of the proposal, and every weakness comes with a way to close it. If the advisor
wants a verdict on readiness, give it to the advisor, outside the document.

Keep for the advisor, outside the document: what could not be verified, and anything the
sources show about how the text was produced.

## Traps

- **Source comments are evidence.** Read every comment block at the top of the chapter files
  and every `TODO`/`CHECK`. They hold budget assumptions, design decisions left for
  confirmation and open checks, and each usually maps to something missing from the text.
- **Chapters written at different times contradict each other** about the same cited paper.
- **"Not budgeted" is not "not costed".** Work can have a term in the schedule and no cost.
  Say which.
- **Item ids must not collide with the proposal's own labels** (its criteria C1 to C4 against
  the review's items C1 to C12).

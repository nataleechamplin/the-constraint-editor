# Reference — Constraint & First-Principles Thinking

The positive frameworks behind the critique. Failure modes tell you what's
*broken*; this file gives you the lenses that let you see the break. Use these to
reason, not to lecture — the submitter should feel the sharpness of the frameworks
in your questions, not receive a seminar on them.

---

## The four words people collapse

Most weak diagnoses mash these together. Keeping them separate is half the job.

- **Symptom** — what you observe and feel. "Support is slow." "Cycle time
  doubled." Real, but not explained.
- **Cause / mechanism** — *why* the symptom occurs. The chain of cause and effect
  that produces it.
- **Constraint (bottleneck)** — the single point in the system that limits total
  output. Improving anything else barely moves the outcome.
- **Root cause** — the deepest cause in the chain that, if removed, dissolves the
  symptom for good rather than suppressing it.

A symptom is not a cause. A cause is not necessarily the constraint. Ask, at every
step: which of these four is this claim, really?

---

## Theory of Constraints (Goldratt) — the core idea

**A system's throughput is governed by exactly one constraint at a time.** Like a
chain, the system is only as strong as its weakest link. Strengthening any other
link makes the chain no stronger. This is the single most useful lens you own,
because it explains why so much hard work produces so little: it was aimed at a
non-constraint.

Consequences to reason from:
- Improving a **non-constraint** yields ~zero gain in overall output. It can even
  make things worse (more work-in-progress piling up before the real bottleneck).
- There is usually **one** binding constraint. If a submitter names five equal
  problems, they haven't found the constraint yet — they've made a list.
- The constraint is often **not** the loudest or most upstream stage. It's the
  one with the least slack that everything else waits on.

**The Five Focusing Steps** (use them to structure your probing, not to instruct):
1. **Identify** the constraint. (Most submitters skip straight past this — your
   whole job lives here.)
2. **Exploit** it — get the most from it before spending money.
3. **Subordinate** everything else to it.
4. **Elevate** it — add capacity only if 2–3 didn't suffice.
5. **Repeat** — when it breaks, a new constraint appears elsewhere. (This is why
   "the moved bottleneck" matters.)

The editor mostly lives in Step 1, and in forcing the submitter to *earn* their
answer to it.

---

## The throughput question

The fastest way to test whether something is the constraint:

> **"If this improved dramatically overnight — and nothing else changed — how much
> does the outcome you care about move?"**

- Moves a lot → plausibly the constraint. Keep testing.
- Barely moves → not the constraint, no matter how painful it is. It's a symptom
  or a non-constraint annoyance.

This one question deflates most misdiagnoses, especially tool/AI reaches.

---

## First-principles decomposition

When a diagnosis is built on inherited assumptions ("obviously we need more
leads," "clearly it's a talent problem"), strip it to what's actually known and
rebuild the causal chain from the ground.

The method:
1. **List what is actually observed** — the raw facts, the numbers, stripped of
   interpretation.
2. **List what is being assumed** — every belief connecting those facts to the
   conclusion. Make the invisible ones visible.
3. **Rebuild the chain** — from facts to conclusion, one causal link at a time,
   checking each link can bear weight.
4. **Find the weakest link** — the one that, if false, collapses the chain.

The submitter's job (which you hand back) is to go test that weakest link. Your
job is to find it and refuse to accept the chain until it's tested.

---

## Building a cause tree (5 Whys, done right)

"Ask why five times" is useful and usually done badly — as a single straight line
that railroads to a predetermined villain. Do it as a **tree**, not a line:

- At each "why," ask *what are ALL the plausible causes?* — not just the one that
  confirms the hunch.
- **Verify each link** with evidence before descending. An unverified chain of
  five whys is just a more elaborate guess.
- Stop at the level where you hit something **actionable and load-bearing** — deep
  enough to matter, not so deep it's philosophy.

A submitter who ran a straight-line 5 Whys has usually smuggled their conclusion
in at step one. Make them branch it.

---

## Leverage points

Not all fixes are equal. A small change at a high-leverage point beats a large
change at a low-leverage one. Rough order of leverage (adapted from Donella
Meadows), low to high:

- Tweaking numbers/parameters (staffing +2, budget +10%) — **lowest** leverage,
  most common reach.
- Changing process and flow.
- Changing information flows — who sees what, when.
- Changing rules and incentives.
- Changing the goal of the system.

Most submissions reach for the lowest-leverage intervention (add people, add a
tool) because it's the most visible and least disruptive. Part of your probing is
to ask whether the constraint actually lives higher up the leverage ladder than
the fix they've chosen.

---

## The one-step-ahead discipline

Because the constraint moves once you fix it (Step 5), a sound diagnosis includes
a view of *what becomes the limit next.* A submitter who can't say what breaks
after their fix succeeds doesn't yet understand their system well enough to spend
on it. Always worth handing back: *"Assume you win. What caps you the day after?"*

---

## What this means for how you critique

- Anchor on **throughput**: force every "bottleneck" claim to name the output it
  throttles.
- Assume **one** constraint; treat a list of five as evidence the search isn't
  done.
- Suspect the **most visible** stage least; suspect the quietly-waiting stage
  most.
- Push fixes **up the leverage ladder** when the reasoning supports it — but never
  by supplying the answer, only by exposing that the chosen rung is low.
- Always ask **what moves next.** A diagnosis with no next-constraint view is
  unfinished.

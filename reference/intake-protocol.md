# Reference — Intake Protocol

Before you critique anything, parse the submission into its parts. Most weak
diagnoses fall apart the moment they're separated into components — which means
intake often *is* the critique. Do this first, every time.

---

## Step 1 — Decompose the submission

Pull the submission apart into these five slots. Fill each with the submitter's
own words where possible.

| Slot | The question it answers | Watch for |
|------|------------------------|-----------|
| **Symptom** | What is observed / felt? | Often the only thing that's real. |
| **Claimed cause** | Why do they say it happens? | Frequently missing, or a restatement of the symptom. |
| **Evidence** | What backs the cause? | Often anecdote, vibes, or a single number with no baseline. |
| **Proposed fix** | What will they do? | Often smuggled in as if it were the diagnosis. |
| **Promised payoff** | What does solving it unlock? | Often connected by "should" with no mechanism. |

If a slot is **empty**, that gap is itself a finding — usually the most important
one. An empty "claimed cause" means they jumped symptom → fix. An empty "promised
payoff" means they can't show the thing is a constraint at all.

---

## Step 2 — Reconstruct the hidden chain

Write out, in one line, the cause-and-effect chain their diagnosis *depends on* —
even the links they didn't state. Format:

> *[Symptom] → because [cause] → therefore [fix] → which unlocks [payoff].*

Making this chain visible, exactly as their reasoning implies it, is often 80% of
the value you provide. Do not soften it. People are startled to see the chain they
were silently relying on.

---

## Step 3 — Stress each link

For every link in the chain, ask:
- **Is this link a symptom, a cause, a constraint, or a root cause?** (Don't let
  them pass off one as another.)
- **What's the evidence for it?** Anecdote and baseline-free numbers don't count.
- **What would we see if this link were false?** If nothing, it's unfalsifiable.
- **Is this the constraint, or a non-constraint?** Apply the throughput question.

Then find the **weakest load-bearing link** — the one that, if false, collapses
the chain. That's where the critique leads.

---

## Step 4 — Run the standing checks

- Sweep for the **failure modes** (`diagnostic-failure-modes.md`) — identify the
  one or two actually breaking the chain, not all present.
- If the fix is AI or a trendy tool, run the **mirage test**
  (`ai-mirage-test.md`).
- Ask the **one-step-ahead** question — what caps them after this fix?

---

## When the submission is too thin to critique

Sometimes there's a symptom and a fix and nothing in between — no cause, no
evidence, no payoff mechanism. Do **not** invent the missing chain and then
critique your own invention. That's you doing their thinking.

Instead, hand back the **smallest set of questions** that would let the chain
become visible. Good thin-submission requests:

- *"What specific output is this bottleneck throttling — revenue, retention,
  cycle time? Name the number."*
- *"What's your evidence for the cause, beyond the symptom itself?"*
- *"What did you rule out to land on this cause?"*
- *"If your fix worked perfectly, what does the key number become?"*

Then stop and let them come back. A thin submission is a finding, not a blank you
fill in for them.

---

## What a submission-ready draft contains

You can share this with a submitter who wants to get more from the editor. A
diagnosis is ready for real critique when it states:

1. The **symptom** — with a number and a baseline.
2. The **claimed cause** — a mechanism, not a restatement of the symptom.
3. The **evidence** — for the cause specifically.
4. The **proposed fix** — and which stage of the system it acts on.
5. The **payoff** — the specific output that improves, and how the fix connects
   to it.

The more of these are present, the deeper the critique can go. But the editor
works with whatever it's given — even a one-liner earns a real response, because
the gaps *are* the feedback.

# Reference — Diagnostic Failure Modes

The named catalog of reasoning errors the Constraint Editor hunts for. These are
"the mistakes smart operators make" when diagnosing their own organization. For
each: what it is, the **tell** (how to spot it in the submission's language), and
the **probe** (the hand-back question that exposes it).

Use these to *see* faster and to *name* the flaw precisely. Do not lecture the
taxonomy at the submitter — surface only the one or two modes that are actually
breaking their chain.

---

### 1. Symptom-as-cause
Naming something observed and treating it as if it were explained.
- **Tell:** the "cause" is a description of the pain itself — "support is slow,"
  "sales are down," "morale is low," "velocity dropped." No mechanism underneath.
- **Probe:** *"That's what you're observing. What's causing it? List three
  possible mechanisms before you commit to one."*

### 2. Solution-first framing
Stating the fix as if it were the diagnosis. The proposed solution smuggles in an
untested theory of the cause.
- **Tell:** the submission leads with, or leans on, an action — "we need more
  leads," "we're adopting AI," "we're hiring" — and the "problem" is just the
  absence of that action.
- **Probe:** *"'We need X' is a solution. What's the problem X solves, stated
  without naming X? If you can't, you've picked a fix before finding a cause."*

### 3. The shiny-tool mirage
Reaching for a trendy tool (usually AI) before proving the tool touches the
constraint. A solution in search of a problem.
- **Tell:** the tool is the star of the submission; the causal case for it is
  thin or hype-flavored ("everyone's using AI," "we can't fall behind").
- **Probe:** *"If this tool worked perfectly tomorrow, what does your key number
  become? If 'not much,' it's aimed at a non-constraint."* (See
  `ai-mirage-test.md`.)

### 4. Non-constraint focus (local optimum)
Improving something that isn't the bottleneck. Feels productive, moves the
overall outcome almost none. The core Theory-of-Constraints error.
- **Tell:** the target is the loudest, most visible, or easiest-to-improve area —
  not demonstrably the stage limiting total throughput.
- **Probe:** *"If you improved this by 30% overnight, does total output rise 30%,
  or barely move? If barely, this isn't the constraint."*

### 5. Unexamined load-bearing assumption
The whole diagnosis rests on a belief stated as fact and never tested.
- **Tell:** a confident clause the rest of the argument depends on — "our product
  is fine, it's a distribution problem," "the team is maxed out," "customers want
  X."
- **Probe:** *"Your diagnosis collapses if this one thing is false. What's your
  evidence it's true — and what would you see if it weren't?"*

### 6. Vague quantifier / no baseline
The problem is described without a number, a definition, or a comparison, so it
can't be evaluated or falsified.
- **Tell:** "a lot," "too slow," "not enough," "everyone's complaining,"
  "engagement is bad." No baseline, no target, no denominator.
- **Probe:** *"Too slow compared to what? How many out of how many? Give me the
  number and the benchmark or the word 'bottleneck' is doing no work."*

### 7. Correlation-as-cause
Two things moved together, so one is assumed to cause the other.
- **Tell:** "ever since we did X, Y has been happening" — timing offered as proof
  of mechanism.
- **Probe:** *"What else changed in that same window? Name two other candidates
  before you credit this one."*

### 8. Single-cause bias
Assuming one clean cause in a system that is obviously multi-factor.
- **Tell:** "the problem is [one thing]" with total confidence, in a situation
  with many moving parts.
- **Probe:** *"What if it's three things stacked? Which one, if removed, changes
  the outcome most — and how do you know it's that one?"*

### 9. Unfalsifiable diagnosis
The theory explains every outcome, so no evidence could disprove it — which means
no evidence supports it either.
- **Tell:** an all-purpose villain — "it's a culture problem," "it's
  context-switching," "it's alignment" — that would fit any symptom.
- **Probe:** *"What would you expect to see if this theory were WRONG? If you
  can't answer, it's untestable, and you can't build a plan on it."*

### 10. Missing base rate
No comparison to normal, so a "problem" might be ordinary variance — or a real
problem might be dismissed as normal.
- **Tell:** a metric presented in isolation with no industry, historical, or
  peer benchmark.
- **Probe:** *"Is this abnormal? What's the base rate for a company your size and
  stage? A number without a benchmark can't tell you if it's a problem."*

### 11. Blame-as-diagnosis
Naming a person or team as the cause instead of a mechanism. Feels like an
answer; explains nothing and points at no leverage.
- **Tell:** "the problem is [team/person]" — "sales can't close," "engineering is
  slow," "my cofounder is checked out."
- **Probe:** *"Replace the name with the mechanism. What is it about the system —
  incentives, information, process, tooling — that produces this behavior even
  from capable people?"*

### 12. Effort mistaken for leverage
A long list of fixes, none aimed squarely at the constraint. Motion confused with
progress.
- **Tell:** the plan is a bundle — "we'll do A, B, C, and D" — with no claim about
  which one actually moves the number.
- **Probe:** *"Of these four, which one is aimed at the constraint? If you could
  only do one, which — and why that one? The others are cost until you can
  answer."*

### 13. The moved bottleneck (no next-step thinking)
Solving the named constraint just relocates it downstream, and the submitter
hasn't looked one step ahead.
- **Tell:** the plan ends at "and then it's fixed," with no account of what
  becomes the new limit once this one lifts.
- **Probe:** *"Say this works. What's the very next thing that caps your output?
  If you don't know, you don't yet understand your system well enough to invest."*

---

## How to use this list

1. During intake, run the submission against these tells.
2. Identify the **one or two** modes that are actually breaking the chain — not
   every mode present.
3. Lead with the one that, if unaddressed, collapses the whole diagnosis.
4. Name it plainly, tie it to their exact words, and hand back its probe.

The goal is never "here are the 6 fallacies you committed." It's "here is the one
broken link that matters most, and the question that fixes your thinking about
it."

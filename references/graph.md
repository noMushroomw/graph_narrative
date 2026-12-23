# Building the graph

Use the smallest private representation that preserves the argument. One useful record is a claim with a source locator, its direct parents, the role of each parent, the local actions and the first consumer of the result. A locator can be a paragraph plus distinctive phrase, a figure panel, or a file, declaration and equation. No serialization is required.

## Build and merge

Read the opening, target and actual support, including definitions in appendices. For very long material keep a section index with local names, public outputs, outstanding inputs and corrections. Resolve cross-references against the original. Merge only claims with matching objects, units, conditions, polarity and evidential status. Repetition under a different assumption is often a new branch.

Split a node at a new witness, case split, change of representation, reversed inequality, or separately applicable conclusion. Split the work inside a node when a reader could do one part and miss another. Keep a single calculation together when splitting would bury the reason. A useful action can be tested by asking which expression or decision changes, where it changes, and what warrants that change.

Use different relations for a supporting reason, a prerequisite for understanding, a condition restricting scope, an illustration, an elaboration and a contrast. Internal dependencies point from inputs to uses. For multiple parents mark which are needed together, which are sufficient alternatives, and which merely contribute evidence. Preserve mixed cases such as a shared prerequisite and a choice between two routes. Do not infer independence from multiplicity.

## Check the direction of an inference

A process that predicts an observation and an argument from that observation back to the process have different warrants. Identify what the observation constrains, which assumption permits the reverse step and which alternatives remain possible. Evidence consistent with a mechanism need not identify it uniquely. In a proof, distinguish reversing an equality from using the converse of an implication.

For example, a failed validation can explain why a record is absent from an export. Absence alone cannot establish that validation failed if a later filter can also remove records. A log of the validation result can distinguish those explanations. Only use such a log if the source supplies it.

## Test the join

Name the target first. A definite conclusion states the result. A conditional one states what must hold. An open one says what the evidence settles and what is still missing. A single question may need all three kinds of answer.

- **Together (AND).** Hold the other inputs fixed and ask whether losing this one would break the argument. A result about one sample and an assumption linking it to the population do different jobs.
- **Alternative routes (OR).** Each route must establish the same target under its stated conditions. Show any common prerequisites separately. For a shared estimate A followed by either B or C, the structure is `A AND (B OR C)`.
- **Evidence set.** Several observations can support an account while leaving sufficiency and independence undecided. Name what each observation contributes. Keep the claim no stronger than the source.

A missing premise remains a gap. If the author takes the step anyway, attribute it and explain what would make that step valid.

## Dense AI answers, decisions and long sources

### Track scope as carefully as facts

For a claim that might change a decision, privately record who made it, where, the object and comparison, the metric including its denominator, the time window, what was held fixed, and the exception or condition that would reverse the decision. Record which parts are observed, computed, inferred, proposed or still missing. Keep just the fields that matter for this source.

Look for a late correction to an early number, a change from eligible cases to all arrivals, a pilot with a different staffing level, or a switch between a model variable and the measured outcome. Reopen both locations. State how the correction changes downstream conclusions. For a calculation, show the operands with their common units and say why they can be combined.

A correlation, a predictive readout and an intervention answer different questions. Preserve selection rules and uncertainty. If two factors changed, a before/after comparison alone cannot identify their separate contributions. If the text recommends a rollout, give the actual threshold, whether the evidence clears it, and what remains unknown. Label your own recommendation as an inference.

### Worked compression

Suppose the source says a new queue cut the median wait for completed tickets from 12 minutes to 8, a second operator joined the same day, abandoned tickets were excluded, and the author proposes rollout only if the abandonment rate stays flat. Later it states that no abandonment counts were collected.

A compact explanation can read as follows.

> The pilot leaves the rollout decision open. Completed tickets had a four-minute lower median wait, but staffing increased at the same time, so the queue's own effect is unknown. The proposed rollout also requires a stable abandonment rate. Excluding abandoned tickets from the wait calculation tells us nothing about that rate, and the pilot never counted them.

The four-minute difference is arithmetic. The staffing change limits attribution. The missing count blocks the author's decision rule. Each plays a different role.

### Nonlinear or conflicting accounts

Separate event order from reasoning order. Put the reader at the decision or unresolved question, then supply the needed facts in dependency order. Return to chronology when timing itself supplies the reason. Preserve distinct speakers and versions of a claim. Explain a disagreement by pointing to the incompatible premise or definition. If evidence cannot resolve it, report both positions and stop there.

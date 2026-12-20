# Example: why 1900 was not a leap year

This example shows a chain of reasons with a definite conclusion, a rejected alternative joined by contrast, two premises that are needed together (an AND group) and are therefore told as joint siblings, a weak reason that stays outside the formula of its claim, and pruning of a correction, a side remark, and a closing restatement.

## Question

Why was 1900 not a leap year when 2000 was?

## Input: a dense draft answer

The Gregorian calendar skips century years. Actually, that is not quite right: century years are skipped unless they are divisible by 400. 2000 was divisible by 400, so it was a leap year, while 1900 was divisible by 100 but not by 400. People born on February 29 usually celebrate on February 28 or March 1 in common years. The Julian calendar added a leap day every four years, giving an average year of 365.25 days, while the tropical year, measured from one March equinox to the next, is 365.2422 days to four decimal places. The difference, 0.0078 days per year, adds up to 3.12 days every 400 years. By 1582 the March equinox fell on March 11, ten days earlier than in the fourth century, when it fell on March 21. This mattered to the church because the date of Easter is computed from the March equinox. The reform of 1582 under Pope Gregory XIII introduced the century rule. With 97 leap years in every 400, the average year is 365.2425 days, which leaves an error of 0.0003 days per year, so the calendar gains a full day only after more than 3,000 years. So, in short, the century rule exists to correct the drift.

## Output

1900 was not a leap year and 2000 was because the Gregorian calendar keeps the leap day in a century year only when the year is divisible by 400, a rule introduced to stop the older Julian calendar from drifting against the seasons. The explanation has three stages: why the Julian calendar drifted, how the Gregorian century rule corrects the drift, and what the rule says about 1900 and 2000.

The Julian calendar drifted because its average year was slightly too long. The Julian calendar added a leap day every fourth year without exception, so its average year was 365.25 days. The comparison also needs the length of the seasons, the tropical year, the time from one March equinox to the next, which lasts 365.2422 days to four decimal places. It follows that the Julian year was too long by 0.0078 days, an excess that adds up to 3.12 days every 400 years, so the March equinox arrived earlier and earlier in the calendar. For example, by 1582 the March equinox fell on March 11, ten days earlier than in the fourth century, when it fell on March 21.

The Gregorian reform corrected the drift by removing three leap days every 400 years. Because the Julian year ran 0.0078 days too long, the reform introduced in 1582 under Pope Gregory XIII kept the leap day every fourth year but made century years an exception, which the Julian rule never had: a century year is a leap year only when it is divisible by 400. In numbers, the rule leaves 97 leap years in every 400 instead of 100, so the average year becomes $365 + 97/400 = 365.2425$ days.

Applied to the two years in the question, the rule gives opposite answers. It follows that 1900, which is divisible by 100 but not by 400, was a common year, while 2000, which is divisible by 400, was a leap year. So the difference between the two years comes from the century exception, and the exception exists because the Julian calendar drifted.

### Structure

```mermaid
graph TD
  Q["Question: why 1900 common, 2000 leap"]
  subgraph S1["Stage 1: the Julian calendar drifted"]
    N2["Julian year averages 365.25 days"]
    N1["Tropical year lasts 365.2422 days"]
    N3["Calendar gains 3.12 days per 400 years"]
    N4["Equinox on March 11 by 1582"]
  end
  subgraph S2["Stage 2: the Gregorian century rule"]
    N6["Century years leap only if divisible by 400"]
    N7["97 leap years per 400 years"]
  end
  subgraph S3["Stage 3: applying the rule"]
    N9["1900 common, 2000 leap"]
  end
  C["Conclusion: century exception corrects Julian drift"]
  Q -->|needs| N1
  Q -->|needs| N2
  N1 -->|supports, AND| N3
  N2 -->|supports, AND| N3
  N4 -.->|example| N3
  N3 -->|supports| N6
  N2 -.-|contrast| N6
  N7 -.->|elaborates| N6
  N6 -->|supports| N9
  N9 -->|supports| C
  classDef q fill:#e3f2fd,stroke:#1976d2
  classDef c fill:#d4edda,stroke:#28a745
  class Q q
  class C c
```

Left out: the error that remains in the Gregorian calendar (0.0003 days per year, so a full day only after more than 3,000 years), and why the church cared about the date of the equinox (Easter is computed from it).

## How the graph was built

This section is for inspection. The skill keeps Steps 1 to 4 internal and does not show them to the reader. The rules applied here are in the reference files [graph.md](../references/graph.md), [pruning.md](../references/pruning.md), [ordering.md](../references/ordering.md), and [writing.md](../references/writing.md).

Reader and conclusion. The target reader is an adult who knows what a leap year is but not how the calendar rules arose. The conclusion is definite, since the reasoning establishes it without a condition or a gap.

Nodes. N1, premise: the tropical year lasts 365.2422 days. N2, premise: the Julian calendar adds a leap day every fourth year, so its average year is 365.25 days. N3, inference: the Julian year is too long by 0.0078 days, which adds up to 3.12 days every 400 years. N4, evidence: by 1582 the equinox fell on March 11 instead of March 21. N5, premise: Easter is computed from the March equinox. N6, inference: the Gregorian rule makes a century year a leap year only when it is divisible by 400. N7, inference: the rule leaves 97 leap years in 400, an average of 365.2425 days. N8, caveat: the remaining error is 0.0003 days per year. N9, inference, one node for a case analysis: 1900 is a common year and 2000 is a leap year. N10, side remark: birthdays on February 29. N11, reviewing: the closing restatement. C, conclusion. The draft's first claim, that every century year is skipped, was corrected in the next sentence, so only the corrected version enters the graph, inside N6. All nodes except N11 are advancing. The input is a draft answer with no outside source behind it, so the nodes carry no anchors.

Edges. Strong: N1 supports N3, N2 supports N3, N3 supports N6, N6 supports N9, N9 supports C. Weak: N4 is an example of N3, N5 supports N6, N7 elaborates N6, N8 elaborates N7. Contrast, with no strength: N2 and N6. Q has needs edges to the background nodes N1 and N2. N10 has no edge and is deleted when the edges are drawn.

Combination. N3 has two supports edges, from N1 and N2, and they form one AND group: in a case where the Julian year is 365.25 days but the tropical year is also 365.25 days, N3 fails, so N1 cannot be dropped, and the same case with the roles exchanged shows that N2 cannot be dropped either. N6 has two supports edges, from N3 and N5. The drift N3 justifies a correction by itself, so it forms the single group of N6, a group of one member. N5 only says why the church cared and adds nothing that N6 needs, so its edge is weak and it stays outside the formula of N6, in no group and no evidence set. The formula of N6 is N3.

Pruning. The trunk is C and its ancestors along strong supports and prerequisite edges: N9, N6, N3, N1, N2. The branches are N4, N5, and N7, each joined to a trunk node. N8 is joined only to the branch N7, so the path filter deletes it and it goes to the closing line. The review filter deletes N11, a restatement after the conclusion. The removal test takes candidates one at a time, starting with nodes whose outgoing edges are all weak: N5 leaves the conclusion intact and the reader's understanding unaffected, so it is deleted and goes to the closing line; after reevaluation, N4 and N7 each change what the reader understands, so they stay. N5 lies outside the formula of N6, so the protection of the removal test does not cover it. N3 is protected throughout as the one member of the group of N6, with a strong supports edge, and N1 and N2 are protected as members of an AND group whose target is kept. With three branches the effective count rule is not needed. No node is a bookkeeping step, no premise sends strong edges to more than half of the other trunk nodes (N1 and N2 each reach only N3 of five), and C receives a single strong supports edge, from N9, so it has no siblings; there is therefore no standing assumption.

Order. N1 and N2 have no ordering predecessors; N2 comes first because the draft states it first. N2 and N1 each have a strong supports edge into N3, share no edge, and neither reaches the other, so they are siblings at N3, each forming a line of one node. Their edges lie in the same AND group, so they are joint siblings, and with two lines the second is introduced by a transition that presents it as a further item the comparison needs: "The comparison also needs the length of the seasons". The example N4 comes right after N3. After N4 the next trunk node N6 is introduced by the edge from N3, the node N4 hangs on, which is supports, and its sentence recalls the excess of 0.0078 days that N3 states, so that the reader sees the relation from the content. In the same way, after the branch N7 the next trunk node N9 is introduced by the edge from N6, the node N7 hangs on, which is supports, and its sentence recalls the divisibility rule that N6 states. No node receives three or more strong edges, so there is no junction recap. The first sentence of each paragraph is a preview, and C is told once at the end of the last paragraph, since no branch of C was kept.

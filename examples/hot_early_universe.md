# Example: evidence that the universe was once hot and dense

This example shows a definite conclusion supported by three independent lines of evidence, the case in which no single reason is necessary on its own. The three reasons form three OR groups, each judged with the other groups set aside, and they are told as three alternative sibling lines joined by an announcement and enumerating transitions, followed by a junction recap; a contrast branch completes the example.

## Question

What is the evidence that the universe was once hot and dense?

## Input: a dense draft answer

The cosmic microwave background, found by Penzias and Wilson in 1965, arrives equally from every direction, and the COBE satellite measured its spectrum as a blackbody at 2.725 kelvin. Such a glow is what a universe that was once hot, dense and opaque would leave behind once it had cooled. In the 1950s the main rival, the steady state theory, held that the universe had no hot beginning, and it gave no natural account of this radiation. Hubble reported in 1929 that distant galaxies have redshifts that grow in proportion to their distance; a redshift is the stretching of light from a receding source to longer wavelengths, by an amount that grows with the speed of recession. So galaxies are moving apart as in a uniformly expanding universe, and run backward, the matter was once closer together, denser and hotter. Nuclear reactions in the first minutes of a hot, dense universe would have turned about a quarter of the mass of ordinary matter into helium 4, along with a small, predictable trace of deuterium, and measurements of the oldest gas find close to a quarter helium and the predicted deuterium. None of this tells us what, if anything, came before the first moments. All in all, the evidence points to a hot, dense early universe.

## Output

The universe was once hot and dense, a conclusion reached independently by three lines of evidence. The evidence comes in three stages: the microwave glow that fills space, the expansion revealed by the redshifts of galaxies, and the amounts of the lightest elements.

Space is filled with a uniform glow left over from a hot early phase. The first line of evidence is this glow: in 1965 Penzias and Wilson detected microwave radiation arriving equally from every direction, and the COBE satellite later measured its spectrum as a blackbody at 2.725 kelvin. It follows that this radiation is the cooled glow of a time when the universe was hot, dense and opaque, because a blackbody glow filling all of space is what such a phase leaves behind once it has cooled. By contrast, the steady state theory, the main rival in the 1950s, held that the universe had no hot beginning and gave no natural account of this radiation.

The galaxies are moving apart, so the universe was denser in the past. The second line of evidence comes from the light of distant galaxies, read through its redshift: light from a receding source is stretched to longer wavelengths by an amount that grows with the speed of recession. With this in place, the finding Hubble reported in 1929 can be read: the redshifts of distant galaxies grow in proportion to their distance. It follows that galaxies recede at speeds proportional to their distance, the pattern of a uniformly expanding universe, and that running the expansion backward brings the matter closer together, making it denser and hotter.

The amounts of the lightest elements match what a hot early phase predicts. The third line of evidence starts from nuclear physics: if the universe was hot and dense, reactions in its first minutes would have turned about a quarter of the mass of ordinary matter into helium 4 and left a small, predictable trace of deuterium. With this prediction in place, the measurements can be compared with it: the oldest gas contains close to a quarter helium by mass and the predicted trace of deuterium. The leftover glow, the expansion, and the light elements are three separate lines of evidence, and they meet at a single claim. It follows that the universe was once hot and dense.

### Structure

```mermaid
graph TD
  Q["Question: evidence for a hot dense past"]
  subgraph S1["Stage 1: a leftover glow fills space"]
    N4["Uniform blackbody microwaves at 2.725 K"]
    N5["Cooled glow of a hot opaque phase"]
    N8["Steady state theory, no hot beginning"]
  end
  subgraph S2["Stage 2: galaxies are moving apart"]
    N1["Redshift: receding light is stretched"]
    N2["Redshift grows with distance"]
    N3["Expanding universe, denser in the past"]
  end
  subgraph S3["Stage 3: light elements match prediction"]
    N6["Predicted: quarter helium, trace deuterium"]
    N7["Measured abundances match"]
  end
  C["Conclusion: universe was once hot and dense"]
  Q -->|needs| N1
  N4 -->|supports| N5
  N8 -.-|contrast| N5
  N1 -->|prerequisite| N2
  N2 -->|supports| N3
  N6 -->|prerequisite| N7
  N5 -->|supports| C
  N3 -->|supports| C
  N7 -->|supports| C
  classDef q fill:#e3f2fd,stroke:#1976d2
  classDef c fill:#d4edda,stroke:#28a745
  class Q q
  class C c
```

Left out: what, if anything, came before the earliest moments, which this evidence does not address.

## How the graph was built

This section is for inspection. The skill keeps Steps 1 to 4 internal and does not show them to the reader. The rules applied here are in the reference files graph.md, pruning.md, ordering.md, and writing.md.

Reader and conclusion. The target reader is an adult with school physics who has heard of the Big Bang but not of the evidence for it. The conclusion is definite, since the three lines of evidence establish it without a condition or a gap.

Nodes. N1, premise: the definition of redshift. N2, evidence: redshifts grow in proportion to distance. N3, inference: the universe expands, so its matter was once denser and hotter. N4, evidence: the uniform microwave background with a blackbody spectrum at 2.725 kelvin. N5, inference: the background is the cooled glow of a hot, dense, opaque phase. N6, premise: the predicted helium and deuterium amounts for a hot early universe. N7, evidence: the measured amounts match the prediction. N8, premise: the steady state theory. N9, caveat: the evidence does not address what came before. N10, reviewing: the closing restatement. C, conclusion. All nodes except N10 are advancing. The input is a draft answer with no outside source behind it, so the nodes carry no anchors.

Edges. Strong: N1 is a prerequisite of N2, N2 supports N3, N4 supports N5, N6 is a prerequisite of N7, and N3, N5, and N7 each support C. Weak: N9 elaborates C. Contrast, with no strength: N8 and N5. Q has a needs edge to the background node N1. Combination. Each of N3, N5, and N7 would justify C on its own, so each forms an OR group of its own at C; no case exists in which two of them hold and C fails for want of the third, so the counterexample test puts none of them in an AND group. The strength rule judges each reason with the other OR groups set aside, which makes all three strong. Judged with the other routes present, removing any one of them would leave C standing, all three would be weak, and the trunk would contain only C.

Pruning. The trunk is C and its ancestors along strong supports and prerequisite edges: N3, N2, N1, N5, N4, N7, N6. The branches are N8, set against N5, and N9, joined to C. The review filter deletes N10. The removal test deletes N9, which leaves the conclusion and the reader's understanding intact, and it goes to the closing line; N8 stays because it shows what the background ruled out. C receives three supports edges of equal strength, so the protection of the removal test falls on N5, the one the draft states first.

Order. N3, N5, and N7 each have a strong supports edge into C, share no edge, and none reaches another, so they are siblings at C; their edges lie in three different OR groups, so they are alternative siblings, with three lines: N4, N5, and the branch N8; N1, N2, and N3; N6 and N7. No node reaches two of the siblings, so each line is told without interruption, and among the lines the draft's order decides: N4 comes first because the draft starts with it. Because there are three lines and they meet at C, the opening sentence, which names three lines of evidence, serves as the announcement, and each line opens with an enumerating phrase: "The first line of evidence" at N4, "The second line of evidence" at N1, and "The third line of evidence" at N6. Within the first line, N4 and N5 are joined by supports, and the contrast branch N8 follows N5; the move from N8 to N1 passes from the end of the first line to the start of the second, so the enumerating phrase is its whole transition, and the same holds for the move from N3 to N6. No premise sends strong edges to more than half of the other trunk nodes, and no premise has edges into two of the three lines at C, so there is no standing assumption, and no node is a bookkeeping step. C receives three strong edges, so it is a junction, and one recap sentence comes right before it. The first sentence of each paragraph is a preview, and C is told once at the end of the last paragraph, since the removal test left no branch of C.

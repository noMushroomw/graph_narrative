# Example: reading Darwin's chapter on natural selection

This guide follows one question through a complete chapter. The source map lets a reader revisit the passages behind the explanation.

## Question

What is Darwin's argument in Chapter IV that natural selection can produce new species, and where in the chapter is each step made?

## Input: a long human-written source

The whole of Chapter IV, "Natural Selection", of Charles Darwin, On the Origin of Species, first edition (1859), in the public domain text of Project Gutenberg, https://www.gutenberg.org/ebooks/1228. The chapter runs to about 15,700 words and is not reproduced here. It opens with a list of its topics and continues as running text with italic headings for Sexual Selection, Illustrations of the action of Natural Selection, On the Intercrossing of Individuals, Circumstances favourable to Natural Selection, Extinction, Divergence of Character, and Summary of the Chapter. The anchors below give a topic from the opening list or one of these headings, together with a short quotation, so that a reader can find each place in any edition.

## Output

Darwin argues that **one species can give rise to several when natural selection repeatedly favours different ways of making a living**. Small inherited differences can then grow as large as those separating recognised species. Chapter IV explains how this could happen. Darwin leaves the historical case for it to the evidence of later chapters.

### How the differences grow

1. **Selection preserves an advantage.** Individuals vary, and more are born than can survive. If a difference helps its bearer under local conditions, even slightly, that individual has a better chance of surviving and reproducing. Darwin calls this preservation of favourable differences and elimination of harmful ones *natural selection*. It can only work with differences that arise.

2. **Inheritance lets the gains accumulate.** Some offspring inherit the advantage. Further useful differences can build on it over many generations. Darwin imagines mountain and lowland wolves hunting different prey. Repeated selection for success in each setting could produce two varieties. Crossing where they meet could blend them, though different habitats or breeding seasons can keep varieties distinct even within one area.

3. **Why should the varieties keep diverging?** Darwin reports that a plot sown with several genera of grasses produced more plants and more dry herbage than a comparable plot with one species. He reasons that if descendants of one grass came to differ in similar ways, more of them could live on the same ground. A variant that exploits resources its relatives scarcely use can multiply where a close competitor would struggle. Selection can therefore favour further divergence.

4. **Varieties can acquire the rank of species.** In Darwin’s diagram, species A gives rise to two varieties. Each can vary again. In the next interval one produces a single modified variety and the other produces two. Even after 10,000 generations, the three surviving forms might count as varieties, subspecies or distinct species, depending on how much change has accumulated. The timing is hypothetical. Some lines never branch.

5. **Extinction can widen the gaps among survivors.** Close relatives often compete most fiercely because their needs overlap. As successful forms spread, their parent and intermediate forms may become rare and die out, leaving fewer living links between branches. Parent and descendant can both survive if they escape direct competition.

### Where to find each step in Chapter IV

| Step | Section and search phrases |
|---|---|
| 1. Selection | Opening, *Natural Selection* — “many more individuals are born” and “unless profitable variations do occur” |
| 2. Inheritance and persistence | *Illustrations of the action of Natural Selection* — “young would probably inherit” and “two varieties might slowly be formed”. *Circumstances favourable to Natural Selection* — “from haunting different stations” |
| 3. Divergence | *Divergence of Character* — “species in the process of formation”, “a greater number of plants” and “take the rank of species” |
| 4. Repeated branching | *Divergence of Character*, discussion of the diagram — “these two varieties be variable”, “a single line of descent” and “After ten thousand generations” |
| 5. Loss of intermediates | *Extinction* — “rarer and rarer” and “its nearest kindred”. *Divergence of Character* — “intermediate forms between the earlier” and “both may continue to exist” |
| Scope of the claim | *Summary of the Chapter* — “Whether natural selection has really thus acted” |

### How the steps fit together

```mermaid
flowchart TD
  V["A useful difference arises"] --> S["Its bearers are more likely to survive and breed"]
  C["More are born than can survive"] --> S
  S -->|repeated selection| A["Small advantages accumulate"]
  H["Offspring can inherit the difference"] --> A
  A --> D["Varieties can diverge"]
  N["Different ways of living let more descendants coexist"] -->|favours different traits| D
  D -->|enough inherited change| P["Several species can descend from one"]
  A -->|close competitors may be displaced| E["Intermediate forms may die out"]
  E -->|removes living links| G["Gaps between surviving branches become clearer"]
  D --> G
```

## How the graph was built

Selection and inheritance explain accumulation. The competition for different resources explains why descendants might diverge. Extinction can make a gap between branches more visible, so the graph keeps that effect separate from the process that creates the branches. The map links these steps back to Darwin's observations and hypothetical examples.

See [ordering branches](../references/ordering.md) and [building a source map](../references/writing.md).

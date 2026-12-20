---
name: graph-narrative
description: Use when an answer has three or more pieces of information that the reader must connect to understand it. Turn the content into a graph of atomic claims joined by typed relations, keep the line of reasoning that carries the conclusion, order it so that no claim is told before what it depends on, write a narrative in which every transition expresses a real relation between two claims, and close with a staged diagram. Detailed rules for each step are in the references folder.
---

# Graph Narrative

Status: experimental. Read "Limitations" at the end before relying on the output.

## Goal

The reader should come away able to say why the conclusion holds and to rebuild the argument without the text in front of them. Dense answers often state the right facts in a scattered order, which leaves the reader to assemble the line of reasoning alone. This skill assembles it first: it organizes the content as a graph of claims and relations, keeps the part of the graph that carries the conclusion, tells that part as a narrative in which each move from one claim to the next corresponds to a real relation between them, and appends the graph as a diagram so the reader can see the whole structure at once.

Use it when the answer contains three or more pieces of information that must be understood together, for example a technical explanation, a paper analysis, a comparison of options, a derivation, or a proof. Skip it for answers of one or two sentences, plain lookups, and casual conversation.

## Principles

Write for a named reader. Before anything else, decide who the answer is for, what they already know, and what they should be able to explain after reading it. When nothing indicates otherwise, take a reader who knows the field at the level of the question. Every later judgment, such as what counts as routine, how deep to go, and which step deserves an example, is made for this reader.

Find the answer first, then what it rests on. State the conclusion C in one sentence, and give it the type the evidence supports: definite, when the reasoning establishes it; conditional, when it holds only under a condition, which C then states; or open, when the evidence settles part of the question and leaves the rest undecided, which C then says. Never make a conclusion more definite than its evidence to tidy the story. From C, work backward to the claims it needs. When the conclusion has several parts, identify which part each observation supports. If the source moves from one part to another without giving a needed assumption, attribute the step to the source and name the missing link. Keep the same scope in the diagram.

Make every claim a node and every dependence an edge. Break the content into atomic claims. Join two claims $u$ and $v$ by a directed edge that reads "$u$ relation $v$", with one of six relations: supports ($v$ loses its justification if $u$ is false), prerequisite (a reader cannot parse $v$ without $u$), example, elaborates, contrast, and condition ($u$ states when $v$ holds). Every edge except contrast is strong, when $v$ would fail or could not be understood without $u$, or weak otherwise. When a claim has several reasons, say how they combine: reasons the claim needs together form a group, joined by AND; two or more groups are alternative routes, joined by OR, each sufficient under the stated assumptions; observations that the source offers in support, without establishing that any one of them suffices or how they combine, form an evidence set, which asserts neither sufficiency nor its absence. That routes or observations are independent is a further claim, kept only where the source states or argues it. Judge the strength of a reason with all other reasons of the claim set aside except its own group, so that a claim with three routes or three lines of evidence keeps all three.

Keep the line that carries the conclusion. The trunk is C together with every claim from which C can be reached along strong supports and prerequisite edges. Claims attached to the trunk by any other edge, and background the question needs, are branches, and everything else is deleted. Restatements and confirmations are the first to be deleted. Delete one claim at a time and ask again what the rest still needs, so that no supported claim loses its last reason and no needed condition disappears.

Look for a better concept. When several scattered steps are instances of one idea the source never names, such as a single map, an invariant, or a symmetry, that idea may enter as a new node from which the steps follow. Such a node is added content: mark it as added, verify that every step it explains really follows from it, and leave it out if it cannot be verified.

Tell nothing before what it depends on, and let every transition state a true relation. The source of every strong supports or prerequisite edge is told before its target; among the orders this allows, prefer the one in which consecutive claims share an edge. Every move from one told claim to the next expresses the relation on the edge between them, in its direction, and the content of the two sentences, beyond the connective alone, shows that relation. Two moves need no edge between the two claims themselves: moves around a branch, where the claim after a branch expresses its edge with the claim the branch hangs on, and a branch told just before that claim is entered as background for it; and separate lines that meet at one claim are joined with wording for alternative routes under OR, for further evidence in an evidence set, and for parts needed together under AND; words such as independent, alone, or on its own appear only where the source supports them. When two consecutive claims share no edge, change the order; never invent a transition to cover a missing edge.

Stay faithful to the source. When the content comes from a paper, an article, a transcript, or a document, anchor each claim to the place in the source it rests on, check every number, direction of effect, quantifier, and condition of applicability against its anchor, and use each definition and symbol in one sense throughout.

## Procedure

Steps 1 to 4 are internal and are not shown to the reader. Each step has a reference file with the detailed rules. For an answer drawn from a source, with more than about eight claims, or with several lines meeting at one claim, read the reference files for Steps 2 to 5 before writing; for a short answer the principles above suffice, but always read references/writing.md for the diagram and output.

1. Reader and conclusion: decide the target reader and state C with its type.
2. Graph: nodes, anchors, kinds, merging, relations, AND and OR groups, evidence sets, strength, and added concepts, in references/graph.md.
3. Pruning: the path filter, the review filter, the branch filter, the removal test, and an optional length rule for side remarks, in references/pruning.md.
4. Stages and order: standing assumptions, stages, the telling order, cycles, previews, and recaps, in references/ordering.md.
5. Narrative and diagram: paragraphs, transitions, the Mermaid diagram, the optional source map, and the output format, in references/writing.md.
6. Check: the core checks below, with the complete list in references/checks.md.

For a formal proof written for a proof assistant, also read references/formal_sources.md.

Several numbers in the reference files are suggestions that help a writer start: most answers read well with three to six stages, a claim usually takes one to three sentences, and each relation comes with example phrases. Depart from them whenever the content and the reader call for it. The relation behind each transition is the requirement.

## Core checks

Before answering, confirm each of the following, and return to the step it belongs to when one fails. Core checks 5 to 7 are items 7 to 9 of references/checks.md.

1. Coverage: every kept claim other than C belongs to exactly one stage, and every kept claim is told.
2. Faithfulness to the graph: the narrative states nothing that is absent from the graph.
3. Transitions: every move between consecutive told claims expresses a real edge with the right relation and direction, or, right after a branch, expresses the edge between the next claim and the claim the branch hangs on, or enters a branch told just before its claim as background for it, or joins two separate lines at the same claim with wording that matches AND, OR, or an evidence set.
4. Order: no claim is told before a claim it depends on; only the four kinds of preview listed in references/ordering.md, namely the opening sentence, the sentence naming the stages, the first sentence of each stage paragraph, and the announcement of a group of three or more lines, may announce a claim early.
5. Conclusion: the first sentence answers the question in wording that matches the type of C, without a type label, naming the condition of a conditional conclusion and the missing evidence of an open one, and the second sentence names the stages.
6. Combination: every claim with several reasons has them sorted into groups and evidence sets, the narrative presents them that way, and neither independence nor sufficiency, nor the lack of either, is asserted in the text or the diagram unless the source supports it.
7. Source: with a source, every number, direction, quantifier, and condition agrees with its anchor, every added claim is marked and verified, and a partial reading of the source is disclosed; without one, only an added concept is marked.

## Output

The answer opens with one sentence stating the conclusion and one sentence naming the stages. One paragraph per stage follows, each opening with the point of its stage, with C told in the last paragraph. A section titled "Structure" holds the Mermaid diagram. When the source was read only in part, or a cited result was expanded one level, one sentence says so, and if anything was removed that the user may want, a closing line titled "Left out" names it. Write in the language of the user's question. When the user asks for brevity, give only the conclusion, the stage sentence, the first sentence of each paragraph, that sentence when it applies, and the stage level of the diagram.

## Limitations

This skill has not been tested with human readers, so whether it improves comprehension is an open question. The strong or weak judgment is the least reliable step: in one check on part of a long technical article, the model that built the graph marked 22 of 48 edges strong, while three independent model judges marked between 5 and 9, with Cohen's kappa between 0.24 and 0.33 against the writer and between 0.64 and 0.74 among the judges, and most disagreements concerned claims backed by several pieces of evidence. The AND and OR groups and evidence sets were introduced for that case; they, the conclusion types, and added concepts have been checked only in small LLM-level runs, with models as writers, readers, and judges, never with human readers; evidence sets are the newest and otherwise untested, as are most rules beyond the bundled examples. In a small personal pilot on three long sources, the full procedure used roughly 2 to 10 times the output tokens of a plain rewrite. The source check compares claims with the text that was actually read; it cannot correct a summary that was wrong before the skill saw it, and it does not verify the source itself. The diagram uses Mermaid, which many chat clients and terminals do not render, and may be omitted there. The works this skill draws on are credited in the repository, https://github.com/noMushroomw/graph_narrative.

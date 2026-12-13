# Building the graph

This file details Step 2 of SKILL.md: how to break the content into nodes, how to state the conclusion, how to merge duplicates, how to draw and weigh the edges, how to say in what way several reasons combine, and when a new concept may be added. Nothing in this step is shown to the reader except through the narrative and the diagram.

## The target reader

Several rules below are judged for the target reader, the person the answer is written for, as read from the question and its context. Decide three things about this reader before building anything: what problem they are trying to solve, what background they already have, and what they should be able to explain once they have read the answer. When nothing indicates otherwise, take a reader who knows the field at the level at which the question is asked. What counts as routine, how deep to go into a cited result, and which step deserves an example are all decided for this reader.

## Nodes

Write down everything the answer needs to say as atomic claims and number them N1, N2, and so on. Four rules fix the granularity. A node holds exactly one claim. A continuous calculation or derivation with no new reason entering in the middle counts as one node, so it is not split into a chain of tiny steps. A cited theorem, definition, or outside fact gets its own node when the target reader would cite it by name in their own account of the argument, because such a fact is one the reader needs to see first; a routine fact that the target reader would use without mentioning it, such as a standard identity, a unit conversion, or a small interface lemma, is folded into the node of the step that uses it. A case analysis is one node, and each of its cases is a successor of that node.

Cited results also raise a question of depth. When the source hands its only nontrivial step to a cited result, so that its own text does little more than set up that result and assemble what follows from it, expand the cited result one level: read its own argument and break that argument into nodes as if it were part of the source, while every other cited result, including those that the expanded argument cites, enters by its statement only. Expand no further than one level. When the argument of the cited result cannot be read, keep the result as a single node and note that it was not expanded. The answer says which result was expanded, as the output format describes.

When the content comes from a source other than your own draft, such as a paper, an article, a transcript, or a document the user supplied, give each node an anchor: the place in the source the node rests on, written as the section or figure and a short quotation. A node drawn from several places lists each of them. A node you add yourself, such as a connecting node, a background definition the source does not state, or a concept introduced under the last section of this file, is marked as added and has no anchor. Record which parts of the source you actually read; if you read only part of it, or read a summary or paraphrase of it, note that as well. Anchors are internal and are not shown to the reader, except in the source map described in writing.md.

Each node carries two labels. The first is its kind: premise (a fact or definition the user supplied or that is standard), inference, evidence, example, conclusion, caveat, gap, concept, or bookkeeping. A gap node states that a piece of evidence the question needs is missing from the source, or that the available evidence fits more than one answer; it appears when the conclusion is open, as described below. A concept node is an organizing idea added under the last section of this file. A bookkeeping node is a step that exists only because of the way the source represents its objects, such as a change of indexing, a conversion between two notations or units, or the passage between an object and its encoding, and that the target reader would not write in their own account of the argument. A bookkeeping node takes part in every step like any other node, and the narrative tells it as a clause inside a neighboring sentence. The second label is its role: an advancing node produces new information that later nodes use, and a reviewing node only restates, checks, confirms, or rephrases something already said.

## The conclusion and the question

Two special nodes are added. The conclusion node C is the claim that answers the question. The question node Q stands for the user's question. Q is not a claim: it has no kind and no role, belongs to no stage, and is never told as a sentence of the narrative. Its only edges run from Q to the background nodes, meaning the definitions, notation, or context a reader needs before the reasoning starts. These edges have their own label, needs, read as "answering Q needs this node". A needs edge is not one of the six relations below: it carries no strength and takes no part in pruning or ordering.

C has one of three types, and the type is chosen by what the evidence supports. A definite conclusion states a claim that the trunk establishes. A conditional conclusion states a claim together with the condition under which it holds, inside the sentence of C itself, as in "if the dynamics have no other equilibrium, the origin is globally asymptotically stable". Each such condition that the source does not establish is also a node joined to C by a strong condition edge; these nodes are branches of C, told after C, and pruning never deletes them, because the conclusion is false without the qualification they carry. An open conclusion states what the evidence establishes and what it leaves undecided, as in "the data show that the effect exists, and they cannot decide whether it is causal". The established part rests on its reasons in the usual way, and the undecided part rests on gap nodes, each joined to C by a supports edge. A gap node is anchored where the source itself states the limitation; when the gap is your own finding, it is marked as added and checked against the source like any other added node. Never strengthen a conditional or open conclusion into a definite one to make the narrative tidier, and never weaken a definite one out of caution that the evidence does not call for.

## Merging

Merge before drawing edges. When two nodes state the same thing in different words, keep the clearer one and drop the other. When a claim is first stated wrongly and later corrected, keep only the corrected version; the correction process does not enter the graph.

## Relations

Draw directed edges between related nodes. An edge from a node $u$ to a node $v$ carries one of six relations, each named so that the edge reads in its direction as "$u$ relation $v$":

1. supports: $u$ is a reason, a piece of evidence, or a premise from which $v$ follows, so $v$ loses its justification if $u$ is false.
2. prerequisite: $u$ is a prerequisite of $v$, meaning the reader cannot parse what $v$ says without first knowing $u$, typically a definition, a piece of notation, or background; $u$ makes $v$ understandable without making it true.
3. example: $u$ is an example of $v$.
4. elaborates: $u$ spells out a part of $v$.
5. contrast: $u$ and $v$ are set against each other. This relation is symmetric, so the direction of the edge carries no meaning.
6. condition: $u$ states when $v$ holds.

The first two relations are easy to confuse, so test them with two questions. If $u$ turned out to be false, would $v$ lose its justification? Then the relation is supports. If a reader who had never seen $u$ could not even tell what $v$ claims? Then the relation is prerequisite. When both answers are yes, draw supports, because a broken justification matters more than a missing definition. When you are unsure whether two nodes are related at all, draw no edge.

A node with no edge at all is either irrelevant or missing a connecting node. Add the connecting node if you can name it, marked as added; otherwise delete the isolated node.

## How several reasons combine

When a node $v$ receives two or more supports edges, say how its reasons combine, because a reader needs to know whether the reasons must hold together or whether each would do alone. Sort the sources of the supports edges into $v$ into groups. The reasons inside one group are joined by AND: $v$ follows only when all of them hold together. Different groups are joined by OR: each group on its own suffices for $v$. Write the result down as a formula over node numbers, such as (N2 AND N3) OR N5. A node with a single reason has one group of one member. Prerequisite edges into $v$ are always joint with everything else that $v$ needs, since a reader must know every prerequisite to parse $v$, so they are not sorted into groups.

A counterexample settles doubtful cases. A reason $u$ belongs in an AND group with other reasons when you can describe a case in which those other reasons hold and $v$ fails because $u$ does not; such a case shows that $u$ cannot be dropped. When no such case exists because the remaining reasons of the group already give $v$, the reason $u$ is either a separate route to $v$, and then it forms a group of its own, or it adds nothing that $v$ needs, and then its edge is weak.

The combination of the reasons of a node decides how the narrative joins them. Reasons joined by OR are told as independent routes to the same claim, and reasons joined by AND are told as parts that the claim needs together; writing.md gives the wording for both.

## Strength

Every edge except a contrast edge is strong or weak. An edge from $u$ to $v$ is strong when $v$ would fail, or could not be understood, without $u$; it is weak when $u$ helps with $v$ but $v$ stands without it. For a supports edge, apply this test with the other OR groups of $v$ set aside and the other members of the group of $u$ kept in place. Setting the other groups aside matters: a well supported claim with several independent routes would otherwise have every reason judged weak, since removing any one of them leaves the others, and the trunk built in pruning would lose the very reasons the answer is about.

A contrast edge has no strength. Removing the rejected alternative never makes the other node false, so the test above does not apply to it. Contrast edges take no part in the path filter or in the telling order. A node that is joined to the trunk only by a contrast edge is a branch of the trunk node it is set against, and it is removed whenever that trunk node is removed.

## Adding a concept

Sometimes several scattered steps of the source are instances of one idea that the source never names, such as a single map applied repeatedly, an invariant that each step preserves, a symmetry that pairs cases, or a quantity whose behavior explains several calculations at once. Introducing that idea can turn a list of unrelated steps into one move the reader can rebuild. Such an idea may enter the graph as a concept node, under four conditions.

First, it is marked as added, since it is content that the source does not contain. Second, it is joined to the graph by real edges: it receives supports edges from the anchored claims it rests on, or it enters as a definition with prerequisite edges only, and it sends supports or prerequisite edges to the steps it explains. Third, it is verified before it is used: for every step it is said to explain, check that the step really follows from the concept together with that step's other reasons, and when the content allows, try the concept on one small instance, such as the smallest nontrivial case of a proof or a concrete number in a calculation. Fourth, it earns its place: it replaces at least two steps that would otherwise be told separately, or it makes a step understandable that the target reader would otherwise have to take on trust. A concept that fails the check, or that cannot be checked, is left out, and the steps it would have unified are told as the source gives them.

When the content comes from a source, the narrative says once, in a clause, that the concept is an organizing idea of the answer, as in "it helps to name one map that the proof uses without naming", so the reader can tell what the source says from what the answer adds.

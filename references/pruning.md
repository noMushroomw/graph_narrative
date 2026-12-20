# Pruning

This file details Step 3 of SKILL.md. Pruning applies four filters in order. Keep a note of anything removed that the user might plausibly ask about, so that the final answer can mention it in its closing line.

## The path filter

The trunk consists of C together with every node from which C can be reached by following strong edges labeled supports or prerequisite in their direction; in other words, the trunk is C and its ancestors in the subgraph of strong supports and prerequisite edges. A branch is a node outside the trunk that is joined to a trunk node by an edge of any relation. A branch joined to several trunk nodes hangs on the one joined to it by a strong edge, and among equals on the one that comes first in the original line of thought. A node that Q needs and that is not in the trunk is a background branch; it hangs on the trunk node it is joined to that comes first in the original line of thought, or, when Q is its only neighbor, on the trunk node that comes first in the original line of thought, and it is told immediately before that node, in that node's stage. The condition nodes of a conditional conclusion are branches of C. Delete every node that is neither in the trunk nor a branch.

## The review filter

Reviewing nodes are the first candidates for deletion. Delete a reviewing node when it appears after the conclusion or when fewer than two later nodes depend on it. Keep it only when it supplies a check the reader must know, such as a counterexample showing that an assumption cannot be dropped, and relabel it as advancing.

## The branch filter

When a case analysis splits into cases that immediately reach the same conclusion with no case specific consequences, collapse it into one sentence of the form "in every case, ...". When a branch leads to an option that was abandoned, keep one sentence saying why it was not chosen, attach it to the chosen option, and give it the relation contrast.

## The removal test

For each remaining node ask two questions: does the conclusion still hold without it, and is the reader's understanding unaffected without it? Answer the first question by the argument the target reader would write, which is the argument the answer is meant to convey; when the source is a formal or otherwise encoded version of that argument, a step that every formal check needs can still be absent from it, and such a step is usually a bookkeeping node. If both answers are yes, the node is a candidate for deletion.

Four kinds of node are never candidates. A bookkeeping node costs only a clause in the narrative. The condition nodes of a conditional conclusion carry the qualification without which the conclusion is false. The gap nodes of an open conclusion carry the reason it is open. And a verified concept node is kept for as long as the steps it explains are kept.

The test removes one node at a time, and a single evaluation never deletes several nodes. Take the candidates in order of increasing strength of their strongest outgoing edge: a node whose outgoing edges are all weak or contrast comes first, and among equals the node that comes later in the original line of thought comes first. Delete at most one, then ask the two questions again for every remaining node before deleting the next, because removing one node can make another one necessary. One protection holds throughout: while a node $v$ is kept, no reason of $v$ that lies in a group or an evidence set of $v$ and whose supports edge into $v$ is strong is deleted by this test, so that no supported claim loses its last reason and a claim with several routes or several lines of evidence keeps every one. Within an AND group the protection covers every member, since each member's edge is strong under the strength rule of graph.md: $v$ fails as soon as any one of them is gone. A reason whose weak edge lies outside the formula of $v$ has no such protection.

When a node sits between two nodes on a chain of strong edges, it may go only if the chain still reads correctly with the node gone, which happens in three cases: every edge of the chain is supports, every edge is prerequisite, or every edge is elaborates. The predecessor and successor are then joined directly by a strong edge of that same relation. In any other case the node is a necessary bridge and stays.

## Optional: the effective count rule for branches

This rule helps when more than four branch nodes remain and the choice among them is hard. Score each branch node with an integer: 3 if a reader without it would misunderstand, 2 if it clearly helps, 1 if it is a nice extra. Let $n$ be the number of branch nodes and $c_i$ the score of the $i$th one, and define

$$\omega_i = \frac{c_i}{\sum_{j=1}^{n} c_j}, \qquad N_{\mathrm{eff}} = \max\left(1, \left\lfloor \frac{1}{\sum_{i=1}^{n} \omega_i^2} \right\rfloor\right).$$

Keep the $N_{\mathrm{eff}}$ branch nodes with the highest scores, breaking ties in favor of the node joined to the trunk by a strong edge. For example, five branch nodes with scores 3, 3, 2, 1, 1 give a score total of 10, so $\omega = (0.3, 0.3, 0.2, 0.1, 0.1)$, $\sum_i \omega_i^2 = 0.24$, its reciprocal is $25/6$, and $N_{\mathrm{eff}} = 4$, so the first four are kept. Equal scores keep every branch; the more concentrated the scores, the fewer branches survive. Trunk nodes and the four kinds of node that the removal test never deletes are not subject to this rule.

The rule comes from Effective Model Pruning (Wang et al., 2026), which shows that the share of the total score held by the kept nodes, namely the sum of the $N_{\mathrm{eff}}$ largest values of $\omega_i$, has a tight lower bound that depends only on $n$ and $N_{\mathrm{eff}}$. That guarantee concerns the scores themselves; how much the reader understands is a separate question. On the scale of 1 to 3 the rule never keeps fewer than $\lfloor 3n/4 \rfloor$ of $n$ branches, so it removes little; it serves as a length control for answers with many side remarks.

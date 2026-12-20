# Stages and order

This file details Step 4 of SKILL.md: it marks the standing assumptions, groups the trunk into stages, fixes the telling order, and places the previews and the recaps. Logical dependence is a hard constraint here, and the continuity of the narrative is a preference that decides among the orders the constraint allows.

## Ordering edges and siblings

The strong edges with relation supports or prerequisite are the ordering edges. The source of an ordering edge must be told before its target, and the sources of the ordering edges into a node are its ordering predecessors. A node $x$ reaches a node $y$ when a path from $x$ to $y$ follows ordering edges in their direction.

Two or more nodes are siblings at a node $v$ when each of them has an ordering edge into $v$, no two of them share an edge, and none of them reaches another. Separate reasons for one claim and the separately established hypotheses of a cited result are the typical cases. Two siblings are alternative when their supports edges into $v$ lie in different groups of $v$, evidence siblings when at least one of their supports edges into $v$ lies in an evidence set of $v$ and they lie in no common group, and joint otherwise, that is, when they lie in the same group or when one of their edges into $v$ is a prerequisite edge. The line of a sibling $g$ at $v$ consists of $g$, every node that reaches $g$ and reaches no other sibling at $v$, and the branches of these nodes.

## Standing assumptions

A standing assumption is a trunk node of kind premise that passes either of two tests. In the first, ordering edges run from it to more than half of the other trunk nodes, C counted among them. In the second, C has siblings, and the node's own ordering edges go directly into trunk nodes of at least two of their lines. A node that passes the second test reaches several siblings at C and therefore lies in none of their lines: it is the setting shared by parts of the argument that are otherwise separate. The typical case is a structural fact the whole argument rests on, such as the space, the number system, or the general setting in which the argument takes place. The first test finds it when it feeds most steps, and the second finds it when pruning and folding have left few trunk nodes but the fact still feeds separate lines. A premise that feeds a single line, or that reaches several siblings only through one node it supports, is an ordinary premise. Both tests use only the edges, so they are applied before the stages exist.

A standing assumption keeps all of its edges, and they take part in the ordering below like any other edges. The node itself belongs to the first stage, together with its ordering predecessors if it has any, its edges do not count toward junctions, and no recap sentence names it again. Once the standing assumptions are known, remove them from every sibling group and every line, and determine the siblings and lines again without them: a standing assumption is told in the first stage, before any line begins, so a line that contained it could never be told without interruption.

## Stages

Group the trunk nodes other than C into stages, where each stage is one complete move in the reasoning, and give each stage a short name, usually of no more than eight words. Most answers read well with three to six stages; an answer with few nodes may need only two, and with fewer than six nodes each node may form its own stage. Take these numbers as a starting point and choose the grouping that makes each stage one move a reader can name. Nodes belong to the same stage when they support one another and push the later stages in the same direction. Every kept node other than Q and C belongs to exactly one stage, and a branch node goes with the trunk node it hangs on. A branch that hangs on C, such as a caveat or a condition of a conditional conclusion, belongs to the last stage. C belongs to no stage; it is told once, in the last paragraph, after every trunk node and before the branches of C, which close the paragraph.

## The telling order

Use the same method between stages and within a stage. Repeat one step: among the nodes whose ordering predecessors have all been told, pick the next node to tell; if several qualify, prefer one that shares an edge with the node just told, and if several still qualify, prefer the one that came first in the original line of thought. No node is told before its ordering predecessors.

When a node has siblings, every node that reaches two or more of those siblings is told before the lines of the siblings it reaches, and each line is then told without interruption. Between the lines of one node this takes precedence over the preference for a node that shares an edge with the node just told, and it never conflicts with the ordering edges, because no node of one line is an ordering predecessor of a node of another line.

Branches joined by an example or condition edge come right after the node they attach to, with two exceptions: a background branch comes immediately before the trunk node it hangs on, as pruning.md places it, and the branches of C come after C, as fixed above.

## Cycles

If at some step no node qualifies, the ordering edges form a cycle. A cycle usually means an error in the graph: two nodes that state the same thing and should be merged, an edge whose relation or direction is wrong, or a definition drawn as a supports edge. Recheck these first and repair the graph. Only when a genuine mutual dependence remains, as with two definitions that refer to each other or an argument that the source itself presents in two passes, tell one node of the cycle first: delete the ordering edge on the cycle whose target comes earliest in the original line of thought, which is the edge the source itself leaves as a forward reference, tell the node it was blocking, and mark the forward reference in the narrative with a sentence such as "this point is justified below".

## Previews

Previews are the one exception to the telling order, and they do not count as telling. Four kinds of sentence are previews, and no other sentence is: the opening sentence, which states C; the stage sentence, the second sentence of the answer, which names the stages in order; the first sentence of each stage paragraph, which states the point of that stage; and the sentence that announces a group of three or more sibling lines. A preview may announce a node before its ordering predecessors have been told. The announced node is still told at its own place in the order, introduced by a transition from the node before it, and that statement does not count as a restatement for the review filter or the final check. The telling order and the transitions are checked on told nodes only, and a preview standing between two told nodes does not break the transition that joins them.

## The opening and the junctions

The opening sentence states the conclusion with its type: a conditional conclusion states its condition, and an open conclusion states what is established and what is left open. The next sentence names the stages in order. A node receiving three or more strong edges, not counting the edges from standing assumptions, is a junction; just before it is told, recall the incoming lines of thought in one sentence, the recap, which does not name a standing assumption, names only nodes already told, and adds no claim of its own. Like a preview, the recap does not count as telling, and a recap standing between two told nodes does not break the transition that joins them. When a junction is told right after another junction, its recap recalls only the lines that the first recap did not.

## Checking the shape of the trunk

The trunk should read as a few lines of reasoning that meet at junctions. If a stage still contains more than one fork, it is probably too coarse, and splitting it in two usually helps. If a stage has a single node joined to its neighbors only by weak edges, that node is probably a branch; move it under the most closely related trunk node.

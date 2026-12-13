# Writing the narrative and drawing the diagram

This file details Step 5 of SKILL.md. The narrative tells the kept nodes in the order fixed in ordering.md, one paragraph per stage, and every move from one told claim to the next expresses the relation between them. The phrases and lengths below are suggestions that help a writer start; the relation itself is the requirement.

## Paragraphs and sentences

Write one paragraph per stage. The first sentence of each paragraph is the preview that states the point of the stage, so that a reader who reads only first sentences gets the answer at summary level. A node usually becomes one to three sentences. A step that the target reader is likely to stumble on may take more, often with an example, and a step the reader will accept at once may take a clause. Let the reader's difficulty decide the length.

A bookkeeping node gets no sentence of its own. Tell it as a clause inside the sentence of a node it shares an edge with, preferably the node it leads into, as in "after renumbering the terms from one, the sum becomes". For transitions it counts as part of that node: the transition into or out of the sentence may express any edge of either node.

A concept node is told where the order puts it, like any other node. When the content comes from a source, the sentence that introduces the concept says in a clause that it is an organizing idea of the answer, so the reader can tell it apart from what the source states.

## Transitions along an edge

Every move between consecutive told nodes expresses the relation on the edge between them, in its direction. The reader should be able to see the relation from the content of the two sentences; a connective helps, and a connective that the content does not bear out misleads. The phrases below are examples of wording for each case, read in narrative order with the earlier node first. Vary them, and use sentence structure alone when it already makes the relation plain, because one phrase repeated at every step reads as mechanical.

1. supports, earlier node supporting the later one: "It follows that", "For this reason", "So", or a sentence whose subject carries the result forward.
2. supports, later node supporting the earlier one, which happens when a weak reason is told as a branch after the claim it backs: "This is also supported by", "One more reason is that".
3. prerequisite, earlier node a prerequisite of the later one: "With this in place", "Using this notation".
4. prerequisite, later node a prerequisite of the earlier one, which happens when a definition is told as a branch right after the claim that uses it: "Here, ... means".
5. example, after the node it illustrates: "For example", "Take the case of".
6. elaborates, after the node it details: "More specifically", "In detail".
7. contrast: "By contrast", "The alternative was".
8. condition, after the node it restricts: "This holds only when", "The qualification matters because".

Weak edges get lighter phrasing, such as "As a side note" for a weakly attached branch. Use natural equivalents in the language of the answer.

## Transitions between sibling lines

Two kinds of move do not correspond to an edge between the two nodes, and they are the only such moves allowed. Both join sibling lines, as defined in ordering.md. When the narrative, before the shared node $v$ has been told, passes from the end of one line to the first told node of another line at $v$, that node may be introduced without an edge, with wording that matches how the two siblings combine.

1. With two lines, use a coordinating transition. For alternative siblings, which are independent routes to $v$, write something like "A second, independent reason is that" or "Independent evidence comes from". For joint siblings, which $v$ needs together, write something like "The argument also needs" or "The other ingredient is".
2. With three or more lines, announce the group just before its first line in one sentence that says how many lines there are and how they combine, such as "three independent lines of evidence support this" for alternative lines or "it suffices to check four things" for joint lines; a mixed group says both, as in "two facts are needed together, and a third gives an independent route". Then open each line with an enumerating word or phrase, such as "First", "Second", and "Third", or "The second line of evidence". For the second and later lines this enumeration is the whole transition, while the first line keeps whatever transition joins it to the node told before it. The announcing sentence is a preview, and when $v$ is C the opening sentence may serve as the announcement.

## Returning after a branch

When a branch has been told, the next trunk node is introduced by a transition that expresses the edge between it and the trunk node the branch hangs on, or by one of the two sibling transitions if the branch closes one line and the next trunk node opens another line at the same node. Transitions between stages follow the same rule.

If two consecutive told nodes share no edge and are not the end and the start of two sibling lines at the same node, the order is wrong: return to the ordering step and reorder. Never invent a transition to cover a missing edge.

## The diagram

After the narrative, add a Mermaid diagram (graph TD) in a section titled "Structure". Name the question node Q and the conclusion node C. Draw each stage as a subgraph titled with the stage name, with Q and C outside the subgraphs; a branch of C sits in the last stage's subgraph. Label each node with a short phrase of at most eight words that matches the node in the narrative, and mark an added concept node with "(added)" in its label. Write the relation on each edge, and needs on the edges of Q, with solid arrows for strong edges and for the edges of Q, dotted arrows for weak edges, and dotted lines without arrowheads for contrast edges. When the reasons of a node are joined by AND, the label of each of their edges may say so, as in "supports, AND". Give Q and C distinct fill colors with classDef. A bookkeeping node is not drawn as a box of its own: the node whose sentence holds it takes over its edges. When there are more than twelve nodes, draw only the stage level: one node per stage labeled with its name, edges between stages labeled with the main relation, and one sentence below the diagram describing what each stage contains.

When the reader's goal is to read the source itself, for example to work through a program, a formal proof, or a long document, two additions are available. The node level diagram may then hold up to twenty nodes before the stage level is used. After the diagram, a section titled "Source map" may give a table with one row per paragraph of the narrative, or per group of sentences within it, listing the source locations its nodes are anchored to, so that the reader can move between the narrative and the source. Without such a goal the limit stays at twelve nodes and no table is added.

When the answer is shown in a place that does not render Mermaid, such as a plain terminal, the diagram may be omitted.

Format example:

```mermaid
graph TD
  Q["Question: why prune"]
  subgraph S1["Stage 1: where redundancy comes from"]
    N1["Restatements fill many steps"]
  end
  subgraph S2["Stage 2: how to prune"]
    N2["Delete only review nodes"]
    N3["Reconnect after deletion"]
    N4["Keeping every step"]
  end
  C["Conclusion: pruned text reads easier"]
  Q -->|needs| N1
  N1 -->|supports| N2
  N3 -.->|elaborates| N2
  N4 -.-|contrast| N2
  N2 -->|supports| C
  classDef q fill:#e3f2fd,stroke:#1976d2
  classDef c fill:#d4edda,stroke:#28a745
  class Q q
  class C c
```

## Output format

1. One sentence with the conclusion and its type, followed by one sentence naming the stages.
2. The narrative, one paragraph per stage, each opening with the point of its stage, with C told in the last paragraph, followed only by the branches of C.
3. A section titled "Structure" containing the Mermaid block.
4. In the source reading mode, a section titled "Source map" with the table described above.
5. If the source was read only in part or through a summary or paraphrase, one sentence saying which parts were read, and if a cited result was expanded under the depth rule, one sentence naming it and saying that the expansion went one level deep.
6. If anything was pruned that the user may want, a closing line titled "Left out".

Write in the language of the user's question. When the user asks for brevity, output only the conclusion, the stage sentence, and the first sentence of each paragraph, and draw only the stage level of the diagram.

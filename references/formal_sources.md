# Formal sources

When the source is a formal proof written for a proof assistant such as Lean, Coq, or Isabelle, the source records far more than the argument a reader would write, and a few rules apply in addition to the procedure of SKILL.md.

The input should include the goal state before and after each tactic, extracted by running the proof assistant, because the meaning of many lines cannot be read off the text alone. Anchors are line numbers or the names of intermediate steps, such as the names introduced by `have`. Item 9 of the full final check compares each node with these goal states as well as with the text. If the goal states were reconstructed by reading the proof, the answer says so.

Three of the general rules carry most of the weight in this setting. Library lemmas that only unfold a definition, move a coercion, or do arithmetic on indices are routine facts and are folded into the steps that use them. Conversions between an object and its representation, such as between a residue class and its least nonnegative representative, are bookkeeping nodes. A structure supplied by the type system and used throughout, such as the fact that the integers modulo a prime form a field, usually passes one of the two tests for a standing assumption in ordering.md, the second one when the proof establishes several independent facts that each use the structure.

Formal proofs are also where a concept node most often pays off. A proof assistant forces every substitution and rewriting to be written out, and a run of such steps is often the repeated use of one map, one involution, or one invariant that the proof never names. Naming it, under the four conditions of graph.md, can turn a column of tactic steps into a single move. The proof assistant itself offers the strongest verification: when a concept can be stated as a lemma and the steps it explains can be derived from that lemma in the proof assistant, the concept is verified, and when this has not been done, the answer says that the concept was checked by hand.

The hypotheses of a cited result are joined by AND, since the result needs every one of them, and the narrative tells them as joint sibling lines; an announcement such as "it suffices to check three things" fits this case.

The strong or weak judgment also becomes checkable here, because the line at which the proof of $v$ uses $u$ is direct evidence that $v$ depends on $u$.

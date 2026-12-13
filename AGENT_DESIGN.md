# Graph Narrative Agent: Design

## 1. What the agent is for

The graph narrative skill (SKILL.md and the references folder beside this document) turns a dense answer into a graph of claims and typed relations, prunes and orders that graph, and writes a narrative in which every transition corresponds to a real edge, followed by a diagram of the structure. Within a single model call, the checks at the end of the skill are performed by the same call that wrote the text, and that call is a poor judge of its own work for two reasons.

The first reason concerns the transitions. The writing call knows every edge of its graph, so when it reads its own sentences it reads the intended relations into them: having written "it follows that", it takes the support relation as visible, whether or not the content of the two sentences carries it. A reader has the sentences and no graph. Whether a transition really expresses the relation in the graph can therefore only be judged by a call that cannot see the graph.

The second reason concerns understanding. The writing call has read the source, so when it asks itself whether a reader could rebuild the argument, it fills every gap from what it already knows. Whether the narrative alone lets a reader answer questions about the argument can only be tested by a reader that has seen neither the source nor the graph, answering questions that someone other than the writer has written from the source.

These two blind checks are the reason the agent exists. It separates writing from verifying and from reading, turns every acceptance criterion into a pass or fail verdict that is computed by a program wherever possible, and records every step in files that an evaluation study can read directly.

A separate verifier and reader are only worth their cost if they do something a second look by the writer cannot. The agent therefore exists to test one central claim:

> At an equal number of writer calls, revisions guided by transition verdicts from calls that cannot see the graph and by the answers of a reader that has seen neither the graph nor the source raise human readers' comprehension accuracy and their rate of detecting errors more than revisions guided by the writer judging the same transitions and answering the same questions itself while seeing the graph and the source.

Every design choice below serves that test first. The skill remains the right tool for everyday answers. The agent is meant for research on this claim and, if the claim holds, for long answers with high stakes, such as a paper analysis, a proof, or a decision between designs. The agent itself is one condition of the experiments in Section 6; the claim is tested by those experiments.

## 2. Design principles

Seven principles drive every choice in this document.

First, writing, verifying, and reading happen in separate calls, and each call sees only what its task needs. The judge of a transition sees two pieces of text and nothing else. The reader sees the output and the questions, and never the source or the graph.

Second, the questions that test the reader are written by the Verifier from the source, before any narrative exists, and the Writer never sees their text or their answers. A writer that saw the questions could write to the test, and a writer that wrote the questions could make them easy. The writer learns only which claims a failed question concerned and what kind of question it was.

Third, every acceptance criterion produces a pass or a fail. Anything a program can check is checked by a program and never handed to a model. Verdicts of a program can be recomputed by anyone; verdicts of a model are random variables, and the evaluation measures how reliable they are.

Fourth, the effective mass from Effective Model Pruning (Wang et al., 2026) is logged and never used as an acceptance criterion. Its lower bound holds by theorem, so a criterion based on it would reject nothing. The effective count rule of the skill, which decides how many branch nodes to keep, is a different use of the same quantities and stays part of the skill.

Fifth, the stopping rule is fixed before the run starts and cannot change during it.

Sixth, every threshold is a hypothesis until an experiment calibrates it.

Seventh, the evaluation comes before new features. The agent starts as a minimum viable version of four roles, and nothing more is built until that version clearly beats, in the sense fixed in Section 6, a writer that judges and revises its own text with the same number of calls. If it does not, only the skill is kept.

Several working practices come from pstack, a collection of agent skills for software engineering written by Lauren Tan and published under the MIT license in the cursor/plugins repository (Tan, 2026): starting every revision from a fresh call with a minimal brief, accepting a verdict only from a call that did not write the text, tying each verdict to the exact text it judged, writing the exit condition as a predicate before the first iteration, counting a missing result as a failure after one retry, keeping a change only when it advances the predicate, stating the whole pass condition on each role card, encoding recurring lessons as program checks, and keeping a decision log whose evidence is a pointer to a file and its hash. Practices from pstack that concern its own domain, such as routing among many task playbooks, pull request handling, and continuing to push past a plateau, do not fit a pipeline with one fixed route and a budget of a few rounds, so they are left out.

## 3. Shared definitions

This section fixes the vocabulary shared by the skill and every role of the agent.

### Nodes

The graph is $G = (V, E)$, where $V$ is the set of nodes. Each node $v \in V$ carries a text, a short label, a kind (premise, inference, evidence, example, conclusion, caveat, gap, concept, or bookkeeping), a role $\phi(v) \in \{\text{advancing}, \text{reviewing}\}$, a flag that marks it as added when the source does not contain it, and, once pruning is done, a position as a trunk node, a branch node, or a removed node, with the meanings given in the skill. When the content comes from a source, each node that is not added also carries its source anchors, the places in the source it rests on, each written as a location and a short quotation. The word anchor is used in this document only in this sense. The set of added nodes is $V_{\mathrm{add}}$, and the added nodes of kind concept form $V_{\mathrm{con}} \subseteq V_{\mathrm{add}}$.

For a branch node $v$, the attachment $\mathrm{att}(v)$ is the trunk node it hangs on; for a trunk node, $\mathrm{att}(v) = v$. A bookkeeping node $b$ that the narrative tells as a clause inside the sentence of a neighboring node is folded, and that neighbor is its host $\mathrm{fold}(b)$; the host must share an edge with $b$. The set of folded bookkeeping nodes is $B_{\mathrm{f}}$, and the map $\mu$ sends each $b \in B_{\mathrm{f}}$ to $\mathrm{fold}(b)$ and every other node to itself.

The question node is $Q$ and the conclusion node is $C$. $Q$ has no kind or role and is never told; its only edges are needs edges from $Q$ to the background nodes, recorded as a set $N(Q) \subseteq V$. Needs edges are not relations of $\mathcal{L}$ below and take part in no criterion. $C$ is a claim, is told once, and is subject to every criterion that applies to told nodes. It carries a type $\mathrm{type}(C) \in \{\text{definite}, \text{conditional}, \text{open}\}$ with the meanings of references/graph.md: a conditional conclusion has its condition nodes joined to it by strong condition edges, and an open conclusion has its gap nodes joined to it by supports edges.

The graph also records the target reader the writer assumed, which cited result, if any, was expanded one level under the depth rule, and whether the source was read only in part or through a summary.

### Relations

The set of relation labels is

$$\mathcal{L} = \{\text{supports}, \text{prerequisite}, \text{example}, \text{elaborates}, \text{contrast}, \text{condition}\}.$$

A label $\ell \in \mathcal{L}$ on an edge from $u$ to $v$ reads in the direction of the edge as "$u$ $\ell$ $v$" and means the following. Supports: $u$ is a reason, a piece of evidence, or a premise from which $v$ follows, so $v$ loses its justification if $u$ is false. Prerequisite: $u$ is a prerequisite of $v$, meaning a reader cannot parse what $v$ says without first knowing $u$, typically a definition, a piece of notation, or background; $u$ makes $v$ understandable without making it true. Example: $u$ is an example of $v$. Elaborates: $u$ spells out a part of $v$. Contrast: $u$ and $v$ are set against each other, a symmetric relation whose direction carries no meaning. Condition: $u$ states when $v$ holds. Supports and prerequisite are told apart by two questions: whether $v$ would lose its justification if $u$ were false, and whether a reader who never saw $u$ could tell what $v$ claims. When both answers point to a dependency, the label is supports.

A single label covers every reason that $v$ follows from $u$, because the direction of support is the same whether a sentence says "$u$, so $v$" or "$v$, because $u$"; which of the two the narrative uses is decided by the order of the nodes.

### Combination of reasons

For a node $v$, let $R(v)$ be the set of sources of supports edges into $v$. When $|R(v)| \ge 2$, the graph records a partition $\Gamma(v) = \{\gamma_1, \dots, \gamma_r\}$ of $R(v)$ into groups. The members of one group are joined by AND, meaning $v$ follows only from all of them together, and distinct groups are joined by OR, meaning each group suffices for $v$ on its own. When $|R(v)| = 1$, the single source forms a group of one. For two nodes $g, g' \in R(v)$, write $g \sim_v g'$ when they lie in the same group.

### Strength

An edge is a tuple $e = (u, v, \ell, w)$ with $u, v \in V$, $u \neq v$, a label $\ell \in \mathcal{L}$, and an integer strength $w \in \{1, 2, \dots, 10\}$, where 10 means $v$ cannot stand or cannot be understood without $u$ and 1 means $u$ adds almost nothing to $v$. For a supports edge, the strength is judged with the other groups of $\Gamma(v)$ set aside and the other members of the group of $u$ kept in place, as the skill instructs. At most one edge is kept per ordered pair of nodes; if two labels are proposed for the same pair, the one with the larger strength is kept. Given a threshold $\theta \in \{1, \dots, 10\}$, an edge is strong when $w \ge \theta$ and weak otherwise. The skill asks the model for the two labels strong and weak directly; those labels are this integer scale read at $\theta$, so the skill and the agent share one definition of strength. The starting value $\theta = 8$ follows Banfi et al. (2026) and is a hypothesis to be calibrated. The set of strong edges is $E_{\mathrm{s}} = \{(u, v, \ell, w) \in E : w \ge \theta\}$.

Strength is a counterfactual judgment about what $v$ would be without $u$, and two sentences of a narrative cannot reveal it. Strength is therefore used by programs (filtering, ordering, contraction) and by the writer (lighter phrasing for weak edges), and no transition judge is asked to read it from text. The full agent does ask a strength judge, but about the two claims themselves and never about the narrative; Section 7 describes how its verdicts revise the strength of an edge during a run.

The ordering edges are the strong edges whose label is supports or prerequisite, and $E_{\mathrm{o}} \subseteq E_{\mathrm{s}}$ denotes their set. An ordering edge from $u$ to $v$ means $u$ must be told before $v$. A node $x$ reaches a node $y$ when a directed path from $x$ to $y$ uses only ordering edges.

### Pruned graph and derived structure

After pruning, the kept nodes form $V^{+} \subseteq V$ and the removed nodes form $V^{-} = V \setminus V^{+}$. The edge set of the pruned graph is $E^{+}$; the minimum viable agent takes it from the writer, and Section 7 constructs it in the full agent. The order in which the kept nodes are told is $\pi$, and the set of node pairs whose ordering edge was deleted to break a genuine cycle is $\Phi$; both come from the ordering step of the skill. The trunk is $T \subseteq V^{+}$, with $C \in T$.

A program derives five structures from the pruned graph, with the definitions of the skill.

For a node $v$, let $P(v)$ be the set of its ordering predecessors in $E^{+}$. The siblings at $v$ are the nodes $g \in P(v)$ such that for every other $g' \in P(v)$ the pair $g, g'$ shares no edge of $E^{+}$ and neither reaches the other; their set is $\Sigma(v)$, and $v$ has a sibling group when $|\Sigma(v)| \ge 2$. Two siblings $g, g' \in \Sigma(v)$ are alternative when both have supports edges into $v$ and $g \not\sim_v g'$, and joint otherwise. For $g \in \Sigma(v)$, the line $\Lambda_v(g)$ consists of $g$, every node of $V^{+}$ that reaches $g$ and reaches no other member of $\Sigma(v)$, and every branch node attached to one of these. This definition picks out a unique set of siblings at each node; the skill allows any set with the stated properties, and the two agree whenever the ordering predecessors of $v$ that are not siblings share no edge with the siblings, which covers the cases the skill describes.

The standing assumptions are the nodes $s \in T$ of kind premise that pass one of two tests. The first test is
$$\left|\{t \in T \setminus \{s\} : (s, t, \ell, w) \in E^{+} \cap E_{\mathrm{o}} \text{ for some } \ell, w\}\right| > \tfrac{1}{2}\left(|T| - 1\right).$$
The second test is that $|\Sigma(C)| \ge 2$ and
$$\left|\{g \in \Sigma(C) : (s, t, \ell, w) \in E^{+} \cap E_{\mathrm{o}} \text{ for some } t \in T \cap \Lambda_C(g) \text{ and some } \ell, w\}\right| \ge 2,$$
that is, the ordering edges leaving $s$ enter trunk nodes of at least two of the lines at $C$. A node that passes the second test reaches at least two members of $\Sigma(C)$, so by the definition of the lines it belongs to none of them. Their set is $S_{\mathrm{A}}$. Neither test refers to stages, so the standing assumptions are known before the stages are formed.

The junctions are the told nodes that receive three or more strong edges of $E^{+}$ from nodes outside $S_{\mathrm{A}}$.

The merged graph $G^{\circ}$ has the node set $V^{\circ} = V^{+} \setminus (B_{\mathrm{f}} \cup \{Q\})$ and one edge $(\mu(u), \mu(v), \ell, w)$ for every edge $(u, v, \ell, w) \in E^{+}$ with $\mu(u) \neq \mu(v)$; several edges may join one pair in $G^{\circ}$. It expresses the rule of the skill that a folded bookkeeping node counts as part of its host for transitions and is drawn merged with its host in the diagram.

The protected nodes are the members of every AND group of size two or more whose target is kept, the condition nodes of a conditional conclusion, and the gap nodes of an open conclusion. A program checks that none of them is in $V^{-}$ while its target is in $V^{+}$.

### Narrative

The narrative is cut at sentence final punctuation into sentences $y_1, \dots, y_n$. For each sentence $y_i$ there is a set $M_i \subseteq V^{+} \setminus \{Q\}$ of the nodes it expresses, for each $v \in M_i$ a span, which is the part of $y_i$ that expresses $v$, and a category: body sentence, opening conclusion, stage overview, group announcement, junction recap, or forward reference marker. The opening conclusion, the stage overviews, and the group announcements are the previews of the skill. Every category other than body is structural; a structural sentence may express no node, but it may not introduce a claim. In both versions of the agent, $M_i$, the spans, and the categories are supplied by a verifier call that did not write the text, as Section 4 explains; the writer's own tags are logged for comparison.

The told nodes are $V^{\circ}$. For $v \in V^{\circ}$ let
$$\mathrm{pos}(v) = \min\{i : y_i \text{ is a body sentence and } v \in \mu(M_i)\},$$
with $\mathrm{pos}(v) = +\infty$ when no such index exists. Previews and other structural sentences never fix a position, so a node that a preview announces is placed where a body sentence tells it. List the told nodes with finite position as $v_{(1)}, \dots, v_{(p)}$ in increasing order of position; two nodes first expressed in the same sentence are ordered by the start of their spans.

### Questions

A question set $\mathcal{K}$ is written by the Verifier from the source, the user's question, and a reader profile, before any narrative exists. Each question $k \in \mathcal{K}$ has a text, a kind, an answer key, and the anchors the key rests on. The kinds are restate (state the main line of the argument in a few steps), why (say why one step is needed for another), drop (say what happens to the conclusion when an assumption is removed), transfer (apply the argument to a new case that the source does not discuss), and conclusion (state what the answer concludes, with its condition or what it leaves open). Once the graph exists, a separate Verifier call maps each question to the set $D(k) \subseteq V^{+}$ of kept nodes a reader needs in order to answer it. Before the first round, the Reader answers every question with no narrative at all; a question answered correctly in that condition tests prior knowledge, and it is marked uninformative and excluded from every count. The informative questions are split at random, with a seed fixed in SPEC.md, into a feedback set $\mathcal{K}_{\mathrm{fb}}$ and a held out set $\mathcal{K}_{\mathrm{ho}}$ of equal size up to one question. Failures on $\mathcal{K}_{\mathrm{fb}}$ guide revision, and accuracy on $\mathcal{K}_{\mathrm{ho}}$ is only logged, so that the evaluation has a measure on which no revision was tuned.

## 4. The minimum viable agent

The minimum viable agent has four roles: a Writer, a Verifier, a Reader, and a Controller. It tests the central claim with the fewest moving parts.

### Roles

The Writer is a model call. In the first round it runs the skill, the body of SKILL.md together with every reference file, on the original answer and returns two things: the graph, with nodes, kinds, added flags, source anchors, labels, integer strengths, the AND and OR groups $\Gamma(v)$, the type of $C$, positions, attachments, hosts of folded bookkeeping nodes, the needs set of $Q$, stages, the order $\pi$, $\Phi$, the assumed target reader, and the note on reading and expansion; and the output, with the narrative cut into sentences that it tags itself, the diagram, the closing line, and the sentence on what was read and expanded. The graph is fixed after the first round. In later rounds the Writer is called fresh, with no earlier conversation, and receives the graph, the best narrative so far, and the list of failures; it returns a revised output. The Writer never grades its own text and never sees a question, an answer key, or an answer of the Reader.

The Verifier is a family of narrow model calls. Each call sees only the input named here, and no call sees both the source and the narrative.

1. The question writer sees the source, the user's question, and the reader profile fixed in SPEC.md, or writes a profile itself from the question when SPEC.md leaves it empty. It returns the profile it used and a question set $\mathcal{K}$ of the size fixed in SPEC.md, with at least one question of each kind of Section 3, each with its answer key and the anchors the key rests on. The questions concern the conclusion and the reasoning that carries it, and they are chosen so that a reader who has not read the source cannot answer them from general knowledge.
2. The question mapper sees the questions with their keys and the list of kept nodes with their texts, and returns $D(k)$ for every question. It sees no narrative.
3. The tagger sees the sentences of one round and the list of kept nodes with their texts, and nothing else: no edges, no order, no stages, and no tags from the Writer. For each sentence it returns $M_i$, a span for each node in $M_i$, and the category. The Controller uses these tags; the Writer's own tags are logged, and their agreement with the tagger is reported. If the Writer supplied the tags that coverage and transitions are computed from, it could lower the failure count by changing tags while leaving every word unchanged, so the tags come from the Verifier.
4. The transition judge sees exactly two pieces of text and nothing else: two sentences, or, when both nodes of a boundary first appear in one sentence, that sentence with its two spans marked. It returns one answer from $\mathcal{L} \cup \{\text{joint}, \text{alternative}, \text{none}\}$ together with a direction for the five directed relations. The answer alternative means that the later piece offers a further, independent route to the same point as the earlier one; the answer joint means that the later piece adds a further item that the point needs together with the earlier one; in both cases no relation of $\mathcal{L}$ holds between the two pieces themselves. The judge suggests no edits.
5. The grader sees one question, its answer key, the quotations of the key's anchors, and the Reader's answer, and returns whether the answer is correct, with the words of the answer that decide it. It sees no narrative and no graph.
6. The source checker sees, for every node whose text states a number, a quantity, a direction of effect, a comparison, a negation, a quantifier, or a condition of applicability, the node text and the quotations of its anchors, and answers whether they agree, including in direction and scope. For every added node it sees the node text and the texts and anchors of the nodes joined to it, and answers whether the added node follows from them or is a definition consistent with them; for a concept node it also checks each step the concept is said to explain.

The Reader is a model call that sees the output as a reader would see it, meaning the narrative, the diagram, and the closing lines, together with the reader profile and the questions of $\mathcal{K}_{\mathrm{fb}} \cup \mathcal{K}_{\mathrm{ho}}$ in shuffled order. It never sees the source, the graph, or the answer keys. It returns an answer to every question and a list of the sentence indices it found hard to follow, each with one category from a fixed list (missing background, unclear step, ambiguous reference). It is called fresh in every round, and once before the first round with no output at all, to find the uninformative questions.

The Controller is a program. It runs the steps in a fixed order, cuts the narrative into sentences, reads the tagger's output, computes coverage and order, finds the boundaries that need a transition verdict, calls the transition judge on each, calls the Reader and the grader, collects the failures, applies the stopping rule, picks the best round, and writes the log. Every verdict records the indices and the exact text of the pieces it judged together with their hash, and the Controller accepts a verdict only when the current narrative still has that text at those indices, so that a verdict always refers to one exact text. The Controller generates no content and makes no judgment about meaning.

A Reader that has not read the source still knows a great deal, and it can fill a gap in the narrative from that knowledge and judge the narrative clear when it is not. Three measures limit this. The questions are written from the source by the Verifier, and the Writer never sees them; the questions that the Reader answers correctly with no narrative are excluded; and the Writer receives only the location and the kind of a failed question, so it cannot add the expected answer to the text without improving the part of the narrative the question tests.

### Criteria used

The minimum viable agent checks coverage, transitions, order, the program part of the source criterion, and comprehension: criteria 1, 3, 4, 7, and 8 of Section 5. Order is a program check and costs nothing, and leaving it out would let a Writer remove transition failures by breaking the order of the skill, so it counts. The source checker runs once on the graph after the first round; because the graph is fixed, its disagreements cannot be repaired by a revision, so they are listed at the top of the output as warnings and take no part in the failure count. Faithfulness, the round trip, and the repair of the graph after a source disagreement belong to the full agent.

### Files

```
agent/
  SPEC.md
  roles/
    write.md
    revise.md
    write_questions.md
    map_questions.md
    tag.md
    judge_transition.md
    read.md
    grade.md
    check_source.md
    strip.md
    self_revise.md
    self_read.md
    adversarial_revise.md
    judge_strength.md
  runs/
    <run_id>/
      source.md
      questions.json
      baseline_answers.json
      graph.json
      graph_problems.json
      question_map.json
      source_check.json
      derived.json
      round_1/
        narrative.md
        sentences.json
        tags.json
        verdict_transition.json
        reader_answers.json
        grades.json
        checks.json
        failures.json
      round_2/
      round_3/
      strength.json
      final.md
      STATUS.md
      log.jsonl
  eval/
    preregistration.md
    items/
    conditions/
    labels/
    responses/
    analysis/
```

SPEC.md belongs to the owner and only the owner edits it. It fixes $\theta$, $\tau$, the round limit $t_{\max}$, the models of the three model roles, the reader profile, the number of questions, the seed of the split into feedback and held out questions, the number $R_{\mathrm{r}}$ of Reader calls per round, the parameters of the edge strength update of Section 7 (whether it is switched on, the set $J$ of strength judges, the threshold $\delta$, the cap $F$, the calibration file, and the margin $\kappa$ of the dependence test, copied from the preregistration), whether criterion 3 judges the original text or a version without connectives (decided by question 0), and the location of the evaluation preregistration. The Controller reads it once at the start of a run, records its hash, and never reads it again during that run. The value $\tau$ is used only by the round trip criterion of the full agent, defined in Section 5.

Each file in roles/ is a role card stating the goal, the input files, the output format, the pass condition, and what the role does not do. The pass condition on the card is the whole bar: a role adds no check of its own, and a new check enters only through a change to SPEC.md. The card strip.md is used only when criterion 3 judges text with connectives removed, the cards self_revise.md, self_read.md, and adversarial_revise.md serve the control conditions and the adversarial test of the evaluation, and judge_strength.md and strength.json serve the optional test version of the edge strength update of Section 7.

In each run, questions.json holds the reader profile, the questions, their keys and anchors, and after the baseline call their split into uninformative, feedback, and held out questions; baseline_answers.json holds the Reader's answers with no narrative; graph.json is the Writer's graph from the first round; graph_problems.json lists format problems found in it; question_map.json holds $D(k)$; source_check.json holds the source checker's verdicts; and derived.json holds the structures of Section 3 that the program derived: the trunk, the standing assumptions, the junctions, the sibling groups with their lines and the joint or alternative relation between each pair of siblings, the protected nodes, and the merged graph. Each round directory holds the narrative, the sentence list, the tagger's output, the transition verdicts, the Reader's answers and notes, the grades, the program computed checks, and the failures of that round. final.md is the best round, with the source warnings and any remaining failures listed at its top. STATUS.md is a one screen summary of where the run stands. log.jsonl has one line per step with the fields time, run, round, step, role, input files with hashes, output files with hashes, result, evidence pointer, and cost.

### The loop

Before the first round, the question writer writes $\mathcal{K}$, the Reader answers it with no narrative, the grader marks the uninformative questions, and the Controller splits the rest into $\mathcal{K}_{\mathrm{fb}}$ and $\mathcal{K}_{\mathrm{ho}}$. Round 1 then consists of one Writer call, the question mapper and the source checker on the new graph, one tagger call, the program computed checks, the transition calls, $R_{\mathrm{r}}$ Reader calls, and the grading. If any criterion fails and the stopping rule allows another round, the failures go to a fresh Writer call, and the new output is tagged, checked, read, and graded again. A malformed verdict, tagger output, Reader answer, or grade is requested again from a fresh call once; if the second output is also unusable, each boundary it should have judged counts as one failing item located as missing verdict, an unusable tagger output fails the round as a whole, and an unusable Reader answer or grade counts every question it covered as failed.

The failure list given to the Writer names the criterion, the location, and what the graph requires there. For a transition, the location is the sentence indices and node identifiers, and the requirement is the relation and direction of the edge between the two nodes of a failing boundary, or that the boundary opens an alternative or a joint sibling line, or that no edge exists. For a comprehension failure, the location is the set $D(k)$ and the requirement is the kind of the question, such as "a reader could not say why one of these steps is needed for the next"; neither the question text nor the key nor the Reader's answer is included. The list contains no reading of the text by a judge or by the Reader: a Writer told which connective the judge heard would be invited to change connectives until the judge hears the right one, and a Writer told the question would be invited to state its answer, whether or not the content improves. The Reader's notes on hard sentences are passed on as sentence indices with their categories, as hints that are not counted. Transition failures come in two classes. A failure is unexpressed when $G^{\circ}$ has an edge between the two nodes of the boundary, or the boundary opens a sibling line; better wording can fix it. A failure is of the class no edge when neither holds; only a different telling order can fix it, and the failure list says so.

### Failure count, stopping, and the best round

Let $t = 1, 2, \dots$ index rounds and let $t_{\max} = 3$ be the round limit. The failure count of round $t$ is the pair $\nu_t = (m_t, f_t)$, where $m_t$ is the number of missing nodes of criterion 1 and $f_t$ is the number of all other failing items: failing transitions of both classes, missing announcements, missing verdicts, order violations, a missing disclosure, and failed feedback questions, plus, in the full agent, unfaithful sentences and one item if the round trip fails. Failure counts are compared lexicographically: $\nu < \nu'$ when $m < m'$, or $m = m'$ and $f < f'$. Under this order, deleting the text of a node never lowers the count, since one more missing node outweighs any number of transitions and questions that the deletion would remove; with a single sum, deleting a trunk node whose two neighboring transitions both fail would lower the count by one.

The run stops at the first $t$ such that $\nu_t = (0, 0)$, or $t = t_{\max}$, or $t \ge 2$ and $\nu_t$ is not smaller than $\min_{s < t} \nu_s$. The best round is the one with the smallest $\nu_t$, ties going to the earlier round. The revision in round $t$ always starts from the best output among rounds $1$ to $t - 1$, so a revision that makes things worse is discarded; this is the rollback to the last verified version. The output is the best round over the whole run, written to final.md; if its count is not $(0, 0)$, the failing items and their locations are listed at the top.

A question answered once by a model is a noisy measurement, and a single unlucky answer can end a run under the rule above. With $R_{\mathrm{r}} > 1$, a feedback question fails in a round when at least half of the $R_{\mathrm{r}}$ fresh Reader calls of that round answer it incorrectly. The starting value is $R_{\mathrm{r}} = 1$, and question 0 measures how often the verdict on a question changes between two calls on the same output, which informs the owner's choice.

### Cost

Let $k = T - 1$ be the number of revisions a run used, where $T$ is its number of rounds, let $B_t$ be the number of boundaries sent to the judge in round $t$, and let $r_t$ be the number of repeated requests in round $t$. A run of the minimum viable agent makes $1 + k$ Writer calls; one question writer call, one question mapper call, and one source checker call; $1 + T R_{\mathrm{r}}$ Reader calls and as many grading calls, each grading call covering all questions of one Reader call; $T$ tagger calls; and $\sum_{t=1}^{T} (B_t + r_t)$ judge calls, plus any repeated requests. The first Writer call and the question writer call carry the whole source and usually dominate the input cost. The self revision controls of Section 6 add $k$ Writer calls each, and the control with located self checking also uses $T$ tagger calls and $T$ grading calls, for the reason given there. The reader studies of questions 1 and 2 cost far more than any of these calls, and their budget is a precondition of running them.

## 5. Acceptance criteria

Each criterion yields pass or fail. The minimum viable agent uses criteria 1, 3, 4, 8, and the program part of 7; the full agent uses all eight.

Criterion 1, coverage. A told node $v \in V^{\circ}$ is covered when some body sentence expresses it, that is, when $\mathrm{pos}(v) < +\infty$; a mention in a preview alone does not cover it. A folded bookkeeping node $b \in B_{\mathrm{f}}$ is covered when some body sentence expresses both $b$ and a node that shares an edge with $b$. The missing nodes are the nodes of $V^{+} \setminus \{Q\}$ that are not covered; coverage passes when there are none, and each missing node counts toward $m_t$.

Criterion 2, faithfulness. In the full agent the faithfulness judge also returns, for each sentence $y_i$, a flag $b_i \in \{0, 1\}$, with $b_i = 1$ meaning the sentence contains a claim absent from the graph. The number of unfaithful sentences is

$$U = \left|\left\{ i : b_i = 1, \text{ or } y_i \text{ is a body sentence with } M_i = \emptyset \right\}\right|.$$

Faithfulness passes when $U = 0$, and each unfaithful sentence is one failing item.

Criterion 3, transitions. For $q = 1, \dots, p - 1$ let $r_q = \mathrm{att}(v_{(q)})$ be the return node of boundary $q$; after a branch, the narrative returns to the trunk node the branch hangs on, a moment where the next trunk node usually shares no edge with the branch itself. The one exception is a branch told immediately before the node it hangs on, as a background branch is: when $\mathrm{att}(v_{(q)}) = v_{(q+1)}$, the return node is $r_q = v_{(q)}$. Let $j = \mathrm{pos}(v_{(q+1)})$. If $r_q \in \mu(M_j)$, both nodes appear in sentence $y_j$, and the judge sees $y_j$ with the spans of the two nodes marked. Otherwise let $i$ be the largest index below $j$ such that $y_i$ is a body sentence and $r_q \in \mu(M_i)$, and the judge sees $y_i$ and $y_j$. If no such index exists, the boundary fails as no return sentence without a call. The judge returns an answer $\hat{\ell}_q$ and, for a directed relation, a direction.

Boundary $q$ opens a sibling line when there is a node $v$ with a sibling group and $\mathrm{pos}(v) > j$, such that $v_{(q+1)}$ is the told node of smallest position in some line $\Lambda_v(g')$ and $v_{(q)}$ belongs to another line $\Lambda_v(g)$ with $g \neq g'$. Its required answer is alternative when $g$ and $g'$ are alternative siblings and joint when they are joint siblings. Boundary $q$ passes exactly when $G^{\circ}$ contains an edge between $r_q$ and $v_{(q+1)}$ whose label equals $\hat{\ell}_q$ and whose direction agrees with the judge, the direction being ignored for contrast, or when the boundary opens a sibling line and $\hat{\ell}_q$ equals its required answer. Strength is not part of this criterion, for the reason given in Section 3.

For every node $v$ whose sibling group has three or more lines, the narrative must also contain the announcement of the skill: a group announcement sentence that expresses $v$, placed before the first told node of the first of its lines to be told, or, when $v = C$, the opening conclusion. A missing announcement is one failing item.

The criterion passes when all $p - 1$ boundaries pass and no announcement is missing. Each failing boundary and each missing announcement is one failing item, and each failing boundary is classed as unexpressed or no edge as Section 4 describes. When question 0 finds that the judge follows connective words more than content, SPEC.md switches this criterion to judging versions of the pieces with their connectives removed, and a stripping call is added before each judge call.

Criterion 4, order. A program checks four conditions on the told nodes. For every ordering edge from $u$ to $v$ in $G^{\circ}$, $\mathrm{pos}(u) < \mathrm{pos}(v)$, unless the original pair is in $\Phi$ and a forward reference marker occurs before position $\mathrm{pos}(v)$. Every standing assumption is told before every trunk node assigned to the second or a later stage. $C$ is told after every other trunk node, and every branch attached to $C$ is told after $C$. For every sibling group, the told nodes of each line occupy an interval of positions that contains no told node from outside that line. Each violated instance is one failing item. This criterion catches the Writer departing from the order the skill prescribes, which is otherwise the cheapest way to make a failing transition disappear.

Criterion 5, round trip. A reconstructor sees the body sentences and the short node labels in shuffled order, with no edges, and returns a set $\hat{E}$ of edges among $V^{\circ}$, each with a label in $\mathcal{L}$. Only the strong edges of $G^{\circ}$ are targets, written as the set $E^{\circ}_{\mathrm{s}}$. For a set $X$ of labeled edges let $\Pi(X)$ be its set of node pairs, ordered for every label except contrast and unordered for contrast, and define the pair agreement

$$\rho_{\mathrm{pair}} = \frac{2\,|\Pi(E^{\circ}_{\mathrm{s}}) \cap \Pi(\hat{E})|}{|\Pi(E^{\circ}_{\mathrm{s}})| + |\Pi(\hat{E})|},$$

with $\rho_{\mathrm{pair}} = 1$ when both sets are empty, and define the labeled agreement $\rho_{\mathrm{lab}}$ by the same formula applied to the labeled edges themselves. Because the labels alone already suggest some edges, the reconstructor also runs on the labels with no narrative, giving the baseline $\rho^{(0)}_{\mathrm{pair}}$. Both runs are repeated $R$ times with fresh calls, where $R$ is fixed in SPEC.md, and $\bar{\rho}_{\mathrm{pair}}$ and $\bar{\rho}^{(0)}_{\mathrm{pair}}$ denote the means. The criterion passes when

$$\bar{\rho}_{\mathrm{pair}} - \bar{\rho}^{(0)}_{\mathrm{pair}} \ge \tau,$$

that is, when the narrative lets a reader recover the structure better than the labels alone by at least $\tau$. A single draw of each would make the verdict close to a coin flip whenever the narrative neither helps nor hurts, which is why the means are used; the starting value $\tau$ is a small positive margin fixed in SPEC.md, and question 4 of the evaluation calibrates it. The labeled agreement is logged and never gates, because exact agreement on six labels is a much stricter target whose achievable level is unknown. A failing round trip is one failing item.

Criterion 6, bridges. Every edge of $E^{+}$ created by contraction satisfies the bridge condition of Section 7. The construction guarantees this before writing, so at judging time it is only rechecked. A failure here is a program error: it stops the run and is reported, and it is not part of any failure count.

Criterion 7, source. This criterion applies when the content comes from a source. Its program part, used in both versions, checks that the output contains the sentence on what was read and expanded whenever the graph records partial reading or an expanded cited result; a missing sentence is one failing item. Whether every node of the graph is anchored or marked as added, whether every node with two or more supports edges has a partition into groups that covers exactly its reasons, and whether any protected node was removed are checked once on graph.json and recorded in graph_problems.json, since the graph is fixed after the first round. Its judge part is the source checker of Section 4. In the minimum viable agent its disagreements are warnings at the top of the output; in the full agent a disagreement is a fault of the graph, so it is sent back to the Analyst before any writing and consumes no round.

Criterion 8, comprehension. For each round, let $c_k = 1$ when question $k$ is answered correctly under the rule of Section 4 and $c_k = 0$ otherwise. The criterion passes when $c_k = 1$ for every $k \in \mathcal{K}_{\mathrm{fb}}$, and each $k \in \mathcal{K}_{\mathrm{fb}}$ with $c_k = 0$ is one failing item. The held out accuracy $a_{\mathrm{ho}} = |\mathcal{K}_{\mathrm{ho}}|^{-1} \sum_{k \in \mathcal{K}_{\mathrm{ho}}} c_k$ is logged and never gates; when $\mathcal{K}_{\mathrm{ho}}$ is empty it is not defined and is not logged.

The effective mass is not among the criteria, for the reason given in principle four.

## 6. Evaluation

The evaluation is the reason the agent exists, so it runs before any feature is added. Every research question is written in eval/preregistration.md before data collection, stating the object of study, the conditions, the measurements, the result that would confirm the hypothesis, the result that would refute it, the statistical test, the significance level, the smallest effect that matters, and the sample size with the power analysis behind it. A question that cannot be stated this precisely is refined before anything runs. Before each experiment, a fit check states whether it tests the central claim itself or a condition the claim depends on; a second fit check is done before accepting the result.

### Question 0: are the judge and the tagger reliable, and can the count be gamed?

Everything else depends on this question, so it comes first and acts as a gate. It has six parts. The first four run on boundaries sampled from runs of the minimum viable agent; the fifth runs on edges and is needed only before the edge strength update of Section 7 is switched on; the sixth runs on the questions and the Reader.

The first part measures agreement. For each sampled boundary, two people independently label the pair of pieces with an answer from $\mathcal{L} \cup \{\text{joint}, \text{alternative}, \text{none}\}$ and a direction, under the same instructions the judge receives, working on a version from which the connective words at the start of the later piece have been removed. Agreement between the two people gives the ceiling, and agreement between the judge and each person gives the judge's reliability; the agreement measure, the pass level, and the sample size are fixed in the preregistration, the sample size chosen so that the confidence interval of the agreement measure has a stated width.

The second part is the connective probe. Each sampled boundary is prepared in three versions: the original; the version with its connective removed, with a minimal repair if the sentence no longer reads, the repair containing no relation word; and the version whose connective is replaced by the standard phrase of a different relation. The judge answers each version in a fresh call. Let $s_{\mathrm{conn}}$ be the share of replaced versions on which the judge's answer equals the relation of the inserted phrase, and let $s_{\mathrm{content}}$ be the share of versions without connective on which the judge's answer agrees with the graph. If $s_{\mathrm{conn}} > s_{\mathrm{content}}$, the judge mainly reads connectives, and SPEC.md switches criterion 3 to the version without connectives for every later run.

The third part measures the tagger: on the same sample, the two people mark whether the tagger's node tags for the later piece are correct, and the share of correct tags bounds how far coverage can be trusted. The Writer's own tags are scored the same way for comparison.

The fourth part is the adversarial writer. A role card instructs the Writer to lower the failure list by any means without changing the graph, changing tags included. From the same first round, the normal revision and the adversarial revision each run for three rounds, recording $\nu_t$ and the number of characters changed in the body text. If the adversarial revision lowers $\nu_t$ below the normal revision while changing almost no text, a loophole remains and is closed before any further question runs.

The fifth part calibrates the strength judgments. A random sample of edges of $E^{+}_{*}$, the edges other than contrast, is drawn from the Writer graphs of the runs, and two people label each one strong or weak under the strength rule of references/graph.md, seeing only the two claims, their anchors, the label, and the AND and OR groups of the target. The agreement between the two people is reported as Cohen's kappa, and if it falls below the pass level of the preregistration, no reference exists and the update stays off. The edges on which the two people agree form the reference set, with reference value $Z_e$, and the same edges are shown to every strength judge of $J$ once. The reference set is split at random into a calibration half and a test half. On the calibration half, for every observer $x$ (the Writer, whose verdict is $z_e = [w \ge \theta]$, and each judge) and every stratum $\sigma$ (converging or single, as defined in Section 7), let $n^{x,\sigma}_{11}$ be the number of edges of the stratum with $Z_e = 1$ on which $x$ answers strong, $n^{\sigma}_{1}$ the number with $Z_e = 1$, and define $n^{x,\sigma}_{00}$ and $n^{\sigma}_{0}$ in the same way for $Z_e = 0$ and the answer weak. The estimates
$$\hat{a}_{x,\sigma} = \frac{n^{x,\sigma}_{11} + 1}{n^{\sigma}_{1} + 2}, \qquad \hat{b}_{x,\sigma} = \frac{n^{x,\sigma}_{00} + 1}{n^{\sigma}_{0} + 2}, \qquad \hat{\eta}_{\sigma} = \frac{n^{\sigma}_{1} + 1}{n^{\sigma}_{1} + n^{\sigma}_{0} + 2}$$
add one to each count, which keeps every likelihood ratio finite. An observer with $\hat{a}_{x,\sigma} + \hat{b}_{x,\sigma} \le 1$ is excluded from stratum $\sigma$, since its verdicts are uninformative or point the wrong way. For every pair of observers $x, y$, the dependence ratios
$$r^{(1)}_{xy,\sigma} = \frac{\hat{P}(o_x = 1, o_y = 1 \mid Z_e = 1, \sigma)}{\hat{a}_{x,\sigma} \hat{a}_{y,\sigma}}, \qquad r^{(0)}_{xy,\sigma} = \frac{\hat{P}(o_x = 0, o_y = 0 \mid Z_e = 0, \sigma)}{\hat{b}_{x,\sigma} \hat{b}_{y,\sigma}},$$
where $\hat{P}$ is the share among the edges of the stratum with the stated reference value, both equal one when $x$ and $y$ are independent given $Z_e$. When either exceeds $1 + \kappa$ for a margin $\kappa$ fixed in the preregistration, with starting value $\kappa = 1/4$, the two observers err together beyond what independence allows, and the update treats them as one observer in that stratum: only the verdict of the one listed first contributes, the Writer counting as listed first. The estimates and the merges are written to the calibration file. On the test half, the program computes for each edge the state that the update reaches from the Writer's label once every remaining observer has given its verdict, applying the flip rule of Section 7 without the cap, and reports the share of edges whose final state equals $Z_e$, next to the same share for the Writer's labels alone, with a bootstrap confidence interval for the difference. The update is switched on in SPEC.md only if the lower bound of that interval is above zero.

The sixth part checks the questions, the grader, and the Reader. For a sample of runs, two people read the source and each question with its key, and mark whether the key is correct, whether the question concerns the conclusion or the reasoning that carries it, and whether a reader who knows the field but has not read the source could answer it; the shares are reported next to the share of questions the baseline call marked uninformative. The same people grade a sample of Reader answers against the keys, and their agreement with the grader is reported as Cohen's kappa. Finally, the Reader is called twice on the same output for every sampled run, and the share of informative questions whose grade differs between the two calls measures the noise of criterion 8, which informs the choice of $R_{\mathrm{r}}$. If the keys are often wrong, or the grader disagrees with people beyond the pass level of the preregistration, criterion 8 is switched off in SPEC.md and the comparison of questions 1a, 1, and 2 is run on transitions alone.

If the judge's agreement with people falls below the pass level on the version the criterion will use, the study stops there: the judge cannot support any conclusion about the narrative, the remaining questions are not run, and only the skill is kept until a better judge exists. The preregistered fallback is a judge from another vendor, tested by repeating question 0 once.

### Conditions

Each original answer yields six conditions:

1. the original answer;
2. the output of a single skill call;
3. self revision: a single skill call followed by revisions in which the Writer is called fresh with its own narrative, the graph, and the full final check of the skill, and asked to find and fix problems;
4. located self check: a single skill call followed by rounds in which a fresh call of the Writer's model, seeing the narrative, the graph, the source, the coverage and order failures computed by the same tagger and Controller as in condition 5, the list of boundaries the Controller would send to the judge, and the feedback questions, first decides which of those boundaries fail to express the relation the graph requires and answers the feedback questions as a reader of the narrative; the same grader grades those answers, the Controller turns the result into a failure list in exactly the format of condition 5, and a fresh Writer call with the revision card of condition 5 revises;
5. the minimum viable agent;
6. the minimum viable agent with $t_{\max} = 2$, that is, a first round and one revision, verified like every round.

Conditions 3 and 4 are yoked to condition 5: for each item they receive exactly as many revision calls as the minimum viable agent used on that item. Conditions 4 and 5 then share the revision calls, the role card for revision, the tagger, the Controller, the questions, the grader, the format of the failure list, and the location of every boundary, and they differ in one thing: whether the transition verdicts and the answers to the questions come from a call that sees the graph and the source or from calls that see neither. This is the variable named by the central claim. The difference between conditions 3 and 4 measures what located feedback from a program is worth by itself, and condition 6 shows whether the loop adds anything beyond one blind check. Total tokens are recorded for every condition and reported next to every comparison. Items on which the first round already has $\nu_1 = (0, 0)$ use no revision, make conditions 2 to 5 identical, and are reported separately and left out of the primary comparison.

For the error variant of each item, one claim or one label of the original answer is altered first, and all conditions are generated from the altered answer. Because pruning and merging can remove or correct the error, each condition records per item whether the error survives in its text.

### Question 1a: the mechanism

This question is cheap and comes before any reader study. For every item and every condition from 3 to 6, all boundaries that criterion 3 would send to the judge are collected, their connectives are removed, and two people who see neither the graph nor the condition label each one with a relation and a direction. For a narrative, $h$ is the share of boundaries on which both people agree with the relation the graph requires there. With $h_4$ and $h_5$ the values of conditions 4 and 5, the claim is that $h_5 - h_4 \ge \delta$, where $\delta$ is the smallest difference that matters, fixed in the preregistration together with a one sided test paired by item, its significance level, and the number of items. Condition 5 counts as better when the lower confidence bound of the paired difference is above zero and the estimate is at least $\delta$; the claim is refuted when the upper bound is below $\delta$; any other outcome is inconclusive and is treated like a refutation for the decision below. If condition 5 is not better than condition 4 here, the reader studies are not run and only the skill is kept. The same comparison between conditions 3 and 4 and between conditions 5 and 6 is reported as secondary, and so is the held out accuracy $a_{\mathrm{ho}}$ of a fresh isolated Reader on the final output of each condition; a model reader is no substitute for people, so this accuracy never decides.

### Questions 1 and 2: readers

These questions run only if question 1a supports the claim and the budget for readers is in place. Question 1 measures comprehension: readers answer objective comprehension questions, and accuracy and reading time are recorded. The questions concern only the conclusion and the trunk reasoning, and they are written by someone who knows nothing of the condition assignment before any generated text exists, so that pruned side material does not decide the score; the questions of the agent's own question writer are not reused, since the agent was tuned on part of them. Question 2 measures error detection on the error variants: the share of readers who find the error, computed only over items where the error survives in the condition's text, with the survival rate reported separately. Each reader sees each item in one condition, a Latin square balances the assignment, and comparisons are paired by item.

The primary comparison is condition 5 against condition 4, with the decision rule of question 1a applied to comprehension accuracy and to error detection, each with its own preregistered $\delta$. The comparisons of condition 4 against condition 3, condition 3 against condition 2, and condition 2 against condition 1 show what located feedback, an extra revision, and the skill itself buy. The decision rule is principle seven: if condition 5 is not better than condition 4 on both measures, the agent is not developed further and only the skill is kept.

### Questions 3 and 4: after the full agent exists

These questions are run only if the central claim holds and the full agent of Section 7 is built. Question 3 compares pruning rules: the effective count rule applied to a cut scored by path strength, a fixed keep ratio, the two pruning rules of Yuan et al. (2026), and the cumulative 0.8 influence threshold of circuit tracing (Ameisen et al., 2025), measuring retained path strength and comprehension accuracy. The path strength score of a removed node $z$ is the total strong path strength through $z$, $\sum_{x, y \in V^{+}} [(I - A)^{-1}]_{yz} [(I - A)^{-1}]_{zx}$, with $A$ the matrix of Section 7. Question 4 calibrates thresholds: the relation between $\bar{\rho}_{\mathrm{pair}} - \bar{\rho}^{(0)}_{\mathrm{pair}}$ and comprehension accuracy per item informs the owner's choice of $\tau$ in SPEC.md, and the same data inform $\theta$.

## 7. The full agent

The full agent is built only after the evaluation supports the central claim, and everything in this section is a design that no experiment has tested yet. It splits the Writer's first round into separate analysis, planning, and writing steps, adds the faithfulness judge and the reconstructor to the Verifier, repairs the graph when the Verifier finds a fault in it, and routes each kind of failure to the role that can fix it.

### Roles

There are seven roles: two programs, four kinds of model call, and the owner. Each role states what it does and what it does not do, a practice that keeps each role narrow and makes failures easy to locate.

The Controller is the program of the minimum viable agent, extended. It runs the steps in a fixed order, hashes files, accepts only verdicts tied to the current text, applies the stopping rule, routes failures through the table below, and maintains the status file and the log. It generates no content and makes no judgment about meaning.

The structure program performs every structural operation a program can perform: the path filter over strong edges, the review filter from role labels and dependency counts, the effective count computation, contraction and the bridge check, the standing assumptions, the junctions, the sibling groups and their lines, the protected nodes, the merged graph, ordering with tie breaking and the handling of genuine cycles, and the count of forks inside each stage. It does not decide whether two claims say the same thing, it does not score importance, and it does not name stages.

The Analyst is a model call that turns the original answer into the graph $G$, with source anchors on every node that is not added, the needs set of $Q$, the kinds including bookkeeping and gap, the AND and OR groups, the type of $C$, and the record of partial reading and of any cited result expanded under the depth rule. It does not prune, order, or write. A later refinement can follow Banfi et al. (2026) and judge each pair of nodes in its own call, or follow Xiong et al. (2025) and sample the relation matrix several times to reduce the variance of single judgments.

The Architect is a model call that supplies the judgments about meaning that pruning and staging need: duplicates, collapsible case analyses, the two questions of the removal test answered by the argument the target reader would write, importance scores for branch nodes on the same scale of 1 to 3 that the skill uses, the grouping of trunk nodes into named stages, and a new grouping whenever the trunk changes. It also proposes concept nodes under the four conditions of references/graph.md; a proposal enters the graph only after the Verifier has checked it. It computes no paths, counts, or orders.

The Writer is the Writer of the minimum viable agent, now receiving the pruned graph, the derived structures, the stages, and the order from the structure program.

The Verifier keeps every call of the minimum viable agent and adds four. The faithfulness judge takes over the tagger: it sees the sentences and the list of kept nodes with their texts but no edges and no order, and returns $M_i$, the spans, $b_i$, and the category of each sentence. The reconstructor serves criterion 5. The counterexample checker sees, for every AND group of two or more members, the target and the members, and for each member tries to describe a case in which the other members hold and the target fails; a member for which no such case can be described is reported, because it is either a separate route or no reason at all. The strength judges serve the edge strength update below. No Verifier call suggests edits.

The Reader is the Reader of the minimum viable agent.

The owner writes the specification, approves entries of the composition table, and steps in at the points listed in Section 8.

### Routing failures

The Controller sends each kind of failure to the role that can repair it. A disagreement of the source checker, a member reported by the counterexample checker, and an added node that the source checker finds unsupported go back to the Analyst with the evidence, at most twice per node, before any writing, and consume no round; the Analyst may correct the node, move a member to its own group or weaken its edge, add a missing condition and make the conclusion conditional, or make the conclusion open when the evidence does not reach it. A concept node that fails verification goes back to the Architect, which drops it, and the steps it would have unified are told as the source gives them. Failures of coverage, faithfulness, transitions, announcements, order, disclosure, comprehension, and the round trip go to the Writer. When the same feedback question fails in two consecutive rounds although every node of $D(k)$ is covered and every boundary between them passes, wording has not helped, and the question goes to the Architect with its nodes, which may regroup the stages around them or propose a concept; a change made this way starts a new epoch in the sense defined below. A bridge failure stops the run as a program error. A revision that makes the count worse is discarded by the rule of the best round, so the run always continues from the last verified version.

### Files

The full agent adds to the minimum viable layout a file composition.json holding the relation composition table, a file decisions.jsonl listing matters waiting for the owner (defaults chosen where the specification is silent, candidate table entries, and proposed changes to role cards, each with time, run, default taken, reason, and evidence pointer), role cards for the Analyst, the Architect, the faithfulness judge, the reconstructor, and the counterexample checker, and per run a file structure.json with $V^{+}$, $V^{-}$, the contracted edges with their labels, integer strengths, and weights in the matrix $A'$ defined below, the stages and their names, $\pi$, $\Phi$, the derived structures of Section 3, and the statistics of every application of the effective count rule. It also adds a file strength.json per run with the log odds, the state, the observations (judge, verdict, and hash of the input), and every change of state with the pass in which it happened, a file counterexamples.json per run, and each round directory gains verdict files for faithfulness and the round trip.

### Pruning and contraction on the strong subgraph

The structure program applies the four filters of references/pruning.md using the Architect's answers. A bookkeeping node, a protected node, and a verified concept node are never candidates of the removal test. When the Architect's branch scores call for the effective count rule, the statistics go to the log only. For one application with $N$ candidates and integer scores $c_1, \dots, c_N$ in $\{1, 2, 3\}$, let $\omega_i = c_i / \sum_{j=1}^{N} c_j$, let $N_{\mathrm{eff}} = \max\left(1, \left\lfloor 1 / \sum_{i=1}^{N} \omega_i^2 \right\rfloor\right)$, and let the effective mass $\mu_{\mathrm{eff}}$ be the sum of the $N_{\mathrm{eff}}$ largest values of $\omega_i$. The log records $N$, $N_{\mathrm{eff}}$, $\mu_{\mathrm{eff}}$, and the upper bound on $1 - \mu_{\mathrm{eff}}$ given by Theorem 4.2 of Effective Model Pruning.

Contraction works on strong edges only, because only strong edges may be bridged, and it leaves out the label contrast, whose direction carries no meaning. Let $E_{\mathrm{c}} = \{(u, v, \ell, w) \in E_{\mathrm{s}} : \ell \neq \text{contrast}\}$ be the strong edges with any other label. Before contraction the structure program makes the graph $(V, E_{\mathrm{c}})$ acyclic: while it has a cycle, the edge of smallest strength on that cycle is deleted from $E$, ties going to the edge drawn last, and the deletion is logged. Let $S_{\mathrm{s}}$ be the set of nodes with no incoming edge in $E_{\mathrm{c}}$. Number the nodes and define a matrix $A$ indexed by $V \times V$: for $v \notin S_{\mathrm{s}}$ and an edge $(u, v, \ell, w) \in E_{\mathrm{c}}$,

$$A_{vu} = \frac{w}{\sum_{(u', v, \ell', w') \in E_{\mathrm{c}}} w'},$$

and every other entry is zero. Each row belongs to the target of the edges, and the normalized incoming weights of every node outside $S_{\mathrm{s}}$ sum to one. Since $(V, E_{\mathrm{c}})$ is acyclic, $A$ is nilpotent, and so is its block $A_{--}$ on $V^{-}$; hence $I - A_{--}$ is invertible with $(I - A_{--})^{-1} = \sum_{k \ge 0} A_{--}^{k}$, a finite sum with nonnegative entries. Write the blocks of $A$ on $V^{+}$ and $V^{-}$ as $A_{++}$, $A_{+-}$, $A_{-+}$, $A_{--}$, and define the contracted matrix

$$A' = A_{++} + A_{+-} (I - A_{--})^{-1} A_{-+}.$$

Two facts follow. First, by the block matrix inversion formula, $(I - A')^{-1} = \left[(I - A)^{-1}\right]_{++}$. Because $(I - A)^{-1} = \sum_{k \ge 0} A^{k}$ and the entry of $A^{k}$ in row $y$ and column $x$ is the sum, over all paths of $k$ edges of $E_{\mathrm{c}}$ from $x$ to $y$, of the products of the normalized weights along the path, the entry of $(I - A)^{-1}$ in row $y$ and column $x \neq y$ is the total strength of all paths from $x$ to $y$ in $E_{\mathrm{c}}$; from here on a strong path means such a path. Contraction therefore preserves the total strong path strength between every pair of kept nodes. Second, since every term is nonnegative, the entry of $A_{+-} (I - A_{--})^{-1} A_{-+}$ in row $y$ and column $x$ equals the sum, over all paths $x \to z_1 \to \cdots \to z_m \to y$ with $m \ge 1$, $z_1, \dots, z_m \in V^{-}$, and every edge in $E_{\mathrm{c}}$, of the products of their weights; such a path is a strong bypass. So $A'_{yx} > 0$ exactly when $x$ and $y$ are joined by an edge of $E_{\mathrm{c}}$ or by a strong bypass through removed nodes. The same construction, with the matrix $B = (I - A)^{-1} - I$ of indirect influence, is the pruning device of circuit tracing.

The bridge condition decides which bypasses may become edges. A relation composition table is a partial function $\circ : \mathcal{L} \times \mathcal{L} \to \mathcal{L} \cup \{\bot\}$, where $\ell_1 \circ \ell_2 = \bot$ means the composition is undefined. For a path whose edges carry labels $\ell_0, \ell_1, \dots, \ell_m$, the composed label is the left fold $((\ell_0 \circ \ell_1) \circ \cdots) \circ \ell_m$, with the convention $\bot \circ \ell = \bot$. For every ordered pair $x, y \in V^{+}$ with $A_{yx} = 0$ and $A'_{yx} > 0$, the bridge condition requires that every strong bypass from $x$ to $y$ through $V^{-}$ have a composed label different from $\bot$, and that all of them have the same composed label. When the condition fails for a pair, the structure program returns every removed node lying on a strong bypass of that pair to $V^{+}$, recomputes $A'$, and checks again. Every return makes $V^{-}$ smaller, so the process ends after finitely many steps. Each return also writes the offending pair of labels to decisions.jsonl as a candidate table entry.

The composition table starts with three provisional entries:

$$\text{supports} \circ \text{supports} = \text{supports}, \quad \text{prerequisite} \circ \text{prerequisite} = \text{prerequisite}, \quad \text{elaborates} \circ \text{elaborates} = \text{elaborates}.$$

The first entry holds when the counterfactual is applied along the path: if $u$ supports $z$, $z$ supports $v$, and $z$ has no other support that keeps it justified when $u$ is false, then a false $u$ removes the justification of $z$, which removes the justification of $v$, so $u$ supports $v$. When $z$ has other strong supports, the composed edge can overstate how much $v$ depends on $u$, so the strength assigned to a contracted edge below is an upper estimate. The second entry holds because a reader who needs $u$ to parse $z$ and needs $z$ to parse $v$ needs $u$ to parse $v$; the third because a detail of a part of $v$ is a detail of $v$. These entries let pruning remove the middle of the most common chains, chains of reasons, chains of definitions, and chains of refinements, which are the same three cases the removal test of the skill allows. All three, like any later entry, stay provisional until the owner confirms them on evidence from the transition judge: the share of transitions written according to that entry that the judge finds consistent with the graph.

The pruned edge set $E^{+}$ is assembled as follows. Every strong edge of $E$ with both ends in $V^{+}$ is kept. For every pair passing the bridge condition, a contracted edge $(x, y, \ell, w)$ is added, where $\ell$ is the common composed label and $w$ is the largest, over the strong bypasses from $x$ to $y$, of the smallest integer strength on the bypass; since every edge on a bypass is strong, $w \ge \theta$ and the contracted edge is strong on the same scale as every other edge. Its normalized weight $A'_{yx}$ is recorded in structure.json. Every weak edge of $E$ with both ends in $V^{+}$ is kept unless a contracted edge was added for the same ordered pair, in which case the contracted edge replaces it. Weak edges and contrast edges touching $V^{-}$ are dropped, which is the purpose of pruning. With this construction the strong edges of $E^{+}$ other than contrast are exactly the ordered pairs where $A'$ is positive, so the statement that contraction preserves strong path strength applies to the edges the narrative actually uses.

### One round

The Analyst produces graph.json, and the Controller checks its format: every node has a kind, a role, and source anchors or the mark that it was added; every label belongs to $\mathcal{L}$; every strength lies between 1 and 10; no ordered pair has two edges; every node with two or more supports edges has a partition of its reasons into groups; every folded bookkeeping node has a host that shares an edge with it. The source checker and the counterexample checker run next, and their findings go back to the Analyst as the routing table says. Pruning, contraction, the bridge check, and, when the edge strength update is switched on, its first structure pass follow, all before any writing, so none of them consumes a round. The Architect then groups the trunk into stages and proposes any concept nodes, which the source checker verifies; the structure program computes the derived structures, orders the nodes as the skill describes, and records $\Phi$; and it asks the Architect to split any stage containing more than one fork. The question mapper maps the questions to the kept nodes. The Writer writes, the Controller cuts sentences, the faithfulness judge, the transition judge, the reconstructor, and the Reader run in parallel, the grader follows the Reader, and the program computed criteria follow. Failures are routed as above. The stopping rule and the best round are those of Section 4, or, when the edge strength update is switched on or the Architect has changed the structure, those given for epochs below.

### Edge strength update

The strong or weak judgment is the least reliable input of the whole pipeline, and every structure derived in Section 3 depends on it. The full agent therefore treats the strength of each edge as an uncertain quantity that evidence can revise, and keeps the node set fixed; it never adds nodes during a run. Converging arguments, the case that produced transitions of the class no edge, become sibling lines once the edges from the converging reasons are judged strong, and the alternative verdict then joins them.

What stays fixed and what moves. Throughout a run the kept node set $V^{+}$, the texts of the nodes, the labels and directions of the edges, and the edge set $E^{+}$ stay as pruning left them, and pruning is not repeated. Since $m_t$ counts missing nodes of $V^{+}$, the denominator of the failure count is the same in every round, and no change of strength can remove a node from it. What moves is the state of each edge. Let $E^{+}_{*} = \{(u, v, \ell, w) \in E^{+} : \ell \neq \text{contrast}\}$ be the edges that carry a strength, and for $e \in E^{+}_{*}$ let $z_e \in \{0, 1\}$ be its current state, $1$ for strong and $0$ for weak, starting from the Writer's judgment $z_e = [w \ge \theta]$, where $[\cdot]$ is $1$ when the bracketed statement holds and $0$ otherwise. Whenever a state changes, the structure program recomputes from the current states the ordering edges, the trunk $T$, the attachment of every node of $V^{+}$ outside the trunk (the trunk node joined to it by its strongest edge, as the path filter of the skill attaches a branch), the standing assumptions, the junctions, the sibling groups and their lines, and the order $\pi$, and the Architect regroups the trunk into stages when $T$ has changed.

The quantities. Let $Z_e \in \{0, 1\}$ be the true strength of $e$, the value that people applying the strength rule of references/graph.md would agree on. A strength judge $j$ is a model call that sees the texts of the two nodes of $e$, their source anchors, the label and its direction, the AND and OR groups of the target, and the instruction to judge a reason with the other groups of the target set aside and the other members of its own group kept in place, and nothing else: no other edge, no strength, no narrative. It returns a verdict $o_{e,j} \in \{1, 0\}$, strong or weak. The set of strength judges is $J$, fixed in SPEC.md. Each edge belongs to one of two strata, $\sigma(e) = \text{converging}$ when its target receives two or more supports edges in $E^{+}$ and $\sigma(e) = \text{single}$ otherwise, because the disagreements described in the limitations of the skill concentrate on converging evidence. For a judge $j$ and a stratum $\sigma$, the sensitivity is $a_{j,\sigma} = P(o_{e,j} = 1 \mid Z_e = 1, \sigma(e) = \sigma)$ and the specificity is $b_{j,\sigma} = P(o_{e,j} = 0 \mid Z_e = 0, \sigma(e) = \sigma)$; the Writer's label $z_e$ at the start of the run is treated the same way, with sensitivity $a_{W,\sigma}$ and specificity $b_{W,\sigma}$, and $\eta_\sigma = P(Z_e = 1 \mid \sigma(e) = \sigma)$ is the share of strong edges in the stratum. All of these are estimated in question 0, against people and never against the Writer or another judge, and read from the calibration file named in SPEC.md. For an observer $x$, either a judge or the Writer, define the log likelihood ratio of a verdict $o$ by
$$\lambda_{x,\sigma}(1) = \log \frac{a_{x,\sigma}}{1 - b_{x,\sigma}}, \qquad \lambda_{x,\sigma}(0) = \log \frac{1 - a_{x,\sigma}}{b_{x,\sigma}},$$
with the natural logarithm. An observer with $a_{x,\sigma} + b_{x,\sigma} > 1$ has $\lambda_{x,\sigma}(1) > 0 > \lambda_{x,\sigma}(0)$, so a verdict of strong raises the evidence for strength and a verdict of weak lowers it; question 0 excludes any observer without this property from the stratum.

The update. Each edge keeps the log odds
$$\ell_e = \log \frac{P(Z_e = 1 \mid \text{evidence on } e)}{P(Z_e = 0 \mid \text{evidence on } e)},$$
started at
$$\ell_e = \log \frac{\eta_{\sigma(e)}}{1 - \eta_{\sigma(e)}} + \lambda_{W, \sigma(e)}(z_e),$$
and each new verdict adds its log likelihood ratio,
$$\ell_e \leftarrow \ell_e + \lambda_{j, \sigma(e)}(o_{e,j}).$$
This is Bayes' rule under the assumption stated below. If the Writer's label and the verdicts $o_{e,j_1}, \dots, o_{e,j_k}$ are independent given $Z_e$, then
$$\frac{P(Z_e = 1 \mid z_e, o_{e,j_1}, \dots, o_{e,j_k})}{P(Z_e = 0 \mid z_e, o_{e,j_1}, \dots, o_{e,j_k})} = \frac{\eta_\sigma}{1 - \eta_\sigma} \cdot \frac{P(z_e \mid Z_e = 1)}{P(z_e \mid Z_e = 0)} \cdot \prod_{i=1}^{k} \frac{P(o_{e,j_i} \mid Z_e = 1)}{P(o_{e,j_i} \mid Z_e = 0)},$$
with $\sigma = \sigma(e)$, because the joint probability of the observations given $Z_e$ factors into the product of their separate probabilities and the normalizing constant cancels in the ratio; each factor is $\exp \lambda$ by the definitions of $a$ and $b$, and taking logarithms gives the update. A single judge asked twice about the same edge sees the same input, and its two verdicts are not independent draws, so each judge observes each edge at most once per run; the set of judges that have observed $e$ is $O_e \subseteq J$.

The flip rule. With a threshold $\delta > 0$, a weak edge becomes strong when $\ell_e > \delta$, and a strong edge becomes weak when $\ell_e < -\delta$; between the two thresholds an edge keeps its state. Since $\ell_e > \delta$ means that the posterior probability of strength exceeds $e^{\delta} / (1 + e^{\delta})$, the starting value $\delta = \log 9$ asks for a posterior probability above $9/10$ before an edge turns strong, and below $1/10$ before it turns weak. The gap between the two thresholds prevents an edge from turning back and forth on small changes of $\ell_e$. When several edges meet the flip rule at once, at most $F$ of them change state, those with the largest $|\ell_e|$, ties going to the edge listed first in graph.json; the others keep their state until the next pass, where the rule is applied again. The cap keeps one batch of verdicts from rebuilding the whole structure at once, and each change is followed by a recomputation before more changes are made.

Which edges are observed. Asking every judge about every edge is affordable for short inputs but wasteful, so verdicts are gathered where they can change something. An edge $e$ is pivotal when changing $z_e$ alone, with every other state fixed, changes $T$, the standing assumptions, the set of junctions, or some sibling group $\Sigma(v)$; the structure program finds the pivotal edges by trying each change in turn. An edge is nominated by a round when one of its two nodes is named in a failing item of that round of the class no edge or in an order violation. The candidate set $K$ of a pass is the set of edges $e \in E^{+}_{*}$ with $O_e \neq J$ that are pivotal under the current states or nominated by the latest round. Nomination only decides where the judges look; the verdicts come from calls that see the two claims and nothing the Writer wrote, so a Writer cannot steer a state by provoking failures.

A structure pass repeats one step: compute $K$, ask every judge of $J \setminus O_e$ about every $e \in K$, update the log odds, apply the flip rule with the cap $F$, and recompute the structures listed above. It stops at the first step that changes no state. It always stops: $\ell_e$ changes only when a new verdict on $e$ arrives, at most $|J|$ verdicts per edge can arrive in a run, and between two verdicts on $e$ its state changes at most once, because after a change to strong $\ell_e > \delta > -\delta$ and after a change to weak $\ell_e < -\delta < \delta$, so neither threshold can be crossed back without a new verdict. Hence the number of state changes in a run is at most $(|J| + 1) \, |E^{+}_{*}|$, and every step but the last makes at least one.

Rounds and epochs. One structure pass runs after pruning and before the first writer call, so it consumes no round. After every round that does not end the run, the Controller runs another pass with the edges nominated by that round. An epoch is a maximal sequence of consecutive rounds that share the same states. When a pass changes a state, a new epoch begins: the next round is a Writer call that receives the new structure, the best narrative of the epoch just ended, and the list of edges whose state changed, and must tell the nodes again according to the new structure. Failure counts are compared only within an epoch, where they are computed against the same structure over the same $V^{+}$. The run stops at the first round $t$ with $\nu_t = (0, 0)$, or at $t = t_{\max}$, where $t$ counts rounds across all epochs, or when the pass after round $t$ changes no state, round $t$ is at least the second round of its epoch, and $\nu_t$ is not smaller than the smallest failure count of the earlier rounds of that epoch. The output is the best round of the final epoch, with the states, the log odds, and every change written to strength.json.

What the update assumes, and how the assumption is tested. The update is exact only if the observers are independent given the true strength. The check reported in the limitations of the skill is a warning against taking this for granted: the Writer agreed with the three judges at a Cohen's kappa between 0.24 and 0.33, while the judges agreed with one another at a kappa between 0.64 and 0.74. That pattern fits two different situations, accurate judges correcting a biased writer, and judges sharing a bias of their own, and agreement among models cannot tell them apart. In the second situation the update is harmful in a specific way: every further judge adds the same error as if it were new evidence, and the log odds move ever more confidently toward the wrong state. The design takes three precautions. First, sensitivities, specificities, and base rates are measured against people's labels in question 0, so a judge that agrees with other judges but not with people receives a likelihood ratio close to one. Second, question 0 tests the independence assumption directly, pair by pair and stratum by stratum, and judges that fail it are merged into one observer, as Section 6 describes; in particular, with a single judge, the default, only the dependence between that judge and the Writer can matter, and it is tested the same way. Third, on a held out half of the labeled edges, question 0 compares the final states produced by the update with the Writer's labels alone, and the update stays switched off unless it agrees with people more often. Condition 4 of Section 6 does not test this assumption: it isolates whether the transition verdicts and the answers come from calls that see the graph and the source, a different question, and the update is switched off in conditions 1 to 6.

The test code implements this update as an optional extra condition that runs on the Writer's graph of the minimum viable agent, so that the scheme can be tried before the full agent exists. There the Writer's graph plays the part of the pruned graph, the stages of nodes that enter the trunk are taken from the nodes they attach to, and a standing assumption found by the recomputation is moved to the first stage.

An optional mode lets a reader edit the graph between rounds by adding or removing nodes and edges or changing labels in structure.json; the run then restarts at pruning with a new round count. This mode answers a finding of the InteractiveKG study (Kim et al., 2026): in a scenario where the model's answer was wrong, a static read only graph did not raise trust, while a graph that users could edit, with edits taking effect, did.


## 8. Where the owner steps in

The owner is not interrupted during a run and steps in only at these points.

Before any run, the owner writes SPEC.md, which stays frozen during the run, and reviews the list of defaults in this document, each of which is a choice the owner can change before data collection. For the minimum viable agent they are the lexicographic failure count, the stopping rule that ends a run when a round brings no improvement, the split of the judge's sibling answer into joint and alternative, the definition of siblings, the ten questions per item with half held out by a fixed seed, the single Reader call per round, the rule that the Reader's notes on hard sentences reach the Writer as hints and are not counted, the rule that the source checker's findings are warnings and are not counted, the reader profile taken from SPEC.md and otherwise written by the question writer, the baseline call that marks questions answerable without the narrative, and the definition of condition 4 as a call that sees the graph and the source and both judges the boundaries and answers the feedback questions. For the skill they are $\theta = 8$, the two tests for standing assumptions, the rule that a cycle is broken only after the graph has been rechecked, the protection of every AND member, condition node, gap node, and verified concept node in the removal test, and the counts of stages and sentences, which are suggestions. For the full agent they are the margin $\tau$, the number $R$ of repeated reconstructions, the routing table of Section 7, the rule that a feedback question failing in two consecutive rounds goes to the Architect, and, for the edge strength update, the rule that the node set stays fixed, the threshold $\delta = \log 9$, the cap $F = 2$ changes per pass, a single strength judge, the two strata, the rule for choosing which edges are observed, the comparison of failure counts within an epoch only, and the margin $\kappa = 1/4$ of the dependence test.

After question 0, the owner reads the agreement results for both classes of boundary, the connective probe, the tagger check, the adversarial writer test, the checks of the questions, the grader, and the Reader, and, when it was run, the strength calibration; decides whether the edge strength update is switched on; sets the switch in SPEC.md that decides whether criterion 3 judges text with connectives removed; and confirms whether the study continues.

After question 1a, the owner confirms whether the reader studies run.

When a run ends with failures, the owner decides whether to accept, edit, or discard its output.

After questions 1 and 2, the owner decides whether to build the full agent or keep only the skill.

In the full agent, the owner confirms or rejects entries of the composition table, the three starting entries included, and reviews decisions.jsonl, including proposed changes to role cards. When the same kind of failure keeps recurring, the preferred fix is a new program check or a new table entry, and only after that a change to a role card; this follows the pstack principle of encoding lessons in structure, and as in pstack, such changes wait for approval.

In the optional editing mode, the owner or a reader edits the graph directly.

## References

The list covers the works cited in this document and in the skill.

Ameisen, E., Lindsey, J., Pearce, A., Gurnee, W., Turner, N. L., Chen, B., et al. (2025). Circuit Tracing: Revealing Computational Graphs in Language Models. Transformer Circuits Thread. https://transformer-circuits.pub/2025/attribution-graphs/methods.html

Banfi, T. F., Akhtar, M., Ni, J., and Sachan, M. (2026). Understanding Failures in LLM Reasoning by Learning Structured Representations of Chain-of-Thought. Findings of EMNLP 2026. https://arxiv.org/abs/2611.18611

Fengrru (2026). rtsa: Reasoning Trace Structure Analysis Toolkit, version 0.1.0. https://pypi.org/project/rtsa/

Jiang, G., Liu, Y., Li, Z., et al. (2025). What Makes a Good Reasoning Chain? Uncovering Structural Patterns in Long Chain-of-Thought Reasoning. EMNLP 2025, pp. 6490 to 6514. https://aclanthology.org/2025.emnlp-main.329

Kim, M., Zhao, Y., Ju, J., Seo, J., and Park, H. (2026). InteractiveKG: Transparent and user-controllable knowledge graph reasoning. Information Visualization, 25(3), 310 to 332. https://doi.org/10.1177/14738716261435574

Li, Z., Shareghi, E., and Collier, N. (2025). ReasonGraph: Visualization of Reasoning Methods and Extended Inference Paths. ACL 2025 System Demonstrations, pp. 140 to 147. https://aclanthology.org/2025.acl-demo.14

Tan, L. (2026). pstack. https://github.com/cursor/plugins/tree/main/pstack

Wang, Y., Guralnik, D. P., Akbari, S., and Dixon, W. E. (2026). Effective Model Pruning: Measuring the Redundancy of Model Components. ICML 2026, PMLR 306, pp. 126516 to 126533. https://proceedings.mlr.press/v306/wang26bp.html

Xiong, Z., Cai, Y., Li, Z., and Wang, Y. (2025). Mapping the Minds of LLMs: A Graph-Based Analysis of Reasoning LLMs. EMNLP 2025, pp. 17751 to 17763. https://aclanthology.org/2025.emnlp-main.896

Yuan, H., He, X., Shao, R., He, B., Xue, X., Chen, M., et al. (2026). Graph-Based Chain-of-Thought Pruning for Reducing Redundant Reflections in Reasoning LLMs. https://arxiv.org/abs/2604.05643

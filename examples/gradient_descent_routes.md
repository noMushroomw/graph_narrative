# Example: when gradient descent reaches the minimum value

This example shows a conditional conclusion whose conditions are condition nodes joined to the conclusion by strong condition edges and told after it, two OR groups (two routes to the conclusion that the draft states are each sufficient on their own) told as alternative sibling lines with a coordinating transition, a standing assumption found by the second test of the ordering rules, a junction recap, a contrast branch of the conclusion, and pruning of a tangent by the path filter and of a closing restatement by the review filter.

## Question

When is gradient descent guaranteed to reach the minimum value of a smooth loss?

## Input: a dense draft answer, written as a lecture-note paragraph

Take a loss $f$ that is $L$-smooth, meaning its gradient is $L$-Lipschitz, $\|\nabla f(x) - \nabla f(y)\| \le L\|x - y\|$ for all $x$ and $y$, and bounded below, and write $f^*$ for its lowest value. Run gradient descent, $x_{t+1} = x_t - \eta \nabla f(x_t)$, with a step size $0 < \eta \le 1/L$. The descent lemma then gives $f(x_{t+1}) \le f(x_t) - (\eta/2)\|\nabla f(x_t)\|^2$, so the loss goes down at every step until the gradient vanishes. Two extra assumptions each turn this decrease into convergence to $f^*$, and either one is enough on its own. If $f$ is also convex and has a minimizer $x^*$, combining the descent lemma with the convexity inequality and summing over the steps gives $f(x_t) - f^* \le \|x_0 - x^*\|^2 / (2\eta t)$ for every $t \ge 1$, so the gap closes at rate $1/t$. Alternatively, suppose $f$ satisfies the Polyak-Lojasiewicz (PL) inequality, $\frac{1}{2}\|\nabla f(x)\|^2 \ge \mu (f(x) - f^*)$ for some $\mu > 0$ and all $x$. Plugging it into the descent lemma gives $f(x_{t+1}) - f^* \le (1 - \eta\mu)(f(x_t) - f^*)$, hence $f(x_t) - f^* \le (1 - \eta\mu)^t (f(x_0) - f^*)$, a geometric rate. The PL inequality does not require convexity: some nonconvex functions satisfy it. Liu, Zhu and Belkin (2022) argue, for instance, that sufficiently wide neural networks satisfy a version of it in a ball around the random initialization, though that is a statement about a region of parameter space, not a global guarantee. Without one of the two assumptions, the decrease alone does not reach $f^*$: gradient descent can come to rest at a stationary point that is not a global minimum, such as a local minimum. So, to sum up, smoothness, a small enough step, and convexity or PL together get you to the minimum value.

## Output

When the loss $f$ is $L$-smooth and bounded below and the step size satisfies $0 < \eta \le 1/L$, gradient descent drives $f(x_t)$ to the lowest value $f^*$ of $f$ in the limit whenever $f$ is either convex with a minimizer or satisfies the Polyak-Lojasiewicz (PL) inequality, and either condition suffices by itself. The answer has three stages: why every step lowers the loss, the route through convexity, and the route through the PL inequality.

Under the smoothness and step size conditions, every step of gradient descent lowers the loss. The guarantee is stated for $L$-smooth functions: $f$ is $L$-smooth when its gradient is $L$-Lipschitz, $\|\nabla f(x) - \nabla f(y)\| \le L\|x - y\|$ for all $x$ and $y$. With this definition in place, the descent lemma says that gradient descent, $x_{t+1} = x_t - \eta \nabla f(x_t)$, run on an $L$-smooth $f$ with a step size $0 < \eta \le 1/L$, satisfies $f(x_{t+1}) \le f(x_t) - (\eta/2)\|\nabla f(x_t)\|^2$, so the loss goes down at every step until the gradient vanishes.

If $f$ is also convex and has a minimizer, the gap to the minimum value closes at rate $1/t$. Combining the descent lemma with the convexity inequality and summing over the steps shows that, for a convex $f$ with a minimizer $x^*$, so that $f^* = f(x^*)$, $f(x_t) - f^* \le \|x_0 - x^*\|^2 / (2\eta t)$ for every $t \ge 1$.

The PL inequality gives a geometric rate without asking for convexity. A second route, which suffices by itself, starts from this inequality: $f$ satisfies the PL inequality with constant $\mu > 0$ when $\frac{1}{2}\|\nabla f(x)\|^2 \ge \mu (f(x) - f^*)$ for all $x$. More specifically, the inequality does not require convexity, and some nonconvex functions satisfy it. With the inequality in place, plugging it into the descent lemma gives $f(x_{t+1}) - f^* \le (1 - \eta\mu)(f(x_t) - f^*)$ at every step, and hence $f(x_t) - f^* \le (1 - \eta\mu)^t (f(x_0) - f^*)$. Each route therefore ends in a bound on the gap $f(x_t) - f^*$: $\|x_0 - x^*\|^2 / (2\eta t)$ under convexity, and $(1 - \eta\mu)^t (f(x_0) - f^*)$ under the PL inequality. Both bounds go to zero as $t$ grows, so for an $L$-smooth $f$ that is bounded below and a step size $0 < \eta \le 1/L$, gradient descent drives $f(x_t)$ to $f^*$ whenever $f$ is convex with a minimizer or satisfies the PL inequality, and either route suffices by itself. The guarantee rests on assumptions that the argument uses rather than proves: $f$ is $L$-smooth and bounded below, so that its lowest value $f^*$ is a finite number; the step size satisfies $0 < \eta \le 1/L$; and $f$ is convex with a minimizer or satisfies the PL inequality. By contrast, without convexity or the PL inequality the decrease alone does not guarantee $f^*$: gradient descent can come to rest at a stationary point that is not a global minimum, such as a local minimum.

### Structure

```mermaid
graph TD
  Q["Question: when does gradient descent reach the minimum"]
  subgraph S1["Stage 1: every step lowers the loss"]
    N1["L-smooth: gradient is L-Lipschitz"]
    N4["Descent lemma: each step lowers f"]
  end
  subgraph S2["Stage 2: the route through convexity"]
    N6["Convex route: gap shrinks like 1/t"]
  end
  subgraph S3["Stage 3: the route through the PL inequality"]
    N7["PL inequality: gradient bounds the gap"]
    N9["Some nonconvex functions satisfy PL"]
    N8["PL route: gap shrinks geometrically"]
    N2["Condition: f L-smooth and bounded below"]
    N3["Condition: step size at most 1/L"]
    N5["Condition: convex with minimizer, or PL"]
    N11["Can stop at a non-global stationary point"]
  end
  C["Conclusion: loss tends to f* under the conditions"]
  Q -->|needs| N1
  N1 -->|prerequisite| N4
  N4 -->|supports| N6
  N4 -->|supports| N8
  N7 -->|prerequisite| N8
  N9 -.->|elaborates| N7
  N6 -->|supports, OR| C
  N8 -->|supports, OR| C
  N1 -->|prerequisite| N2
  N1 -->|prerequisite| N3
  N7 -->|prerequisite| N5
  N2 -->|condition| C
  N3 -->|condition| C
  N5 -->|condition| C
  N11 -.-|contrast| C
  classDef q fill:#e3f2fd,stroke:#1976d2
  classDef c fill:#d4edda,stroke:#28a745
  class Q q
  class C c
```

Left out: the observation by Liu, Zhu and Belkin (2022) that sufficiently wide neural networks satisfy a version of the PL inequality in a ball around the random initialization, which is a statement about a region of parameter space rather than a global guarantee.

## How the graph was built

This section is for inspection. The skill keeps Steps 1 to 4 internal and does not show them to the reader. The rules applied here are in the reference files [graph.md](../references/graph.md), [pruning.md](../references/pruning.md), [ordering.md](../references/ordering.md), and [writing.md](../references/writing.md).

Reader and conclusion. The target reader is a student who knows calculus, has run gradient descent, and knows what a convex function is, but has not seen convergence theory. The conclusion is conditional. Its claim is that $f(x_t)$ converges to $f^*$, and its sentence states the conditions under which the claim holds: $f$ is $L$-smooth and bounded below, $0 < \eta \le 1/L$, and $f$ is convex with a minimizer or satisfies the PL inequality. The draft assumes these conditions and never establishes them, so each is also a node joined to C by a strong condition edge, and the opening sentence names them.

Nodes. N1, premise: the definition of $L$-smoothness, a gradient that is $L$-Lipschitz. N2, premise, a condition of C: $f$ is $L$-smooth and bounded below, so its lowest value $f^*$ is finite. N3, premise, a condition of C: the step size satisfies $0 < \eta \le 1/L$. N4, premise, a standard result the reader would cite by name: the descent lemma, which for an $L$-smooth $f$ and $0 < \eta \le 1/L$ gives $f(x_{t+1}) \le f(x_t) - (\eta/2)\|\nabla f(x_t)\|^2$. N5, premise, a condition of C: $f$ is convex with a minimizer, or $f$ satisfies the PL inequality; this disjunction is one claim, the condition that the two routes divide between them. N6, inference, one node for a continuous derivation: for a convex $f$ with a minimizer $x^*$, $f(x_t) - f^* \le \|x_0 - x^*\|^2 / (2\eta t)$ for every $t \ge 1$. N7, premise: the definition of the PL inequality with constant $\mu > 0$. N8, inference, one node for a continuous derivation: under the PL inequality, the one-step contraction and then $f(x_t) - f^* \le (1 - \eta\mu)^t (f(x_0) - f^*)$. N9, premise: the PL inequality does not require convexity, and some nonconvex functions satisfy it. N10, caveat: the observation of Liu, Zhu and Belkin about wide networks, with its own qualification that it concerns a region of parameter space. N11, caveat: without convexity or the PL inequality, gradient descent can come to rest at a stationary point that is not a global minimum, such as a local minimum. N12, reviewing: the closing summary. C, conclusion. The notation $f^*$ for the lowest value of $f$ is routine and is folded into the statement of C in the opening sentence, where it is first used, into N6, which identifies it as $f(x^*)$, and into the conditions. The sentence "either one is enough on its own" is not a node of its own: it is the draft's statement of how N6 and N8 combine at C, and it enters the graph as the OR between them. All nodes except N12 are advancing. The input is a draft answer with no outside source behind it, so the nodes carry no anchors.

Edges. Strong: N1 is a prerequisite of N4, N4 supports N6, N4 supports N8, N7 is a prerequisite of N8, N6 supports C, and N8 supports C. Strong condition edges: N2, N3, and N5 each state when C holds, and C as stated loses its justification without each qualification; N11 shows this for N5. Strong prerequisite edges also run into the condition nodes, since a reader cannot parse them without the terms they use: N1 into N2 and N3, and N7 into N5. Weak: N9 elaborates N7, and N10 elaborates N9. Contrast, with no strength: N11 and C. Q has a needs edge to the background node N1.

Combination. C has two supports edges, from N6 and N8, and they form two groups of one member each, so the formula of C is N6 OR N8. The draft states that each suffices ("either one is enough on its own"), and the content agrees: each bound alone goes to zero under its own condition, so neither reason survives the counterexample test as a member of an AND group with the other, since no case has one of them holding and C failing for lack of the other. The conditional sentence of C joins the two route conditions by or for the same reason, and N5 records that disjunction as a single condition. The draft says nothing about whether the two routes are independent, so the answer says nothing about it either; the wording "suffices by itself" rests on the draft's own statement of sufficiency. Under the strength rule each of N6 and N8 is judged with the other group set aside, so both edges are strong. N6 and N8 each have a single supports edge, from N4, so each has one group of one member, with formula N4; the prerequisite edge from N7 into N8 is not sorted into groups. In the diagram the two edges into C carry "supports, OR": writing.md allows this label for reasons joined by AND, and the example extends it to an OR group in the same way.

Pruning. The trunk is C and its ancestors along strong supports and prerequisite edges: N6, N8, N4, N1, N7. The condition nodes N2, N3, and N5 are branches of C, as the path filter states for the conditions of a conditional conclusion, even though N2 and N3 also receive prerequisite edges from N1 and N5 from N7; they belong to the last stage and are told after C. N11 is a contrast branch of C, and N9 is a branch of N7. N10 is joined only to the branch N9, so the path filter deletes it and it goes to the closing line, since a reader interested in neural networks may want it. The review filter deletes N12, a restatement after the conclusion. The removal test never takes N2, N3, or N5 as candidates, because they are condition nodes. The removal test considers first the nodes whose outgoing edges are all weak or contrast, N11 and N9, the later one, N11, first: without it the reader would not see why N5 cannot be dropped, so it is not a candidate and stays; after reevaluation, N9 stays too, since without it the reader would take the PL route for a special case of the convex one. N6 and N8 are protected throughout as the members of the two groups of C, each with a strong supports edge, so both routes are kept, and N4 is protected as the single member of the group of N6 and of N8. N1 and N7 are prerequisites, outside any group, and stay because the reader could not parse N4 and N8 without them. The effective count rule is not needed: the condition nodes are not subject to it, and only two other branches remain. No node is a bookkeeping step.

Order. N4 is a premise whose own ordering edges go directly into N6 and N8, the trunk nodes of two different lines at C, so it passes the second test for a standing assumption; it does not pass the first, since its edges reach two of the five other trunk nodes. It is told in the first stage together with its ordering predecessor N1, its edges do not count toward junctions, and the recap does not name it. N1 passes neither test, since its only ordering edge into the trunk goes to N4. N6 and N8 each have a strong supports edge into C, share no edge, and neither reaches the other, so they are siblings at C; their edges lie in different groups of C, so they are alternative siblings. The line of N6 is N6 alone, and the line of N8 is N7, its branch N9, and N8; N1 and N4 reach both siblings and are told before either line. The telling order is N1, N4, N6, N7, N9, N8, C, N2, N3, N5, N11. N1 comes first because the draft states it first, and N4 follows because it shares an edge with N1; N6 comes next because it shares an edge with N4. With two lines at C, the move from N6, the end of the first line, to N7, the start of the second, is a coordinating transition for alternative siblings, "A second route, which suffices by itself", and the preview that opens the third paragraph stands between them without breaking that move. N9 is told right after N7 with "More specifically". After this branch, N8 is introduced by the edge from N7, the node N9 hangs on, which is prerequisite, and its sentence recalls the inequality, "With the inequality in place". C receives five strong edges, from N6, N8, N2, N3, and N5, none from the standing assumption, so it is a junction, and one recap sentence, which names only the told nodes N6 and N8, comes right before it; the move from N8 to C is the supports edge between them. The branches of C follow C in the draft's order. N2, N3, and N5 are each introduced by their condition edge into C, in the single sentence that begins "The guarantee rests on assumptions", and N11 is introduced by its contrast edge with C, "By contrast", with wording that recalls the claim of C that the loss reaches $f^*$. The first sentence of each paragraph is a preview, and C is told once, in the last paragraph, after every trunk node and before its branches.

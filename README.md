# Graph Narrative

Graph Narrative is a skill for Claude that rewrites a dense answer into a narrative a reader can follow in one pass. It breaks the answer into atomic claims joined by typed relations, anchors each claim to the place in a source it rests on when the content comes from a paper or another document, keeps the line of reasoning that carries the conclusion, orders the claims so that nothing is told before what it depends on, and writes the narrative so that every move from one claim to the next expresses a real relation between them. A Mermaid diagram of the stages and relations closes the answer.

Status: experimental. The skill has been checked only in small runs with language models as writers, readers, and judges, never with human readers. See "Limitations" below and the section of the same name in SKILL.md.

## What the skill does

The skill is written as a page of principles followed by a short list of core checks, with the detailed rules for each step in a folder of reference files that the model reads when an answer is long, drawn from a source, or built from several lines of reasoning that meet at one claim. Five ideas carry most of the weight.

The answer is written for a named reader, chosen before anything else, and every later judgment about depth, routine facts, and examples is made for that reader.

The conclusion has a type. It is definite when the reasoning establishes it, conditional when it holds only under a condition that the answer names, and open when the evidence settles part of the question and leaves the rest undecided, in which case the answer says what is missing.

When a claim has several reasons, the graph records how they combine. Reasons the claim needs together form a group, joined by AND. Two or more groups are alternative routes, joined by OR, used only when the source shows or states that each route suffices on its own. Observations that the source offers in support without establishing that any one of them suffices, or how they combine, form an evidence set, which asserts neither sufficiency nor its absence. Whether routes or observations are independent is a further claim, stated only where the source supports it. The narrative presents the reasons in the same way, and pruning never removes a member of an AND group whose target is kept.

When several scattered steps are instances of one idea that the source never names, the skill may add that idea as a new claim, marked as added, verified against every step it explains, and disclosed in the narrative as an organizing idea of the answer.

Every transition between two told claims corresponds to an edge of the graph, apart from two kinds of move: joining separate lines that meet at one claim, and the moves around a branch, namely the return after a branch and the entry into a branch told just before the claim it hangs on. When two consecutive claims share no edge and neither kind of move applies, the order changes; a transition is never invented.

## What the output looks like

An answer produced with the skill has these parts, the last two only when they apply:

1. one sentence giving the conclusion, worded to match its type without naming the type as a label, followed by one sentence naming the stages;
2. one paragraph per stage, each opening with the point of its stage;
3. a section "Structure" with a Mermaid diagram, in which added claims carry the label "(added)";
4. one sentence saying which parts of a source were read, when the source was read only in part or through a summary, and one sentence naming any cited result that was expanded one level;
5. a closing line "Left out" naming removed material the reader may want to ask about, when there is any.

When the reader's goal is to work through the source itself, such as a program, a formal proof, or a long document, the answer is written in source reading mode: the diagram may hold up to twenty claims, and a section "Source map" can follow it, with a table linking each paragraph of the narrative to the places in the source it rests on. When the user asks for brevity, the answer keeps only the conclusion, the stage sentence, the first sentence of each paragraph, the sentences of item 4 when they apply, and the stage level of the diagram.

Five worked examples are in the folder examples. Each gives the question or task, the input, the output, and an inspection of the internal graph:

1. examples/leap_years.md: a chain of reasons whose two ingredients are needed together, with a rejected alternative.
2. examples/hot_early_universe.md: one conclusion supported by three lines of evidence, kept as an evidence set because the draft shows neither that each suffices nor that they are independent.
3. examples/adam_bias_correction.md: a dense AI-generated answer about bias correction in Adam, rewritten into the skill's output.
4. examples/darwin_natural_selection.md: a quick reading of a 15,700-word chapter of Darwin's Origin of Species, with a source map back to the chapter.
5. examples/gradient_descent_routes.md: two alternative routes, each sufficient on its own, joined by OR, leading to a conditional conclusion.

## When it is used

The skill applies when an answer contains three or more pieces of information that the reader must connect, such as a technical explanation, a paper analysis, a comparison of options, a derivation, or a proof. It is not meant for short answers, lookups, or casual conversation. Because this covers many answers, and because the output costs more than a plain answer (see "Limitations"), you may prefer to invoke it explicitly, for example by asking for "a graph narrative answer".

## Installation

The skill needs SKILL.md and the folder references/, inside a folder named graph-narrative to match the name in SKILL.md. SKILL.md points to the reference files by their relative paths, so keep the two together. The examples, README.md, and LICENSE are optional; the skill does not read them. The skill needs no code, packages, or network access.

The repository is named graph_narrative, so clone it into a folder with the skill's name. For Claude Code, in every project:

```
git clone https://github.com/noMushroomw/graph_narrative ~/.claude/skills/graph-narrative
```

For one project only, run this from the root of that project:

```
git clone https://github.com/noMushroomw/graph_narrative .claude/skills/graph-narrative
```

For claude.ai, make a folder named graph-narrative that contains SKILL.md and references/, compress it into a zip file so that this folder sits at the root of the zip, and upload the zip as a custom skill in the app's settings. Code execution must be enabled for skills to run. Anthropic's Agent Skills documentation (https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) names the current settings page and gives the current steps for claude.ai and describes how to use skills through the API; the skill has not been tried through the API.

## Layout

```
graph-narrative/
  SKILL.md                    principles, procedure, core checks, output, limitations
  references/
    graph.md                  target reader, nodes, conclusion types, merging, relations, groups and evidence sets, strength, added concepts
    pruning.md                path filter, review filter, branch filter, removal test, optional effective count rule
    ordering.md               siblings and lines, standing assumptions, stages, telling order, cycles, previews, junctions
    writing.md                paragraphs, transitions, diagram, source map, output format, brief mode
    checks.md                 the complete check list
    formal_sources.md         proofs written for a proof assistant
  examples/
    leap_years.md             reasons needed together, with a rejected alternative
    hot_early_universe.md     three lines of evidence kept as an evidence set
    adam_bias_correction.md   a dense AI-generated answer rewritten
    darwin_natural_selection.md   quick reading of a long chapter with a source map
    gradient_descent_routes.md    two alternative sufficient routes, conditional conclusion
  LICENSE
  README.md
```

## Limitations

The checks so far are LLM-level only: in small runs, models wrote the output, models answered questions from it as readers, and other models judged it. No human reader study has been done, so whether the skill improves human understanding is an open question. In those runs the order checks found no claim told before a claim it depends on in outputs produced with the full skill. The runs used an earlier version of the skill, before the edits of December 2026. Those edits made the rules clearer and also changed some of them: they added evidence sets, changed which edge is deleted to break a cycle, moved background branches into the stage of the claim that needs them, allowed the move into a branch, and added a test on the smallest and degenerate members of a family to the source check. The results above do not cover these changes.

The step that labels each relation as strong or weak is the least reliable. In one check on part of a long technical article, the model running the skill and three separate model judges disagreed widely on which relations were strong, and because the trunk of the narrative is built from strong relations, the resulting trunk depended heavily on who made the judgment. Most disagreements concerned claims backed by several pieces of evidence. The AND and OR groups and evidence sets were introduced for that case; the rule that judges a reason's strength with the claim's other groups and evidence set aside handles only part of it, and how strength should be defined when a claim has several routes is still open. The groups, the conclusion types, and added concepts have been checked only in the small LLM-level runs above, and evidence sets are the newest and least tried.

The skill is expensive: in a small personal pilot on three long sources, its output used roughly 2 to 10 times the output tokens of a plain rewrite of the same answer, so invoke it explicitly when cost matters.

The source check compares claims with the text that was actually read, so it cannot correct a summary or paraphrase that was already wrong, and it does not verify the source itself. The diagram uses Mermaid, which many chat clients and terminals do not render; the skill allows the diagram to be omitted there.

A research agent built around the skill is being developed in a separate repository.

## Credits

The procedure draws on several published works on turning reasoning text into graphs: node granularity rules and reconnection after deletion from the RTSA toolkit (Fengrru, 2026); duplicate merging, edge strength thresholds, and the dependency consistent ordering with cycle breaking from Banfi et al. (2026); the skeleton first construction of LCoT2Tree (Jiang et al., 2025); the split between advancing and reviewing steps from Yuan et al. (2026); named groups of nodes from InteractiveKG (Kim et al., 2026) and from the supernodes of circuit tracing (Ameisen et al., 2025); the distinct colors of the question and conclusion nodes in the diagram from ReasonGraph (Li et al., 2025); and the effective count rule from Effective Model Pruning (Wang et al., 2026).

## References

Ameisen, E., Lindsey, J., Pearce, A., Gurnee, W., Turner, N. L., Chen, B., et al. (2025). Circuit Tracing: Revealing Computational Graphs in Language Models. Transformer Circuits Thread. https://transformer-circuits.pub/2025/attribution-graphs/methods.html

Banfi, T. F., Akhtar, M., Ni, J., and Sachan, M. (2026). Understanding Failures in LLM Reasoning by Learning Structured Representations of Chain-of-Thought. Findings of EMNLP 2026. https://arxiv.org/abs/2611.18611

Fengrru (2026). rtsa: Reasoning Trace Structure Analysis Toolkit, version 0.1.0. https://pypi.org/project/rtsa/

Jiang, G., Liu, Y., Li, Z., et al. (2025). What Makes a Good Reasoning Chain? Uncovering Structural Patterns in Long Chain-of-Thought Reasoning. EMNLP 2025, pp. 6490 to 6514. https://aclanthology.org/2025.emnlp-main.329

Kim, M., Zhao, Y., Ju, J., Seo, J., and Park, H. (2026). InteractiveKG: Transparent and user-controllable knowledge graph reasoning. Information Visualization, 25(3), 310 to 332. https://doi.org/10.1177/14738716261435574

Li, Z., Shareghi, E., and Collier, N. (2025). ReasonGraph: Visualization of Reasoning Methods and Extended Inference Paths. ACL 2025 System Demonstrations, pp. 140 to 147. https://aclanthology.org/2025.acl-demo.14

Wang, Y., Guralnik, D. P., Akbari, S., and Dixon, W. E. (2026). Effective Model Pruning: Measuring the Redundancy of Model Components. ICML 2026, PMLR 306, pp. 126516 to 126533. https://proceedings.mlr.press/v306/wang26bp.html

Yuan, H., He, X., Shao, R., He, B., Xue, X., Chen, M., et al. (2026). Graph-Based Chain-of-Thought Pruning for Reducing Redundant Reflections in Reasoning LLMs. https://arxiv.org/abs/2604.05643

## License

Released under the MIT License. See LICENSE.

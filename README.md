# Graph Narrative

Graph Narrative is a skill for Claude that rewrites a dense answer into a narrative a reader can follow in one pass. It breaks the answer into atomic claims joined by typed relations, anchors each claim to the place in a source it rests on when the content comes from a paper or another document, keeps the line of reasoning that carries the conclusion, orders the claims so that nothing is told before what it depends on, and writes the narrative so that every move from one claim to the next expresses a real relation between them. A Mermaid diagram of the stages and relations closes the answer.

Status: experimental. The skill has not been tested with human readers. See "Limitations" below and the section of the same name in SKILL.md.

## What the skill does

The skill is written as a page of principles followed by a short list of core checks, with the detailed rules for each step in a folder of reference files that the model reads when an answer is long, drawn from a source, or built from independent lines of evidence. Five ideas carry most of the weight.

The answer is written for a named reader, chosen before anything else, and every later judgment about depth, routine facts, and examples is made for that reader.

The conclusion has a type. It is definite when the reasoning establishes it, conditional when it holds only under a condition that the answer names, and open when the evidence settles part of the question and leaves the rest undecided, in which case the answer says what is missing.

When a claim has several reasons, the graph records how they combine: reasons joined by AND are needed together, and reasons joined by OR are independent routes, each of which suffices alone. The narrative presents them in the same way, and pruning never removes one member of an AND group whose target is kept.

When several scattered steps are instances of one idea that the source never names, the skill may add that idea as a new claim, marked as added, verified against every step it explains, and disclosed in the narrative as an organizing idea of the answer.

Every transition between two told claims corresponds to an edge of the graph, apart from the moves that join independent lines meeting at one claim. When two consecutive claims share no edge, the order changes; a transition is never invented.

## What the output looks like

An answer produced with the skill has four parts:

1. one sentence with the conclusion and its type, followed by one sentence naming the stages;
2. one paragraph per stage, each opening with the point of its stage;
3. a section "Structure" with a Mermaid diagram, in which added claims carry the label "(added)";
4. a closing line "Left out" naming removed material the reader may want to ask about, preceded by one sentence saying which parts of a source were not read, when the source was read only in part or through a summary.

When the reader wants to work through the source itself, such as a program, a formal proof, or a long document, a section "Source map" can follow the diagram, with a table linking each paragraph of the narrative to the places in the source it rests on.

Two worked examples, each with the question, the dense input, the output, and an inspection of the internal graph, are in the folder examples:

1. examples/leap_years.md: a chain of reasons whose two ingredients are needed together, with a rejected alternative.
2. examples/hot_early_universe.md: one conclusion supported by three independent lines of evidence.

## When it is used

The skill applies when an answer contains three or more pieces of information that the reader must connect, such as a technical explanation, a paper analysis, a comparison of options, a derivation, or a proof. It is not meant for short answers, lookups, or casual conversation. Because this covers many answers, you may prefer to invoke it explicitly, for example by asking for "a graph narrative answer".

## Installation

The skill is the whole folder graph-narrative, with SKILL.md and the folder references inside it; SKILL.md points to the reference files by their relative paths, so copy the folder as a whole.

For Claude Code, place the folder inside your skills directory: `~/.claude/skills/graph-narrative/` makes it available in every project, and `.claude/skills/graph-narrative/` inside a repository makes it available in that repository only. The folder should then contain `SKILL.md` and `references/` directly.

For claude.ai, compress the folder graph-narrative, with SKILL.md and references inside it, into a zip file and upload it as a custom skill in your settings.

The skill needs no code, packages, or network access. The examples, AGENT_DESIGN.md, and LICENSE may stay in the folder or be left out; the skill does not read them.

## Layout

```
graph-narrative/
  SKILL.md                    principles, procedure, core checks, output, limitations
  references/
    graph.md                  target reader, nodes, conclusion types, merging, relations, AND and OR, strength, added concepts
    pruning.md                path filter, review filter, branch filter, removal test, optional length rule
    ordering.md               siblings and lines, standing assumptions, stages, telling order, cycles, previews, junctions
    writing.md                paragraphs, transitions, diagram, source map, output format, brief mode
    checks.md                 the complete check list
    formal_sources.md         proofs written for a proof assistant
  examples/
    leap_years.md
    hot_early_universe.md
  AGENT_DESIGN.md
  LICENSE
  README.md
```

## Limitations

The step that labels each relation as strong or weak is the least reliable. In one check on part of a long technical article, the model running the skill and three independent model judges disagreed widely on which relations were strong, and because the trunk of the narrative is built from strong relations, the resulting trunk depended heavily on who made the judgment. Most disagreements concerned claims backed by several independent pieces of evidence; the AND and OR groups were introduced for that case and have not been tested yet, and neither have the conclusion types or added concepts. No human labels or reader studies exist so far. The source check compares claims with the text that was actually read, so it cannot correct a summary or paraphrase that was already wrong, and it does not verify the source itself. The diagram uses Mermaid, which many chat clients and terminals do not render; the skill allows the diagram to be omitted there.

## Agent design

AGENT_DESIGN.md describes a research agent built around the skill. Its minimum viable version has four roles: a Writer that runs the skill; a Verifier, which is a family of narrow model calls that write comprehension questions from the source before any narrative exists, tag sentences, judge each transition from two pieces of text alone, grade answers, and check claims against the source; a Reader that answers the questions from the finished output without ever seeing the source, the graph, or the answer keys; and a Controller program that runs the loop, counts failures, and keeps the best round. The document states the one claim the agent exists to test, namely that verdicts from calls that cannot see the graph improve the narrative more than a second look by the Writer, and the evaluation that would confirm or refute it. It is a design with a test harness; it has not been evaluated.

## Credits

The procedure draws on several published works on turning reasoning text into graphs: node granularity rules and reconnection after deletion from the RTSA toolkit (Fengrru, 2026); duplicate merging, edge strength thresholds, and the dependency consistent ordering with cycle breaking from Banfi et al. (2026); the skeleton first construction of LCoT2Tree (Jiang et al., 2025); the split between advancing and reviewing steps from Yuan et al. (2026); named groups of nodes from InteractiveKG (Kim et al., 2026) and from the supernodes of circuit tracing (Ameisen et al., 2025); the distinct colors of the question and conclusion nodes in the diagram from ReasonGraph (Li et al., 2025); and the effective count rule from Effective Model Pruning (Wang et al., 2026). Several working practices of the agent design come from pstack (Tan, 2026). Full references are in AGENT_DESIGN.md.

## License

Released under the MIT License. See LICENSE.

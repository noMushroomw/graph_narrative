# Graph Narrative

Turn a dense answer, a nonlinear argument or a proof into an explanation a reader can follow in one pass. Graph Narrative keeps the original question and reasoning route, explains the difficult steps where they matter, and draws a compact diagram of the dependencies.

[Worked examples](#worked-examples) · [Installation](#installation) · [Instructions](SKILL.md) · [Graph Narrative Agent](https://github.com/noMushroomw/graph_narrative_agent)

## What the reader gets

**Input**

> The new queue cut the median wait for completed requests from 12 minutes to 8. A second operator joined the same day. We can roll out if the abandonment rate does not rise. Neither week has an abandonment count.

**Does the trial justify rollout?**

> The trial leaves the decision open. The median wait fell by four minutes among completed requests. Staffing also increased, so the change cannot be attributed to the queue alone. Rollout requires the abandonment rate to stay flat or fall. People who left before service never entered the wait calculation, and the trial did not count them.

The key is the connection between the measurement and the decision. Naming who was measured and who was missing explains why a shorter wait falls short of the rollout rule.

## How it works

1. **Fix the scope.** Identify the reader, question, conditions and precise conclusion. In a proof, keep the original objects, hypotheses, quantifiers and route.
2. **Trace the argument.** Work backward from each conclusion. Distinguish premises used together, routes that each suffice and observations whose combined force is uncertain.
3. **Explain the difficult move.** Ask what a reader could still reasonably doubt after accepting the previous facts. Give the calculation, comparison or assumption that resolves that doubt where the result first matters.
4. **Shorten and check.** Test whether the shortened passage also admits a plausible wrong reading. Restore the smallest distinction that prevents it. Recheck the next use of any changed step.

The answer stands on its own. A Mermaid graph shows where the branches meet. Ask for a source map to revisit the supporting passages, or request prose alone. A follow-up can expand one step in the same notation.

## Worked examples

Each page includes the original question and input or source, the reader-facing explanation, its graph and short editorial notes.

| Question | What to look for |
|---|---|
| [Can Adam's bias correction replace warmup?](examples/adam_bias_correction.md) | Why normalizing the weights leaves a separate question about early updates |
| [When does gradient descent converge in value?](examples/gradient_descent_routes.md) | How the same estimate supports two different rates |
| [How can selection produce new species?](examples/darwin_natural_selection.md) | How to follow an argument through a full chapter and find the passages again |
| [What supports a hot, dense early universe?](examples/hot_early_universe.md) | How different observations constrain the same account |
| [Why was 1900 a common year and 2000 a leap year?](examples/leap_years.md) | How a numerical check motivates a rule and how the rule applies |

😂 Just for fun, the Skill turned [xQc’s seven-minute horror game pitch](fun/README.md) into a 148-word brief.

## Installation

Keep [SKILL.md](SKILL.md) and [references/](references/) together in a folder named `graph-narrative`. No code or separate service is required. Choose one destination.

For Codex with the default home directory, run

```sh
git clone https://github.com/noMushroomw/graph_narrative.git ~/.codex/skills/graph-narrative
```

For Claude Code, use the personal directory below or the project directory `.claude/skills/graph-narrative`.

```sh
git clone https://github.com/noMushroomw/graph_narrative.git ~/.claude/skills/graph-narrative
```

For a host that accepts ZIP uploads, put `SKILL.md` and `references/` inside one top-level `graph-narrative/` folder in the archive.

Attach the material and describe the reader. For example, in Codex you can ask

> Use $graph-narrative to explain this proof to someone familiar with the definitions. Follow the original route and show how the two estimates combine.

## Reference files

| File | Use it for |
|---|---|
| [Graph](references/graph.md) | Source anchors, evidence, claims and the direction of an inference |
| [Pruning](references/pruning.md) | Deciding which details can be removed without changing the answer |
| [Ordering](references/ordering.md) | Organizing parallel arguments and placing explanations at first use |
| [Writing](references/writing.md) | Narrative, a compact diagram, source maps and local follow-ups |
| [Checks](references/checks.md) | One revision and a check of any steps affected by a change |
| [Formal sources](references/formal_sources.md) | Preserving the target declaration, proof route and verification scope |

The skill checks its own draft in a single context. The separate [Graph Narrative Agent](https://github.com/noMushroomw/graph_narrative_agent) supports independent source review and blind reading. For formal examples, the [OpenAI Math guide collection](https://github.com/noMushroomw/openai-lean-results) pairs original Lean files with English explanations and diagrams.

## Credits

Work on reasoning graphs informed the design. The RTSA toolkit and Banfi et al. informed how claims are split, merged and ordered. LCoT2Tree and Yuan et al. informed the separation of the main argument from later review. InteractiveKG, circuit tracing and ReasonGraph inspired the grouping and visualization of claims. Effective Model Pruning inspired an early numerical approach to shortening branches. The current skill asks whether the reader can still recover a necessary step after each cut.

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

# Writing the narrative and drawing the diagram

Begin with the answer and its strongest supported scope. If the result is open, say what remains undecided and why. Introduce a roadmap only when it saves the reader effort. Paragraphs can follow constructions or decisions. A new heading should tell the reader what is gained at that point.

State transitions in terms of what is carried forward. “The median covers only completed requests, so it tells us nothing about how many people left the queue” is useful even after deleting the word “so”. If a reader cannot tell why a transition holds without the connective, name the missing premise.

Prefer a sentence that carries both the operation and its consequence over two labels connected by “therefore”. Place qualifications where they change the claim. A paragraph on evidence can name the predicted observation, compare it with what happened and state the remaining uncertainty without repeating the conclusion.

## Diagram

When relationships matter, close with a small Mermaid flowchart or a plain-text dependency map. Use the user's language in labels. Show the stages the reader needs to connect. Name what passes across the edges. Use a join to show simultaneous requirements, a separate route for alternatives and a label for unresolved evidence. Keep long equations in prose. In a client without Mermaid, a short indented list can preserve a fork and a join. Omit the diagram when the user wants only prose or it just repeats a short linear explanation.

```mermaid
flowchart TD
  A["Median wait fell for completed tickets"] --> D["Cause of improvement is uncertain"]
  B["Staffing changed too"] -->|limits attribution| D
  C["Abandonments unmeasured"] -->|criterion untested| E["Rollout remains open"]
  D -->|insufficient alone| E
```

## Source maps and follow-ups

If the reader wants to navigate the original, add a small table matching each stage to a section and a distinctive phrase, equation, or file and declaration. Verify quoted fragments literally and qualify repeated phrases with their location. When several passages support one step, list both. Say which parts you actually read if coverage is partial.

For a brief answer, preserve the conclusion, its scope, the decisive operation and why it works. Cut repeated previews and routine expansions. Keep the main text readable without the diagram.

For a follow-up about one missing step, recover its input, do the operation and show the next use. Reuse the original notation. If the earlier text was wrong, correct it and say what else changes. Leave unrelated stages intact.

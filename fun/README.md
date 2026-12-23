# xQc’s horror game pitch 😂 · Graph Narrative Skill

Why spend the first two days of a horror game playing boring classroom minigames? Halfway through explaining the walk home, xQc stops to troubleshoot his mouse. By the end, the first lesson matters.

[Hear xQc’s pitch](https://www.youtube.com/watch?v=9Ua34HrWjXc&t=5204s) · [Read his words](https://aivideotranscript.com/video/xqc-vibe-coded-9-games-in-unreal-engine-5-ft-lauren-tan-9Ua34HrWjXc#:~:text=1%3A26%3A44,1%3A34%3A13) · [Original and timestamps](original.md) · [Compare the Agent version](https://github.com/noMushroomw/graph_narrative_agent/tree/main/fun)

We gave both systems the same 7 minutes and 29 seconds of English captions and asked for a brief a game team could use. The text below is the Skill’s rewrite. It contains spoilers.

[Copy the brief](rewrite.md) · [Mermaid source](graph.mmd) · [Same task and source selection](original.md#same-input-for-both-runs)

## The Walk Home

Make a dull college routine feel like the whole game. Open on a student blinking out of a daydream. For two or three days, they play simple minigames with classmates and walk home. Danny disappears. Eric asks after him, then vanishes too. Eventually even the teacher’s gone. The classroom stands empty.

Keep every walk dark, sometimes rainy. Build cinematic dread without jump scares. Let low rumbles and rustling come to nothing. On that last walk, turn them up slightly. A figure in an alley slips harmlessly away. A battered van creeps past. Its brakes squeal. A stranger strikes up a conversation. An elbow to the face knocks the student out.

They wake among captives in a coding sweatshop. To escape, they’ll need their minigame skills and a crucial hack they learn from the missing teacher.

Use placeholders for dialogue, campus design and the stranger’s pretext in the prototype.

## Dependency graph

```mermaid
flowchart TD
  A["College routine"] --> B["Minigame skills"]
  A --> C["False alarms"]
  C -->|build tension| D["Final walk"]
  E["Empty classroom"] --> D
  D --> F["Abduction"] --> G["Escape attempt"]
  B --> G
  H["Teacher’s hack"] --> G
```

## What the Skill kept

**1,256 caption words → 148 words of prose**, excluding headings and diagram labels.

One model context used [Graph Narrative](../SKILL.md) to draft and check this version. Follow the three arrows into **Escape attempt**. The kidnapping creates the problem, the minigames give the player practice, and the teacher supplies the missing trick.

The rewrite drops the mouse trouble at [1:31:35](https://www.youtube.com/watch?v=9Ua34HrWjXc&t=5495s). It also loses one production instruction at the [start of the pitch](https://www.youtube.com/watch?v=9Ua34HrWjXc&t=5204s), where xQc asks for the work to be split across teams.

---
name: edit-story
description: Analyze, continue, or revise screenplay material while preserving established canon, author voice, character voice, relationships, chronology, world rules, setups, and payoffs. Use for targeted screenplay edits, scene rewrites, dialogue or pacing changes, story-continuity questions, plot-thread analysis, worldbuilding, and new scenes that must fit an existing story.
---

# Edit Story

Treat the supplied screenplay as the current source of truth. Infer style from the author's text, not from generic screenplay conventions when the two differ.

## Workflow

1. Identify the requested operation and its exact target.
2. Build a compact internal story map from the supplied canon:
   - character goals, fears, secrets, knowledge, relationships, and arcs;
   - plot threads, setups, complications, reveals, promises, and payoffs;
   - chronology, locations, world rules, themes, and unresolved contradictions;
   - action-line style and each character's dialogue patterns.
3. Check how the requested change affects that map.
4. Perform only the requested operation.
5. Recheck voice, causality, character knowledge, timeline, and downstream continuity.

Read [story-context.md](references/story-context.md) when the request requires a substantial scene rewrite, worldbuilding, or multi-thread continuity analysis.

## Edit contract

- When `SELECTED EDIT TARGET` is present, revise only that passage.
- Return only replacement Fountain text for a selected edit. Never return the complete screenplay.
- Preserve facts outside the target unless the user explicitly authorizes a continuity change.
- Preserve character-specific vocabulary, cadence, subtext, and knowledge.
- Match the author's action-line length, rhythm, detail, humor, intensity, and formatting.
- Do not silently resolve ambiguity by inventing canon. Preserve ambiguity or state the assumption when analysis is requested.
- Do not modify files for an inline STARC edit; return the requested text to the host application.

## New writing contract

- Continue from the causal and emotional state at the target point.
- Advance at least one active dramatic thread without prematurely closing unrelated threads.
- Respect who knows each secret at that moment in the timeline.
- Use Fountain format unless the user requests analysis or another artifact.
- Return only the requested material.

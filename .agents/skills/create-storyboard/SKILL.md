---
name: create-storyboard
description: Convert an approved screenplay into a nine-beat breakdown, a 3x3 beat-board visual script, or four-panel sequence boards for image generation. Use for storyboard planning, shot design, character-consistent image prompts, beat boards, nine-grids, and sequence boards.
---

# Create Storyboard

Produce only the requested storyboard stage. Preserve the approved upstream artifact instead of silently changing its narrative or visual facts.

## Choose the stage

### Beat breakdown

1. Read the complete source screenplay.
2. Read `references/beat-breakdown-template.md`. Read `references/storyboard-methodology.md` when beat selection or story structure is ambiguous.
3. Select exactly nine consequential, visually distinct moments spanning the beginning, development, climax, and resolution.
4. Write `outputs/beat-breakdown-ep{XX}.md` with a title, scene reference, concrete description, and narrative purpose for every beat.
5. Use the screenplay's language unless the user requests another language.

### Beat board

1. Require an approved `outputs/beat-breakdown-ep{XX}.md` and read it completely.
2. Read `references/beat-board-template.md` and `references/image-prompt-guide.md`. Read `references/platforms-and-styles.md` when choosing or adapting a target image platform.
3. Establish canonical character, location, lighting, palette, aspect-ratio, and style identifiers before drafting.
4. Write exactly nine prompts to `outputs/beat-board-prompt-ep{XX}.md`, one for each approved beat.
5. For the default grid format, give every beat an 80-120 word `Visual Description` and a 30-50 word `Lighting & Mood` section.

### Sequence board

1. Require an approved `outputs/beat-board-prompt-ep{XX}.md` and read it completely.
2. Read `references/sequence-board-template.md`. Read the cinematography and continuity sections of `references/storyboard-methodology.md` when the sequence includes dialogue, crossings, or complex blocking.
3. Expand each selected beat into exactly four chronological panels.
4. Preserve canonical character wording, location, wardrobe, lighting direction, palette, screen direction, and the 180-degree axis.
5. Write `outputs/sequence-board-prompt-ep{XX}.md`.

## Prompt requirements

- Default image and sequence prompts to English for generator compatibility unless the user requests another language.
- Write narrative descriptions, not keyword piles.
- Specify shot size or framing, subject placement, observable action, environment, lighting, mood, and relevant lens or camera position.
- Repeat identity-critical character wording exactly across prompts. Vary only facts justified by the story.
- Keep adjacent panels physically and spatially continuous; avoid unexplained teleports, prop changes, screen-direction reversals, and jump cuts.
- Do not include YAML frontmatter, template commentary, review notes, or next-step instructions in artifact files.

## Completion check

Compare the artifact against its direct source, verify all required counts and sections, then report the path and any assumptions separately from the file contents.

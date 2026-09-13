# STARC story tools

This project keeps the screenplay application, its story skills, and your fork of James Harris's
Periodic Table of Storytelling together.

- `periodic/`: pinned submodule from https://github.com/jeffkimkimo/periodic.
- `../.agents/skills/eric-edson-story-skill/`: Edson structure, McKee's Controlling Idea, and contextual story-device suggestions.
- `../.agents/skills/edit-story/`: the assistant's continuity method.
- `../.agents/skills/create-storyboard/`: the assistant's storyboard method.

## Get the table

From the STARC repository root:

```sh
git submodule update --init story-tools/periodic
open story-tools/periodic/index.html
```

The table opens in a browser; this integration does not add an embedded STARC tab. Its original
jQuery and font resources require internet access, and trope links open external TV Tropes pages.

## Use these skills in STARC Codex

Quit STARC normally after saving, then launch the installed Codex build from the STARC repository:

```sh
STARC_CODEX_WORKSPACE="$PWD" "/Applications/Story Architect Codex.app/Contents/MacOS/starcapp"
```

Select **AI Assistant → Story method → Eric Edson method**. The workspace override makes the
existing assistant load this repository's skills. It also directs storyboard output into this
workspace. This requires the Codex-enabled STARC build, not the unmodified upstream application.

Choose a device in the table and mention its name in the assistant, for example:

> Consider Chekhov's Gun for this sequence. Give me three possible setups and payoffs, explain
> the Hero Goal consequences, and test them against my Controlling Idea. Suggest only.

The table does not send selections to the assistant automatically. The skill's curated guidance
helps evaluate choices; the full table remains available for browsing and further research.

## Sources and maintenance

Periodic's original code and artwork remain in their separate submodule with the author's
Creative Commons Attribution–NonCommercial notice. See its README before redistribution or
commercial reuse. STARC's license does not replace the submodule's license.

The bundled skills were imported from `jeffkimkimo/AI-Storyboard` commit `a57c613`. Maintain this
STARC copy for the integrated workflow. Upstream Periodic updates are deliberate submodule pointer
updates; a normal checkout does not silently replace the pinned version.

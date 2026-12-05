# Human Writing & Gen Z Talking

Two independent, research-informed Agent Skills for natural prose and casual dialogue.

| Skill | Purpose |
|---|---|
| [Human Writing — Research Edition](skills/human-writing-research/SKILL.md) | Preserve a writer's voice, edit to a target style, draft or audit prose. |
| [Gen Z Talking](skills/gen-z-talking/SKILL.md) | Adapt to conversational German/English, rhythm, punctuation and emoji use. |

## Human Writing — Research Edition

- Register-first voice calibration, factual fidelity and separate content/style checks.
- Four modes: preserve, conform, draft and audit.
- A prioritized [editorial diagnostic bank](skills/human-writing-research/references/editorial-patterns.md) with original examples and clear exceptions.
- [Research](skills/human-writing-research/references/research.md), [calibration and blind evaluation protocol](skills/human-writing-research/references/calibration.md).

## Gen Z Talking

- Adaptive conversational register, restrained slang, contextual emoji and multi-turn continuity.
- Serious-topic handling and honest identity.
- [Research](skills/gen-z-talking/references/research.md) and [dialogue examples and evaluation protocol](skills/gen-z-talking/references/conversation.md).

## Installation

Clone this repository and copy either or both folders inside `skills/` into your agent's skills directory. Each folder contains its own SKILL.md and supporting files. No runtime dependencies are needed.

```bash
git clone https://github.com/lmkn-dev/Human-Writing.git
# Copy the desired subfolder, e.g. Human-Writing/skills/human-writing-research
```

## Evaluation

Both skills passed structural validation and small qualitative forward tests (two rewriting tasks and four chat replies; the updated Research Edition also passed three editorial regression tasks). These smoke tests are not controlled studies or evidence of measured improvement. Each skill includes a proposed blinded human-rating protocol. Neither guarantees human authorship or detector outcomes.

The original obsolete root skill and its exploratory classifier evaluation have been removed from the current version.

## Credits

The Research Edition's editing workflow adapts principles from [blader/humanizer](https://github.com/blader/humanizer), [ameenmo/humanize-skill](https://github.com/ameenmo/humanize-skill), and [obra/the-elements-of-style](https://github.com/obra/the-elements-of-style). The diagnostic bank and examples are independently expressed. Scientific citations and limitations are documented in each skill.

## License

MIT. See [LICENSE](LICENSE).

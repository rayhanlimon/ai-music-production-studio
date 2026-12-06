# AI Music Production Studio

A shared agent skill for end-to-end, research-informed production of original AI-assisted music videos for YouTube.

## Import

Use this public GitHub repository as the source when importing the skill into an agent platform that supports GitHub skill repositories:

- Repository: https://github.com/rayhanlimon/ai-music-production-studio
- Skill file: [SKILL.md](./SKILL.md)
- Raw skill file: https://raw.githubusercontent.com/rayhanlimon/ai-music-production-studio/main/SKILL.md

The skill name is `ai-music-production-studio`.

## What it covers

Research and trend analysis, creative briefs, original songwriting, Gemini Create Music workflow, audio quality control, Google Flow visuals, FFmpeg rendering, YouTube packaging, owner approval, publishing controls, and analytics.

## Important operating rules

- The skill is shared across agents; each agent must obtain its channel identity and genre from its own system instructions.
- Use only the agent's already-authenticated assigned Google account. Never switch accounts.
- Respect live product quotas and platform policies; do not assume fixed free limits.
- A human owner must explicitly approve the exact final video and release package before upload, scheduling, or publication.
- The skill does not grant permissions, authenticate accounts, or install tools by itself. The host agent platform must support importing this repository's skill format.

## Structure

```
.
├── README.md
└── SKILL.md
```

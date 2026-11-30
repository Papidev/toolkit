# Papidev toolkit

Generic agent skills and CI actions used by every Papidev repository. This repository is public: never add secrets.

- Keep everything here project-neutral. Project-specific steps belong in each repository's own skill under `.agents/skills/`.
- Use the [new-task-branch](skills/new-task-branch/SKILL.md) and [pr-generation](skills/pr-generation/SKILL.md) skills for work on this repository too.
- Authenticate GitHub operations as `Papidev`.
- Consumers pin a commit (skills) or a tag (actions). After changing an action, move the `v1` tag only for backward-compatible changes; otherwise create `v2`.

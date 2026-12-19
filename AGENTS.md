# Papidev toolkit

Generic agent rules, skills and CI actions used by every Papidev repository. This repository is public: never add secrets.

- `global/AGENTS.md` holds the owner's personal agent rules, shared by every Papidev repository and imported locally by the global rules file for every agent. Keep only rules that apply to any stack and any agent here; framework- or agent-specific rules stay in the local file.
- Keep everything here project-neutral. Project-specific steps belong in each repository's own skill under `.agents/skills/`.
- Use the [new-task-branch](skills/new-task-branch/SKILL.md) and [pr-generation](skills/pr-generation/SKILL.md) skills for work on this repository too.
- Authenticate GitHub operations as `Papidev`.
- Consumers pin a commit (skills) or a tag (actions). After changing an action, move the `v1` tag only for backward-compatible changes; otherwise create `v2`.

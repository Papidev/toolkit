# toolkit

Agent skills and CI actions shared by all [Papidev](https://github.com/Papidev) repositories, such as Spencer, mira-admin and mira-explorer. This repository is public: never put secrets here.

## Agent rules

`global/AGENTS.md` holds the shared agent rules. Each repository's `AGENTS.md` asks agents to also follow `node_modules/@papidev/toolkit/global/AGENTS.md`, so the rules reach every agent, including in CI and in the cloud. Locally, the global rules file of every agent imports it and adds its own framework- and agent-specific rules.

## Agent skills

`skills/` holds the generic core of the agent skills:

- `new-task-branch`: start new work on a fresh `feat/` branch from an updated `main`.
- `pr-generation`: PR title prefixes, body format, verification notes and the `Papidev` GitHub identity.

Add the toolkit as a development dependency pinned to a commit:

```sh
pnpm add -D github:Papidev/toolkit#<commit>
```

Each repository keeps a short skill with the same name under `.agents/skills/` that links to `node_modules/@papidev/toolkit/skills/<name>/SKILL.md` and adds only its own steps. Update the pinned commit to pick up skill changes.

## CI actions

- `setup`: installs the repository's own pnpm (`packageManager` in `package.json`) and Node.js versions, then runs `pnpm install --frozen-lockfile`. Use it after `actions/checkout`:

  ```yaml
  - uses: Papidev/toolkit/.github/actions/setup@v1
    with:
      node-version-file: .nvmrc # optional; defaults to engines.node in package.json
  ```

- `changed`: reports whether a push or pull request changed the given paths, so checks can skip documentation-only changes. Use it after `actions/checkout` with `fetch-depth: 0`:

  ```yaml
  - id: changes
    uses: Papidev/toolkit/.github/actions/changed@v1
  - if: steps.changes.outputs.changed == 'true'
    run: pnpm test
  ```

  Pass `paths` (Git pathspecs, one per line) to check other paths.

The `v1` tag moves only for backward-compatible changes.

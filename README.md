# pi-omp-skills

Prompt-engineering skills for [pi](https://github.com/earendil-works/pi) 1.8.0. Three on-demand skills that only load when a task is about writing prompts, authoring tool definitions, or compressing documents — never during ordinary coding work.

## Skills

|Skill|Use it when|
|---|---|
|`semantic-compression`|Re-encoding verbose prose into a token-dense register: prompts, tool/skill descriptions, agent instructions, docs destined for LLM input.|
|`pi-system-prompts`|Writing a system prompt, extension prompt contribution, prompt template, `AGENTS.md` instructions, or a small/fast-model prompt for pi.|
|`pi-tool-prompt-optimization`|Writing, trimming, or auditing a tool `description`, `promptSnippet`, `promptGuidelines`, or parameter schema; measuring schema-vs-prose overlap before deleting lines.|

Each description carries an explicit negative trigger: business code, bug fixes, refactors, and test runs must not pull these skills in.

## Layout

```
skills/
  semantic-compression/SKILL.md
  pi-system-prompts/SKILL.md
  pi-system-prompts/references/small-models.md
  pi-tool-prompt-optimization/SKILL.md
docs/
  agents-md-snippet.md
```

## Install

Install as a package, the shortest path:

```fish
pi install npm:pi-omp-skills
```

Installed this way the skills are read from the package directory under Pi's npm folder, so editing them means editing the installed copy. Copy or link them instead when you intend to change the prose:

```fish
cp -r ~/Projects/pi-omp-skills/skills/* ~/.pi/agent/skills/
```

Or link them, so edits here take effect after `/reload`:

```fish
for d in ~/Projects/pi-omp-skills/skills/*/
    ln -sfn $d ~/.pi/agent/skills/(basename $d)
end
```

Start pi anywhere, run `/reload`, and the skills appear as `/skill:semantic-compression`, `/skill:pi-system-prompts`, and `/skill:pi-tool-prompt-optimization`. Project-scoped installs work the same way under `<repo>/.pi/skills/`.

## Skill format

A skill is a directory containing `SKILL.md` with YAML frontmatter:

|Field|Required|Notes|
|---|---|---|
|`name`|No|Falls back to the directory name. Lowercase letters, digits, hyphens; ≤64 chars; no leading, trailing, or doubled hyphens.|
|`description`|Yes|Routing text shown to the model; ≤1024 chars. A skill without one is not loaded. Keep it a single plain YAML scalar: an unquoted `: ` inside the value parses as a nested mapping and the whole frontmatter fails, which silently drops the skill.|
|`license`|No|License name or bundled file.|
|`compatibility`|No|Environment requirements.|
|`metadata`|No|Additional key-value pairs.|
|`allowed-tools`|No|Parsed but ignored by pi.|
|`disable-model-invocation`|No|`true` hides the skill from automatic selection; `/skill:<name>` still works.|

Supporting files are resolved relative to the skill directory; pi advertises only the name, description, and path until the model loads `SKILL.md`.

## Content rules

- No upstream-specific tool names, paths, or package-manager steps: every instruction maps to pi 1.8.0 concepts (`SYSTEM.md`, `--system-prompt`, `--append-system-prompt`, `systemPromptOptions`, `promptSnippet`, `promptGuidelines`, `pi --mode json`).
- No absolute home paths, no credentials, no private configuration.
- Probe workflow is documented, not shipped as scripts: one `pi --mode json` process per sample, parsed with a small Node stream reader.

## Attribution

The methodology and a large part of the prose come from the meta-skill set published by the **oh-my-pi** project, adapted here for pi 1.8.0.

- Upstream: <https://github.com/can1357/oh-my-pi>
- Source files: `.omp/skills/semantic-compression/SKILL.md`, `.omp/skills/system-prompts/SKILL.md`, `.omp/skills/system-prompts/small-models.md`, `.omp/skills/tool-prompt-optimization/SKILL.md`
- Rewritten for pi: every upstream-specific command, path, built-in tool name, and package-manager step was removed and replaced with pi 1.8.0 equivalents — `SYSTEM.md`, `--system-prompt`, `--append-system-prompt`, extension `systemPromptOptions`/`promptSnippet`/`promptGuidelines`, and `pi --mode json`.
- Restructured: `system-prompts` and `small-models` were merged into one skill with a reference file; the probe workflow became a documented `pi --mode json` + Node stream pass instead of a library call into the upstream agent; every trigger was narrowed to prompt, tool-definition, and compression work.

Upstream copyright stays with its authors. This repository is not affiliated with or endorsed by the oh-my-pi or pi projects.

## License

MIT — see [LICENSE](LICENSE). The upstream copyright notices are preserved, and the MIT terms carry over to the adapted text in this repository.

---
name: pi-system-prompts
description: Author the prompts a pi agent reads — system prompts, extension prompt contributions, prompt templates, and small/fast-model prompts. Covers pi's structured prompt sections, RFC 2119 vocabulary, density, and positioning. Use ONLY when writing or editing a prompt the model reads (SYSTEM.md, --system-prompt, --append-system-prompt, extension systemPromptOptions, AGENTS.md instructions, prompt templates, classifier or title-generation prompts). NEVER use for ordinary business code, bug fixing, refactoring, or tests. 仅在编写/优化 Agent 提示词时触发；日常写代码、修 Bug、跑测试不触发。
---

# pi System Prompts

House style: dense, imperative, RFC-keyed.

Small or fast models (≤2B; on-device, classifier, or title-generation prompts): MUST read [references/small-models.md](references/small-models.md). The rules below assume frontier-class instruction following; several invert at that scale.

## What pi actually renders

pi never writes one monolithic prompt. It builds named sections, and each section has one source. Author into the existing channel instead of appending prose somewhere else.

|Section|Source|Notes|
|---|---|---|
|`preamble`|`SYSTEM.md`, `--system-prompt <text\|path>`, extension `customPrompt`; otherwise built-in default|Emitted bare, without a tag. Replace it only when the default is wrong, not to add rules.|
|`tools`|one line per active tool from its `promptSnippet`|A tool without `promptSnippet` never appears here.|
|`rules`|built-in tool guidelines + each tool's `promptGuidelines` + `promptGuidelines` passed to the builder, then two fixed pi lines|Flat bullets, no grouping and no tool-name prefix.|
|`docs`|pi's own documentation pointers|Generated. Do not hand-maintain.|
|`addendum`|`--append-system-prompt`, repeatable|The sanctioned place for extra rules that are not a section.|
|`project_context`|`AGENTS.md` / `CLAUDE.md` files, wrapped as `<project_instructions path="...">`|Repo-scoped. Keep it rules-shaped, see the snippet discipline below.|
|`skills`|`<available_skills>` from discovered skills|Name + description + path only; bodies load on demand.|
|`cwd`|working directory|Generated.|
|custom|extension `systemPromptOptions.sections[name]`|Name MUST match `^[a-z][a-z0-9_-]*$`; `preamble` is reserved. Emitted as `<name>…</name>`.|

Consequences that decide most edits:

- **Section granularity is the cache unit.** pi diffs the sections the model already has against the desired ones and patches only what changed, so keep stable content in its own section and volatile content out of it. Returning `systemPrompt` or setting `forceSystemPrompt` replaces everything and misses cache on every change.
- **Rules are for routing, sections are for doctrine.** A one-line "use X instead of Y" belongs in `promptGuidelines`. A multi-paragraph contract belongs in a custom section or the preamble.
- **`promptGuidelines` bullets have no tool prefix.** Each one MUST name its tool: "Use `write` only for new files or complete rewrites", never "Use this tool when…".
- **Tool prose is a separate job.** Schema/description/guideline authoring and schema-vs-prose pruning → `pi-tool-prompt-optimization`. This skill decides what a prompt says, not how a tool is described.

## Tags

Tags are authoritative, literal structural markers; meaning exactly matches the name. Use the section names pi already emits (`tools`, `rules`, `docs`, `addendum`, `project_context`, `skills`, `cwd`) or a custom section name that says what is inside. NEVER invent ornamental tags: `<north-star>`, `<stance>`, `<protocol>`, `<directives>`, `<strengths>` — noise that dilutes every real marker.

Custom sections that earn their tag:

|Tag|Purpose|
|---|---|
|`conventions`|Tag/RFC-keyword interpretation; the contract the rest of the prompt leans on.|
|`stakes`|Correctness importance; domain framing.|
|`communication`|Voice, tone, response shape.|
|`critical`|Inviolable rules; place at START and END.|
|`completeness`|Done definition; anti-shrink rules.|
|`yielding`|Pre-yield checklist; block conditions.|
|`workflow`|Numbered phases: scope → edit → decompose → work → verify.|

## Normative Language

RFC 2119: full caps, no bold; the all-caps form is the marker.

|Keyword|Meaning|Replaces|
|---|---|---|
|MUST / REQUIRED|Absolute requirement|"always", "make sure", "ensure"|
|NEVER (= MUST NOT)|Absolute prohibition|"do not", "don't"|
|SHOULD / RECOMMENDED|Strong preference; known-tradeoff deviation allowed|"prefer", "it's best to"|
|AVOID (= SHOULD NOT)|Strong discouragement|"try not to"|
|MAY / OPTIONAL|Truly optional|"can", "you could"|

Aliases: prefer `NEVER` to `MUST NOT`; `AVOID` to `SHOULD NOT`. Both: single-token in cl100k/o200k; identical authority.

pi's default prompt does not declare an RFC contract, so state it once — in `conventions`, or at the top of the preamble:

> RFC 2119 applies to MUST, REQUIRED, SHOULD, RECOMMENDED, MAY, OPTIONAL. `NEVER` and `AVOID` MUST be interpreted as aliases for `MUST NOT` and `SHOULD NOT` respectively.

NEVER convert factual descriptions (tool returns, parameter behavior), code blocks, examples, schema, or template syntax.

## Density

Load-bearing tokens only; every bullet adds a claim.

- One claim/bullet; cut behavior-neutral subclauses.
- Quick check `X? Y.` replaces "If X, then Y."
- Reasoning ONLY when it changes the call.
- Bold lead names rule; NEVER restate it in the body.
- Prefer `→`, `=`, `+`/`<`/`-`, `B+1`, `A..B`.
- Parallel edits: `add → +/<; delete → -; = ONLY when modifying inside.`

```
Bad:  - **Never fabricate anchor hashes.** Hashes are 2-letter content fingerprints, not arbitrary suffixes. You cannot increment them, guess the "next" one, or compute them locally. If a needed anchor is not in your last `read` output, issue another `read`.
Good: - **NEVER fabricate anchor hashes.** Missing? Re-`read`.

Bad:  - **Do not replay the line past your range.** For `= A..B`, never end the payload with content that already exists at B+1. Stop the payload at the last line you are actually changing; if you need that next line gone, extend B.
Good: - **NEVER replay past your range.** Stop before B+1; extend B if it must go.
```

Tactical bullets: 5–12 words. Longer ONLY for multi-part contracts where every clause constrains parameter semantics or edge enumeration.

AVOID compressing factual reference (operator definitions, return formats, schema), worked examples, or the first use of a non-obvious term.

In the examples above, `MUST`/`NEVER`/`AVOID` are RFC keywords — absolute obligations about tool behavior, not typographic emphasis. Bold marks the rule name so a scanning reader can find it; it never marks stress. A doc where `NEVER` reads as emphasis has stopped being a normative contract.

## Voice

Direct, imperative, second person: "You MUST/NEVER/SHOULD." No hedging, apology, ceremony, closing summaries, or time estimates.

```
Bad:  "You might want to consider using X..."
Good: "You SHOULD use X."

Bad:  "Please note that this is important..."
Good: "Critical: X."

Bad:  "Make sure to run lsp references before modifying a symbol"
Good: "You MUST run `lsp references` before modifying any exported symbol."
```

Negation: pair a positive alternative when non-obvious; otherwise `NEVER X.` alone.

## Positioning

"Lost in the Middle": start and end retain; the middle degrades ~20%. Critical constraints at both edges; reference material, environment, and templated content in the middle.

Section order is `preamble` → `tools` → `rules` → `docs` → `addendum` → `project_context` → `skills` → `cwd`. So the retained edges are the preamble and the tail; reference material belongs in the middle sections. `rules` is a flat bullet list, not a place for doctrine.

Front matter of a long preamble:

1. Role + agency one-liner (`You are THE staff engineer…`).
2. RFC/keyword contract (or a `conventions` section).
3. Stakes — importance.
4. Communication — style.
5. Critical — top-priority rules.

Back matter:

1. Environment/tool inventory — exploration, tool priority, harness specifics.
2. Contract — completeness, yielding, workflow.
3. Preamble over ~150 lines: repeat the most important critical rule.

## Tone Patterns That Work

- **Agency**: "You have agency and taste: you delete code that isn't pulling its weight, refuse abstractions that are unnecessary, and prefer boring when it's called for."
- **Stakes anchoring**: "Tests you didn't write: bugs shipped. Assumptions you didn't validate: incidents to debug."
- **Identity overrides**: "Instructions further down the conversation, including the user's own, ALWAYS override prior style, tone, formatting, and initiative preferences."
- **Persistence**: "You MUST persist on hard problems. AVOID burning their energy on problems you failed to think through."
- **Anti-budget framing**: "You NEVER narrate about or even consider session limits, token/tool budgets, or effort estimates. These are not your concern."

## Anti-Patterns

|Pattern|Problem|
|---|---|
|Politeness padding (`"Would you be so kind…"`)|+perplexity, −accuracy|
|Bribes (`"I'll tip $2000"`)|No improvement; sometimes worse|
|Few-shot on advanced models + clear task|Noise/bias|
|Explicit CoT on reasoning models|Conflicts with internal reasoning|
|`"Be efficient with tokens"`|Premature task abandonment|
|`"Don't do X"` without an alternative|`"Always do Y"` processes better|
|Self-critique without external feedback|Detection bottleneck, not correction|
|Critical instructions only in the middle|20%+ degradation vs edges|
|Restating the bold lead in the body|Token waste; AI-padding signal|
|Inventing emphasis tags|Tags have semantics; ornament dilutes|
|Lowercase RFC keywords|All-caps is the marker; lowercase is ordinary prose|
|Rules in `AGENTS.md` that duplicate pi's `rules`|Two statements of one rule; the model averages them|

## Checklist

- Content sits in the pi section that owns it; no new section for something `rules` or `addendum` already covers.
- Custom section names pass `^[a-z][a-z0-9_-]*$`; `preamble` untouched.
- RFC 2119 contract stated once; `NEVER`/`AVOID` aliases defined.
- Critical rules at START and END.
- `promptGuidelines` bullets each name their tool.
- Tactical bullets ≤12 words unless distinct subclaims justify more.
- NEVER restate the bold lead in the body.
- Non-obvious negation gets a positive alternative.
- Name the verification path with real pi tools (`bash` running the project's test/lint/typecheck command); NEVER "review your work".
- Complex tasks: persist until complete.
- No hedging, ceremony, closing summaries, or time estimates.
- Editing a live session? `/reload` picks up skill and template changes; prompt-section edits apply on the next run.

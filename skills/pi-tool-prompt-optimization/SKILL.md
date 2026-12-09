---
name: pi-tool-prompt-optimization
description: Optimize the text a pi agent reads to choose and call a tool — tool `description`, `promptSnippet`, `promptGuidelines`, and JSON parameter schema. Measures how much prose the schema already implies before pruning, then applies authoring rules. Use ONLY when writing, trimming, or auditing a tool definition or extension tool prompt. NEVER use for ordinary business code, bug fixing, refactoring, or running tests. 仅在编写/优化工具定义与工具提示词时触发；日常写代码、修 Bug、跑测试不触发。
---

# pi Tool Prompt Optimization

Prompt/schema overlap: content reconstructible from `(name, JSON schema, blank outline)` is a *prune candidate*, never an automatic delete. Probe this overlap for evidence, not vibes: predict the prompt body from those inputs. Reliably recovered lines: candidates; no-model recovery: load-bearing — keep.

## Get the real inputs

**Schema:** the wire schema the model sees, never a hand sketch. In pi, `pi.getAllTools()` returns each tool's `parameters` as that JSON Schema, so dump it from a throwaway extension instead of transcribing `Type.Object` by hand:

```ts
// dump-tools.ts — pi -p --extension ./dump-tools.ts "noop"
import { mkdirSync, writeFileSync } from "node:fs";
import { homedir } from "node:os";
import { join } from "node:path";
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
	pi.on("session_start", () => {
		const tools = pi.getAllTools().map((tool) => {
			const definition = pi.getToolDefinition(tool.name);
			return {
				name: tool.name,
				description: tool.description,
				promptSnippet: definition?.promptSnippet,
				promptGuidelines: tool.promptGuidelines,
				parameters: tool.parameters,
				source: tool.sourceInfo.source,
			};
		});
		// Absolute output path: a relative one lands in the cwd and shows up in git status.
		const outDir = join(homedir(), "pi-probe");
		mkdirSync(outDir, { recursive: true });
		writeFileSync(join(outDir, "tools.json"), JSON.stringify(tools, null, 2), "utf8");
	});
}
```

Writes `~/pi-probe/tools.json`. Keep the destination absolute and outside any repository — a relative `tools.json` lands in whatever directory pi was started from and pollutes `git status` of the project you are auditing. Delete the probe directory when the session is done.

Run it with the same extension set the real session uses, then pick the target out of `~/pi-probe/tools.json`. Check `required` and `additionalProperties: false` survive in that dump — a looser schema than production makes usage look more permissive than it is.

**Template:** the actual structure with bodies blanked — one-line summary, then each section heading containing `...`.

```
Structural code search via AST matching.

<instruction>
...
</instruction>

<output>
...
</output>

<critical>
...
</critical>
```

## Run the probe

Drive one `pi` process per sample with `--mode json`, so the payload stays out of the interactive UI and stdout gives you both the text and the provider-reported usage:

```bash
pi --mode json \
  --no-skills --no-context-files --no-prompt-templates \
  --tools read \
  --system-prompt ./probe-system.md \
  --model <provider>/<model> \
  < payload.md > sample-1.jsonl
```

- `probe-system.md`: "You write the description prompt an AI coding agent reads to learn one of its built-in tools. You are given ONLY the tool name, its JSON parameter schema, and a fixed description outline. Fill in every `...` and write each named section, grounded strictly in the schema. Output ONLY the finished description as markdown."
- `payload.md`: tool name + the dumped JSON schema + the blank outline.
- `--tools read` keeps the run to one tool: every extra tool adds a snippet to `<tools>` and bullets to `<rules>`, which is extra hint surface you did not intend to measure. pi's `<rules>` also always appends its own fixed bullets; treat those as part of the baseline and keep the outline stable across samples.
- `-ns`, `-nc`, `-np` are the short forms of the three flags above. Leaving them out pulls skill listings, `AGENTS.md`, and prompt templates into the prompt as instruction-shaped text.
- One sample per process, 3 samples per model, 2–3 models: cross-sample and cross-model agreement is the only signal. `--model` takes one pattern per run, so loop in the shell. A model needs credentials configured in pi before it can be used here.

Extract the text and usage with Node (streaming JSONL, split on LF only — Node's `readline` also splits on Unicode line separators, which the format forbids):

```js
// parse.mjs — node parse.mjs < sample.jsonl
let buffer = "";
const records = [];
process.stdin.setEncoding("utf8");
process.stdin.on("data", (chunk) => {
	buffer += chunk;
	const lines = buffer.split("\n");
	buffer = lines.pop() ?? "";
	for (const line of lines) if (line.trim()) records.push(JSON.parse(line));
});
process.stdin.on("end", () => {
	if (buffer.trim()) records.push(JSON.parse(buffer));
	const final = records.findLast((r) => r.type === "message_end" && r.message?.role === "assistant");
	if (!final) {
		console.error("no assistant message");
		process.exit(1);
	}
	const text = final.message.content
		.filter((block) => block.type === "text")
		.map((block) => block.text)
		.join("");
	process.stdout.write(`${text}\n`);
	const usage = final.message.usage ?? {};
	console.error(`# input=${usage.input} output=${usage.output} total=${usage.totalTokens}`);
});
```

`message_end` for the assistant is the authoritative final message; `message_update` records are delta-only. Read stdout continuously — a stalled reader can block pi when the pipe buffer fills — and treat stderr as diagnostics only.

## Interpret

Bucket each real-prompt line:

- **Prune candidate:** stable across samples **and** models; schema restatement — parameter names/types, `required`, field-description value examples, stated clamp ranges.
- **Keep:** no model recovers it — defaults/direction (`gitignore` default true); routing/escalation (`NEVER` shell out to `find`/`fd` → use this tool; broad exploration → the subagent tool); exact output shape (mtime sort, grouping, truncation notices); worked anti-patterns; type-invisible constraints (AST metavariable grammar, trailing `;` in C++).

One sample: noise. Stable cross-sample/model overlap is only a candidate; history must clear it. MUST NOT delete on inferability alone.

## Caveats — before every deletion

- **MUST run version-control blame on each cut line; read its commit/issue.** Many lines are incident scar tissue: hallucinated flag, shell-out, repo-root scan, fabricated anchor. Keep scar tissue. History distinguishes schema restatement from incident prevention. Inferability necessary, NEVER sufficient.
- **Memorization ≠ inference:** public repos may be training data. Repo-specific prediction absent from the schema — exact tool names, internal URI schemes, the subagent tool — is recitation; discount it.
- **Outline leaks:** the summary and section names hint. For schema-alone inference, run a second pass with no summary and generic section headings. Content that survives only via the summary is summary-inferable, not schema-inferable.
- **Extension prose is not built-in prose.** A tool registered by an extension has no incident history to blame; instead check whether the line encodes a failure the tool can actually surface.

## Verdict

Predictions usually recover schema-covered parameter mechanics and generic usage, not defaults, output shape, routing, anti-patterns, or domain grammar. Prune the former only after per-line blame; keep the latter. Self-documenting flag tools (`find`, `ls`) prune heavily; DSL/capability tools (`read`, `codemode`, AST search) barely.

## Write the tool prose

A pi tool exposes four prose surfaces, and each has one job:

|Surface|Job|
|---|---|
|`description`|What the tool does, in the agent's vocabulary. Also the last-resort place for a recap, because custom tools get no section tags of their own.|
|`promptSnippet`|One line for pi's `<tools>` list. Omit it and the tool never appears there.|
|`promptGuidelines`|Conditional routing bullets, appended flat to `<rules>`. Each MUST name its tool.|
|`parameters` field `description`s|Per-field surface: type, unit, bound. These are schema, not prose — the probe counts them as given.|

Tool prompts teach when to choose a tool, input shape, and agent-owned failures — not API docs. Engine internals, recovery heuristics, fallback chains, performance tuning: code.

### Surface, not machinery

Agents choose from prose, not source: state WHEN/WHY; NEVER internal HOW.

- `read`: name every covered source — file, directory, text, image — so the agent stops shelling out to `cat`; omit the chunker, the binary sniffer, the size cap implementation.
- `bash`/`powershell`: teach that output is truncated with a pointer to the full-output artifact; omit the shell backend, pipe handling, and timeout plumbing.
- `codemode`: teach that scripts call tools from inside the sandbox and that output must be returned explicitly; omit the QuickJS runtime and its limits.
- `tool_search`: teach when the active tool set cannot do the task; omit the ranking function.
- `write` + `edit`: split the decision — `write` for new files or full rewrites, `edit` for exact replacement — because that routing choice costs retries.
- A custom tool: teach its grammar and the failure shapes the caller can fix by re-issuing the call with better arguments. Keep recovery that happens silently invisible.

If a detail cannot change an agent decision, it does NOT belong. Each sentence MUST shift a decision.

### Good prompt anatomy

1. **One-line purpose:** agent-vocabulary problem; not "wraps libfoo with X", but "compact, line-anchored edit format".
2. **Input grammar/surface:** operators, parameters, selectors; concrete emitted syntax.
3. **Worked examples:** 3–8 common shapes. The example IS the explanation; do not narrate twice.
4. **Agent-owned failure shapes:** fixable stale anchors, missing payload prefix, fabricated hash; omit silently recovered failures.
5. **Anti-patterns:** real-failure WRONG/RIGHT pairs for retry-causing mistakes, never imagined ones.
6. **Recap:** 3–6 load-bearing lines. pi has no per-tool `<critical>` section, so close the `description` with them; `promptGuidelines` carries the conditional ones.

### Exclude

- Implementation file/function names, module layout.
- Recovery, retry, normalization, caching, fuzzy matching.
- Performance characteristics such as "this is O(n)", unless strategy-changing.
- Telemetry, logging, debug flags, unsettable environment variables.
- Version history, deprecated parameters, "previously this worked differently".
- Cross-tool plumbing such as "this calls `read` under the hood", unless coordination required.

### Examples drive the contract

- Mechanical syntax: one correct example beats three grammar paragraphs.
- The model anchors output format on the latest example: canonical shape last.
- Adjacent WRONG/RIGHT eliminates a retry class.
- Examples MUST be runnable, not pseudo-code. JSON tool → JSON example; custom grammar → real anchors, payload prefixes, line numbers.

### Verify the edit

1. `pi --tools <name>` in a throwaway session with only that tool active, then ask a request the tool should win; read whether the model picks it and passes well-formed arguments.
2. Re-run the probe on the pruned prompt and check that nothing load-bearing reappeared in the predictions — recovered-and-deleted lines were safe, recovered-and-kept lines are waste.
3. `pi.getAllTools()` again: confirm the edited `description`/`promptSnippet`/`promptGuidelines` are what pi reports, since overrides and re-registration can leave the old prose in place.

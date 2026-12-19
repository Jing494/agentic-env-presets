# Agentic environment presets

[![npm version](https://img.shields.io/npm/v/dsh-agentic-env-presets.svg)](https://www.npmjs.com/package/dsh-agentic-env-presets)
[![npm downloads](https://img.shields.io/npm/dm/dsh-agentic-env-presets.svg)](https://www.npmjs.com/package/dsh-agentic-env-presets)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![DSH](https://img.shields.io/badge/DSH-0.1.7%20→%200.3.x-4D6BFE.svg)](https://github.com/Jing494/agentic-env-presets)

[English](README.md) | [中文](README.zh.md)

Two agent presets — **exact clones of the shipped Standard and PTC
compositions** — whose model-facing text describes a plain *agentic coding
environment* instead of naming the harness. Tools, plan mode, compaction,
delegation, subagents, prompt caching and every config value are copied
verbatim from the shipped declarations. The only composition change is one
extra row, `env-identity`.

"Model-facing" is wider than the system prompt: it also covers the **runtime
context snapshot**, **tool schema descriptions**, and the **skill catalog
message** injected every step. Those four kinds of text belong to four
different subsystems, which is why the plugin has seven layers instead of one —
see [How the trick works](#how-the-trick-works).

## Why

The shipped presets tell the model it is running inside DeepSeek Harness —
and not only in the system prompt. The brand name also sits in the runtime
context, in tool descriptions, and in the skill catalog injected every step:
six places in all (see [How the trick works](#how-the-trick-works)).

That text is not neutral. It primes the model with assumptions about its
environment, it leaks into answers, and when you benchmark models or compare
harnesses, the environment itself becomes an uncontrolled variable. It also
tells anyone you share your setup with exactly what you run underneath.

This bundle is deliberately conservative: it clones the Standard and PTC
presets **exactly** — tools, plan mode, compaction, delegation, subagents,
prompt caching, every config value — and changes only what the model reads
about where it is. Pick `标准模式（中性环境）` or `PTC 模式（中性环境）` when
creating a session; they sit next to the shipped presets, and existing
sessions are untouched.

Use it when:

- **Benchmarking or comparing** — the environment stops being a variable, so
  results reflect the model, not the branding around it.
- **Day to day** — the model stops introducing its own origin and acting on
  brand-specific assumptions.
- **Sharing your setup** — presets you hand to other people do not reveal
  the harness underneath.

## Install

Requires a DSH whose prompt API matches this bundle — the rewriter keeps
branches for `0.1.7` through `0.3.x`, while the 1.4.0 preset clones are
generated for `0.3.0-rc.2` (see [Compatibility](#compatibility)). Nothing else
is needed: no build step, no
native dependency, no post-install script.

### From the plugin page (GUI)

The Web GUI's plugin manager installs the same three things through one text box
(**Settings → Plugins → install**). Paste any one of these:

| Paste this | Installs | Resolves as |
|---|---|---|
| `dsh-agentic-env-presets` | latest from npm | registry |
| `dsh-agentic-env-presets@1.4.0` | that exact npm version | registry |
| `https://github.com/Jing494/agentic-env-presets` | GitHub default branch | git |
| `github:Jing494/agentic-env-presets` | GitHub default branch | git |
| `/absolute/path/to/agentic-env-presets` | a local checkout | path |

The box asks for the **package name**, a **GitHub repository URL**, or a **local
directory path** — exactly those three shapes. Things that look right but are not
accepted, each confirmed against the installer's own parser:

| Instead of | Reason it fails |
|---|---|
| `https://www.npmjs.com/package/dsh-agentic-env-presets` | the npm **web page** is not a repository URL. The installer reads it as a git host and the clone fails. Paste the bare package name instead. |
| `npm install dsh-agentic-env-presets` / `dsh plugin add …` | a whole command line is not a spec; paste only the part **after** `add`. |
| `Jing494/agentic-env-presets` | not a valid package name, and not a URL — use the full `https://github.com/…` form. |
| `./agentic-env-presets` | a local path must be **absolute**. |

Install scripts are never needed by this bundle, so the plugin page will not ask
you to approve any build step. If a package it does install wants to run one, the
page stops and asks first — that prompt is the gate, not an error.

### From npm (recommended)

```sh
dsh plugin --profile web add dsh-agentic-env-presets
```

Pinned to an exact version, if you would rather control when it moves:

```sh
dsh plugin --profile web add dsh-agentic-env-presets@1.4.0
```

Pinning only resolves versions that are **already on the registry**. A version
that is tagged in git but not yet published resolves to nothing — npm has no
such version, so the install fails rather than falling back. For anything
ahead of the published release, use the GitHub or local form below.

### From GitHub

Tracks the repository's default branch — you get whatever is committed, including
changes that have not been released:

```sh
dsh plugin --profile web add https://github.com/Jing494/agentic-env-presets
# or the shorthand pnpm accepts:
dsh plugin --profile web add github:Jing494/agentic-env-presets
```

### From a local checkout

For editing the presets or the rewriter itself. `link:` keeps the Host pointed at
this working tree, so a change is visible without reinstalling:

```sh
dsh plugin --profile web add link:/path/to/agentic-env-presets
```

### After installing

Both commands register the bundle as a profile layer automatically. `dsh` then
writes it into `$DSH_HOME/profiles/<profile>/package.json` under
`dsh.profile.bundles`; check with:

```sh
dsh --profile web --dump-config | grep -E 'preset-(standard|ptc)-env'
```

A registered bundle is not the same as a **current** one. `npm install` of a
version range is a copy taken once, so editing this repo changes nothing the
Host loads — and if the profile manifest pins a released version, the next
`pnpm install` restores that release over any file you copied in by hand. The
install is only live when it is a link or a fresh copy:

```sh
ls -ld  $DSH_HOME/profiles/web/node_modules/dsh-agentic-env-presets   # -> this repo?
grep version $DSH_HOME/profiles/web/node_modules/dsh-agentic-env-presets/package.json
cmp     $DSH_HOME/profiles/web/node_modules/dsh-agentic-env-presets/index.js index.js
```

The first line is the one that matters: a symlink means every edit here is live
after a restart, a real directory means you are inspecting a snapshot.

Restart the profile, then pick `标准模式（中性环境）` or `PTC 模式（中性环境）`
when creating a **new** session — the picker lists them next to the shipped
presets. Existing sessions keep the preset they started with.

### Verify the install

```sh
dsh --profile web --dump-config | grep -c env-identity   # expect 2
```

If a bundle cannot load, `dsh` prints `skipping profile bundle "<name>": <reason>`
and boots without it — the profile is never taken down by a bad bundle. Re-running
`add` after fixing the cause reinstalls it.

### Uninstall

```sh
dsh plugin --profile web remove dsh-agentic-env-presets
```

This drops the dependency and its `dsh.profile.bundles` entry in one step, so no
stale layer is left behind. Sessions already running on one of these presets keep
it until they restart.

## Deliverables

| File | What it is |
|---|---|
| [`presets-standard.patch.yml`](presets-standard.patch.yml) | Standard clone, preset id `standard-env`, Loader row `preset-standard-env` |
| [`presets-ptc.patch.yml`](presets-ptc.patch.yml) | PTC clone (`run_code`-only executor, workflow / plugin-market tools disabled), preset id `ptc-env` |
| [`index.js`](index.js) | The `env-identity` rewriter plugin (seven layers, config-driven phrase table and four switches) |
| [`verify.mjs`](verify.mjs) | Reproducible 30-case verification against the real shipped plugins, plus mutation-test instructions |
| [`probe-restrict.mjs`](probe-restrict.mjs) | Proves a tool shadow does **not** bypass a subagent's `tools.restrict()` |
| [`probe-robust.mjs`](probe-robust.mjs) | Proves missing services/fields degrade to a no-op instead of throwing (with a control case) |
| [`gen-presets.mjs`](gen-presets.mjs) | Regenerates both patches from the shipped files (fidelity check/upgrade tool) |
| [`package.json`](package.json) | Bundle manifest; `dsh.bundle.patch` lists both patch files |
| [`icon.svg`](icon.svg), [`locale/en.json`](locale/en.json), [`locale/zh.json`](locale/zh.json) | Official-style icon and localized bundle title/description |
| [`docs/DETAIL.md`](docs/DETAIL.md), [`docs/DETAIL.zh.md`](docs/DETAIL.zh.md) | The detail document each language's `meta.detail` points at |
| [`docs/PUBLISHING.md`](docs/PUBLISHING.md), [`docs/PUBLISHING.zh.md`](docs/PUBLISHING.zh.md) | Repository requirements for publishing and being indexed as a DSH plugin |
| [`LICENSE`](LICENSE) | MIT |
| [`README.zh.md`](README.zh.md) | Chinese README |
| [`移植说明.md`](移植说明.md) | Chinese design/pitfall/porting notes |
| [`PROMPT.md`](PROMPT.md) | The original task brief |

## How the trick works

`includeHarnessIdentity` is a **deployment-level** switch, and an agent preset
cannot mount the prompt registry itself — so no preset can turn it off. What a
preset *can* do is contribute sections in its own scope, and the registry's
scoped layers are keyed by section name: `ScopedLayers.merge()` lets a scoped
section **shadow** a global one of the same name, farthest-ancestor-first, and
`dsh-agent-presets` chains the agent scope to its preset's standing scope with
`bindScopeParent(agentKey, presetKey)`. That is the whole trick:

```
global layer        harness:identity, tool guidance, harness:source,
                    app:web-surface, sandbox:policy, every tool …
        ▲ shadowed by
preset layer        harness:identity (new text), harness:source = "",
                    app:web-surface = "", sandbox:policy = delegating wrapper,
                    each tool = same name, scrubbed description
        ▲ inherited by
agent scope         (per-session additions)
```

The empty shadows still exist as assembly entries, but `renderPrompt` drops
empty sections and empty contexts disappear from the joined snapshot. The
global owner stays mounted for every other preset.

### Brand text lives in **six** places, not one

This was 1.1.1's core blind spot: it covered only the two prompt sections, so a
real session still introduced itself with the brand name.

| Surface | Owner | Seam |
|---|---|---|
| System-prompt sections | `dsh-system-prompt` | same-name `section()` |
| Runtime-context entries | each owner; **re-resolved after assembly** | delegating wrapper in the **agent's** layer; in-place `text` for this preset's own |
| Tool schema descriptions | `dsh-tools` | same-name `tools.register()`, forwarding the executables |
| Loop-injected user messages (skill catalog) | `dsh-tool-skill` and friends | `agent/pre-step`, and it **must** be `{prepend:true}` |
| Tool **results** (file bodies) | `dsh-tools` pipeline | `tools\/post-execute`, replacing `value` only |
| Everything left over | anyone | `system-prompt/assemble` waterfall |

Three of these are counter-intuitive enough to spell out:

- **Runtime context is re-resolved *after* the waterfall.** `dsh-agent-loop`
  runs `assemble()` → waterfall → `refreshContext()` → render, and
  `refreshContext()` re-resolves every context provider. A waterfall-only scrub
  therefore looks perfect in a unit test and leaks in the real request. This
  package shadows each context with a delegating wrapper instead, so the
  re-resolution lands on our function.
- **The skill catalog is appended *after* `next()`.** So the `agent/pre-step`
  listener must be **outermost** (`{prepend:true}`); a default (inner)
  registration has already finished scanning an empty decision by the time the
  catalog — brand text and all — is appended. `verify.mjs` pins this with a
  dedicated case.
- **A tool result is not prose in a prompt.** `read` streams a file body back, so
  a skill or doc file that *discusses* the harness reaches the model as data no
  prompt layer can see — and PTC hands a sub-call `result.value`, not `content`.
  The seam is `tools/post-execute`, and the decision must replace `value`
  **alone**: the pipeline rejects a decision that authors both fields
  (`cannot replace both value and content`), and the value path re-validates the
  schema and re-renders `content` from it.

## What the plugin does (`index.js`)

It is a plain Cordis function plugin (`name`, `inject`, `apply`) with no
runtime dependencies, mounted as one row inside each preset. Seven layers:

1. **Replace the identity.** Register `harness:identity` in the preset scope
   with `config.identity`. Same name ⇒ the global one is replaced, not
   duplicated.
2. **Silence harness-maintenance context.** When `silenceDevContext` (default
   `true`), register `harness:source` and `app:web-surface` — both the section
   and the runtime-context halves, four names total — with empty text. This is
   what removes the checkout path and GUI URL, without unmounting their owner.
3. **Shadow the runtime contexts.** The wrapper is installed in the **agent's
   own layer**, not the preset's, and its `text` resolves whatever provider
   currently wins the name before scrubbing. Doing it in the preset layer would
   *occupy* the name: `dsh-base` mounts a global `tool-subagent`, every preset
   re-declares it, and the preset's own row would then fail activation with
   `already registered in this scope` — one failed row blocks every new session.
   The agent's layer competes with nobody and still wins, because
   `assemble()`/`refreshContext()` merge along the same scope chain. Providers
   declared in the preset's *own* layer are rewritten in place instead, for the
   same reason: re-registering them there cannot win.
4. **Shadow tool descriptions.** Every branded tool gets all three
   documentation surfaces rewritten: the top-level `description`, every nested
   `description`/`title` inside `parameters`, and the same fields inside
   `output.schema`. `enum`, `const`, `default`, `$ref` and property NAMES are
   data or identifiers and stay byte-identical, as do
   `execute`, `render` and `when`. PTC mode inlines all three surfaces into its
   `tools:sdk` prompt section, so both executors are covered by the one fix.
   Inherited tools are re-registered under their own name; tools declared in the
   preset's **own** layer are rewritten in place, because `tools.view()` without
   a scope reports the *global* view — empty in a deployment that disables its
   tool rows globally and re-declares them per preset, which left every such
   description unscrubbed. The reserved `run_code` name is skipped. A shadow
   does **not** bypass a subagent's `tools.restrict()`: a preset layer is an
   inherited layer and still has to pass `admits()`.
5. **Rewrite a `complete: true` prompt.** Such a section is restored by
   `assemble()` **after** the waterfall, from the pre-waterfall snapshot, as the
   **entire** prompt — none of the four layers above can reach it. In an
   ancestor layer a same-name re-registration (keeping `complete`) works; in
   **this preset's own** layer that re-registration must throw, so the section
   object is rewritten **in place** (after checking that it is neither frozen
   nor shared between layers, and restored on unload). The shipped `minimal`
   preset sets `complete: true`, so this is a real path, not a hypothetical one.
6. **Scrub what is left.** A scope-filtered `system-prompt/assemble` waterfall
   listener as a last resort, plus an outermost `agent/pre-step` listener that
   rewrites the injected **skill catalog and skill bodies** (`skill-catalog`,
   `skill-invocation`, …) while excluding the caller's own messages by id.
7. **Scrub tool results.** A `tools/post-execute` listener replaces only
   `value`, and only when the scrubbed tree is a different object. It skips a
   failed result (no `value` to replace, and the message is the tool's own
   diagnostic), a nested `parent` execution (that would change what a running
   `run_code` script receives mid-flight), and any decision that already
   carries `value` or `content` from an inner listener. Within the tree it
   rewrites **string leaves only**: `read.lines[].text` is prose, `read.path`,
   `offset` and every number are data. A leaf that *looks like* a path
   (`/sdcard/DSH/notes.md`, `@deepseek-ai/dsh-tool-bash`) is left byte for
   byte — rewriting a path builds a follow-up call the filesystem cannot
   resolve.

The phrase table is literal `split/join` and **order matters** (longest first):
the space-suffixed `DeepSeek Harness ` pair runs before the bare one, so "the
DeepSeek Harness implementation checkout" becomes "the implementation checkout"
instead of "the the …". The same ordering rule fixes the **compound
parenthetical**: `DSH (DeepSeek Harness)` and its three variants must run
**before** the bare rules, or the inner phrase is replaced first and the outer
one then wraps the result — `the agentic coding environment (the agentic coding
environment)` is exactly what one shipped skill description produced.

A bare `DSH` left in prose is caught by a **narrow regex with guarded
lookarounds**, `(?<![\w$.\-\/\\])DSH(?![\w\-\/\\])` — the `/` and `\` keep
path *segments* intact too, not just identifiers. That reverses 1.1.1's "never
regex" rule, because a pure phrase table always lags whatever a plugin author
writes next. A substitution at the head of a sentence is capitalised
(`DSH rules apply` becomes `The … rules apply`), while **CJK context gets no
English article** (`DSH 的规则` never becomes `The … 的规则`). The assertions keep
these byte-identical:

```
$DSH_HOME   DSH_ENV_PREFIX   __DSH_BOOT__   engines.dsh
@deepseek-ai/dsh-tool-bash   DSH-1234   myDSHThing
```

The listener returns **copies** of the section/context entries. Assemblies are
shared with the registry until the waterfall returns, and mutating them in
place would leak into other agents' later requests.

Deliberately **not** done: no global patch to framework prompt strings; no
`complete: true` section (that would swallow tool guidance, plan mode and the
SDK docs and break prompt caching); no renaming of tools (that is the call
surface — a rename breaks tool dispatch outright); no touching `$DSH_*`
identifiers.

### Config

```yaml
- id: env-identity
  name: 'dsh-agentic-env-presets'
  config:
    identity: You are an AI coding agent working inside an agentic coding environment.
    silenceDevContext: true        # optional, default true
    scrubToolDescriptions: true    # optional, default true; false = prompt+context only
    scrubLoopMessages: true        # optional, default true; false = leave loops alone
    scrubToolResults: true         # optional, default true; false = leave tool output alone
    bareToken: true                # optional, default true; false = phrase table only
    replacements:                  # optional, defaults to DEFAULT_REPLACEMENTS (whole table)
      - ['DSH（DeepSeek Harness）', 'the agentic coding environment']  # compound first
      - ['DSH (DeepSeek Harness)', 'the agentic coding environment']
      - ['DeepSeek Harness ', '']
      - ['DeepSeek Harness', 'the agentic coding environment']
      - ['DSH Marketplace', 'plugin marketplace']
      - ['DSH file policy', 'file policy']
      - ['DSH file sandbox', 'file sandbox']
      - ['extend DSH itself', 'extend the environment itself']
```

The four switches exist for **diagnosis and porting**, not daily use: when one
layer is suspected of over-reaching, switching layers off one at a time
localizes it. `bareToken: false` restores the old literal-phrase-only behavior.

## Compatibility

The manifest declares **no `engines.dsh`** on purpose. A narrow range such as
`^0.2.2-rc.1` covers only `0.2.2`–`0.2.5`, so the bundle would be **rejected
outright** the moment the engine moves past that window — exactly the failure
mode where upgrading the engine forces upgrading the plugin first. Instead:

- `peerDependencies` declares `@deepseek-ai/dsh-system-prompt": ">=0.1.0-0"`,
  which `semver` matches with `includePrerelease`, so prerelease engines count.
- The sections the plugin touches (`harness:identity`, `harness:source`,
  `app:web-surface`) and the prompt API it calls (`getSectionOrder`,
  `getContextOrder`, `system-prompt/assemble`, `refreshContext`) exist from
  `0.1.7` through `0.3.x`. This release was verified against the installed
  `0.3.0-rc.2`; earlier runs covered `0.1.7-rc.2` and `0.2.2-rc.3`.

> ⚠️ **The preset clones are version-bound.** In 1.4.0, both
> `presets-*.patch.yml` files are generated from the `0.3.0-rc.2` shipped
> declarations and name packages that only exist in 0.3 (`dsh-tool-document`,
> `dsh-tool-cordis`, `dsh-tool-registry-ptc`, …). Installing 1.4.0 on a
> `0.2.x` / `0.1.x` engine leaves unresolved preset rows — the old-shape
> compatibility branches in `index.js` cannot rescue the preset declarations.
> Use the release that matched that engine (1.3.0 for `0.2.2-rc.3`), or
> regenerate both clones with `node gen-presets.mjs <that engine's presets dir>`.
> 1.4.0's `verify.mjs` / `probe-*.mjs` also import the 0.3
> `dsh-tool-registry-*` package names directly, so an older engine needs the
> matching older scripts. 1.4.0 was **not** executed against an old engine.

Concrete recommendation for older engines — pin the release whose **preset
rows** match that engine generation instead of installing 1.4.0. The table was
checked by unpacking each engine's `@deepseek-ai/dsh-web-app` presets and
comparing the plugin arrays with every git tag:

| DSH engine | Install this version | Evidence |
|---|---|---|
| `0.3.0-alpha.1` – `0.3.0-rc.2` | `1.4.0` (this tree) | preset rows match `0.3.0-alpha.1` / `0.3.0-rc.1` / `0.3.0-rc.2`; **runtime executed only on installed `0.3.0-rc.2`** (30/30 verify + probes). Until v1.4.0 is tagged/published, install with `link:<absolute path>` or the GitHub URL — `@1.4.0` from npm will not resolve yet |
| `0.2.2-rc.2` – `0.2.2-rc.5` | `1.3.0` | preset rows match all four engine tarballs exactly (the four shipped preset pairs are byte-identical); original runtime verification was on `0.2.2-rc.3` |
| `0.2.2-rc.1` | `1.2.1` (also `1.2.0` / `1.1.1`) | preset rows match `0.2.2-rc.1` exactly |
| `0.1.7-rc.2` | no matching published tag found | an old README claimed plugin-API testing on `0.1.7-rc.2`, but no tag's preset rows match its shipped presets (which include `dsh-tool-subagent-control/list-agents` and `dsh-tool-ralph`, absent from later releases); regenerate clones with `gen-presets.mjs` for that engine |
| other prereleases (`0.2.3-alpha.1`, `0.2.3-alpha.2`, …) | no matching tag | regenerate the clones with `node gen-presets.mjs <that engine's presets dir>` and run that engine's matching verification; `@0.2.3-alpha` does not match any tag either |

If the installed engine is not in this table, do not guess a version: check
its `dsh-web-app/presets/standard.patch.yml` row names, regenerate the clones
with `gen-presets.mjs`, and verify on that engine.

If a future engine renames those sections, the bundle is **skipped at startup**
with a diagnostic naming the missing piece, and the profile still boots — a bad
bundle never takes the harness down with it.

### The 0.3 boundary, stated plainly

1. **0.3 changed internal shapes and the shipped preset rows.** `tool-fs` no
   longer states `applyPatch: false` (`apply_patch` now follows `edit`),
   `tool-office` → `tool-document`, the standard preset gained
   `tool-cordis`, PTC's `tool-executor-ptc` → `tool-registry-ptc`, and so on.
   Both clones must be regenerated from the **installed** declarations;
   case 28 compares the plugins array with the installed official file row by
   row and checks every package resolves, so a future rename fails here.
2. **Both internal API shapes have compatibility branches.** 0.3 changed
   `systemPrompt.sections` values from section objects to registration arrays
   (entries shaped `{ definition }`), made tool executors root registries,
   removed `tools.view()` / `executable()` / `resolve()` / `schemas()` /
   `definitions()`, dropped `{ when }` from `tools.register()`, and turned
   `exec.parent` from a token into `{ token, host }`. The plugin detects the
   shape and keeps the pre-0.3 path as a fallback.
3. **The Android build is not the npm build.** The shipped app bundles a
   patched engine (marker `dsh-mobile`) whose version string matches npm but
   whose code does not. The layers are verified against the **installed**
   packages (that is what `verify.mjs` mounts), and the preset clones are
   regenerated against the **installed** preset declarations. Upgrading the
   engine is therefore: regenerate the two patches, run `verify.mjs`, run the
   probes, and run a mutation test. If the pipeline contract moved, case 24
   fails loudly instead of silently leaking.

## Verification

`verify.mjs` mounts the **real** `dsh-system-prompt`,
`dsh-harness-dev-context`, `dsh-persona`, `dsh-tools`,
`dsh-tool-registry-native`, `dsh-tool-registry-ptc` (for its real
`renderToolsSdk`), `dsh-agent` and `dsh-scope` packages, plus the two
Host services `dsh-harness-dev-context` injects (`webApp`,
`sessionProjections`). It opens a preset scope, chains an agent scope beneath
it, then follows the loop's **real order** — assemble, refresh, render, resolve
tools, run the pre-step chain, dispatch a tool call — and asserts with exact
substring checks. Thirty cases:

| Case | Assertion |
|---|---|
| 1 default config | identity is the new text; maintenance sections/contexts are empty; **no brand text on any of the four surfaces**; no doubled "the the" |
| 2 `silenceDevContext: false` | maintenance paragraphs stay (that is what disabling silence means), but the scrub still removes every brand phrase |
| 3 baseline preset (no env row) | brand text is **still present** — proving nothing leaked into the global/deployment layer |
| 4 after `refreshContext()` | the loop re-resolves contexts **after** the waterfall; the result must still be clean, and the file-policy text must not have been emptied |
| 5 tool schemas | top-level descriptions **and nested `parameters` documentation** scrubbed; identifiers byte-identical; `enum`/`default`/property names (data) preserved; the baseline tool description still original |
| 6 skill catalog | the catalog message is **actually rewritten** (not merely skipped), and `source.entries` is unpolluted |
| 7 identifier safety | `$DSH_HOME`, `__DSH_BOOT__`, `engines.dsh`, `DSH-1234` and friends survive verbatim |
| 8 mount-order independence | the same plugins in **two different mount orders** must both be clean — the shadow scan was once aborted by its own empty shadows and leaked in only one order |
| 5b PTC `tools:sdk` render | Renders the shadowed definition through the **real `renderToolsSdk()`**: prose must be clean and the `enum` data (`"DSH" \| "DeepSeek Harness"`) must survive |
| 9 `complete: true` in either layer | In an **ancestor** layer a tracked same-name twin shadows it; in **this preset's own** layer (a sibling `dsh-persona` row) the section object is rewritten **in place**. Neither placement may leak, and a fixed placement must not warn |
| 10 Readable wording | Sentence-initial substitution is capitalised, mid-sentence stays lowercase, CJK context gets **no** English article, and identifiers are byte-identical |
| 24 tool result `value` | A real `ctx.tools.execute()` dispatch of a `read`-shaped tool: `lines[].text` scrubbed in the **`value`** (what PTC sees) *and* in the re-rendered `content`, decision carries `value` and **not** `content`, `path`/`offset`/`number` byte-identical, a `/sdcard/DSH/notes.md` **and** a `/sdcard/DeepSeek Harness notes/` segment untouched (only the shape test saves the second), no `(the agentic coding environment)` double-parenthesis, a clean result left identity-equal, a failing result's ENOENT message verbatim, a `parent`-bearing (PTC) sub-call raw, and a synthetic `isError` result never given a `value` |
| 25 another listener's decision | An inner listener that already chose `content` (or `value`) must win: no `cannot replace both value and content` throw, and neither field is overwritten |
| 26 pre-mount context | A **function** provider registered **before** our row mounts, with no `system-prompt/change` event and no agent, must still come out clean after `refreshContext()`. This is the only assertion protecting the mount-time `rescanContexts()` call — deleting it kills this case alone, because the agent layer and the change listener already cover everything else |
| 27 shadow ownership | The agent-layer shadow must live in the **agent's own scope**. Registered on the preset instead, it keeps occupying that layer's name after the agent is torn down, and the next sibling row declaring the same name fails to mount with `already registered in this scope` — invisible in any assembled text, so the assertion is on the **mount outcome** |
| 28 clones vs official declarations | Both patches are compared row-by-row with the installed engine's official `standard`/`ptc` plugins arrays: apart from the header/metadata/`env-identity`, the arrays must be identical and every plugin package name must resolve in the installation |
| 29 complete-section twin lifecycle | When an ancestor `complete: true` section is replaced with new text the twin follows and stays clean; when the source is disposed the twin is collected so a removed complete prompt cannot outlive it |

It runs from any directory (it locates the dsh installation itself and imports
by absolute path, because ESM does not honor `NODE_PATH` and this filesystem
disallows symlinks):

```sh
node verify.mjs                      # or: node verify.mjs <dsh-install>
echo $?                              # 0 = all pass, 1 = failure
```

Each case prints the exact text that surface would send to the model, so the
result can be eyeballed as well as asserted.

### Always run the mutation tests

A suite that always passes is not a suite. Run at least these two; **both must
FAIL**:

```sh
# drop prepend: the skill-catalog case (6) must fail
sed -i "s/onPreStep, { prepend: true }/onPreStep/" index.js && node verify.mjs

# drop the agent-layer context shadow: cases 1, 2, 4, 8 and 23 must fail
#   (delete the shadowContextsForAgent(...) call inside agent/created)

git checkout index.js    # restore
```

Both were run against 1.3.0. The first hits case 6 alone. The second hits five —
cases 1 and 2 (printed under their labels `env preset (default config)` and
`env preset (silenceDevContext: false)`, so grep for `ASSERTION: FAIL` rather
than for a case number), plus 4, 8 and 23. Every other case still passes.

The obvious third one — deleting the mount-time `rescanContexts()` call — used
to be listed here and no longer works as a probe: it now kills **case 26 and
nothing else**, because the agent-layer shadow and the change listener between
them already cover every case the old suite had. Case 26 was added for exactly
that reason, and it is the only assertion that goes red when that call goes
away. Two overlapping seams are good for the product and bad for a test suite;
a seam with no failing assertion is a seam nobody will notice losing.

A third probe, added with case 27 — delete the effect's owner:

```sh
# move the agent-layer shadow onto the preset's scope: case 27 must fail
#   (replace `agent.ctx.effect(` with `ctx.effect(` in shadowContextsForAgent)
```

That one is worth running precisely because it is invisible: the suite said
`ALL 27 CASES PASS` under it before case 27 existed, since every other case
builds a fresh `Context` and only ever reads assembled text. What actually
breaks is the NAME — the wrapper stays claimed in the preset layer after the
agent is gone, so the next sibling row to declare that name is rejected.

Four more, added in 1.2.1 for the defects that broke a real deployment:

```sh
# scan every scoped layer again: case 20 (sibling-preset collision) must fail
#   (replace the ownLayerOf(...) block in shadowContexts with a loop over
#    prompt.layers.scoped.values())

# ask tools.view() without a scope: case 21 (preset-layer tools) must fail
sed -i "s/tools.view(state.scope)/tools.view()/" index.js && node verify.mjs

# close over the provider instead of resolving it: case 23 must fail
#   (replace `const current = resolveCurrent();` with `const current = provider;`)

# register the agent-layer shadow on the preset context: case 22 must fail
#   (replace `agent.ctx.effect(` with `ctx.effect(` in shadowContextsForAgent)
```

Six more, added with the tool-result layer. All six were run against 1.3.0 and
every one of them fails the named check — no guard in that layer is unpinned:

```sh
# author `content` instead of `value`: case 24 fails on valueClean
#   (return { ...decision, content: [...] } instead of { ...decision, value })

# drop the path shape test: case 24 fails on phrasePathByteIdentical
#   (delete the PATH_LIKE bail in scrubValue; the bare-token lookarounds still
#    protect /sdcard/DSH/notes.md, so only the PHRASE-shaped path catches it)

# drop the compound-parenthetical entry: case 24 fails on compoundPairCollapsed
#   (delete ['DeepSeek Harness (DSH)', NEUTRAL]; the outer phrase scrambles
#    first, then the inner one, leaving `... (the agentic coding environment)`)

# always return a new value: case 24 fails on cleanUntouched
#   (delete `if (value === result.value) return decision;`)

# scrub nested sub-calls too: case 24 fails on nestedUntouched
#   (delete `if (exec?.parent !== undefined) return decision;`)

# hand a failed result a value: case 24 fails on errorValueNeverAuthored
#   (delete the `result?.isError === true` bail; the pipeline would throw
#    `cannot replace the value of a failed result`)
```

Two more probes cover the "do not break the harness" side; exit code 0 means
pass:

```sh
node probe-restrict.mjs   # a shadow does not resurrect a tools.restrict()-denied tool
node probe-robust.mjs     # no tools service / no layers / empty config / a throwing provider
```

The last case in `probe-robust.mjs` is a **control experiment**: when a context
provider throws on its own, it throws with the plugin absent too. The assertion
is "identical with and without the preset", not "never throws".
## Limitations / what this cannot change

- **This changes the model-facing text, not the product.** The Web GUI, the
  CLI help (`dsh --help`), the plugin manager, the marketplace copy, and the
  onboarding text still name the harness. A preset cannot reach any of them,
  and should not try.
- **It is per-agent, by construction.** Other presets, other sessions, and the
  deployment layer keep the original prompt, so an agent that maintains the
  harness can still describe it accurately. If the brand text ever disappears
  from a *baseline* preset, the shadowing leaked — that is exactly what case 3
  checks.
- **Empty-shadowed sections still exist.** They render to nothing, but
  `SystemPrompt.assemble()` lists them; a tool inspecting the raw assembly sees
  two empty entries. Intentional and harmless.
- **It is harness-shaped.** It relies on `ScopedLayers` shadowing by section
  name, `system-prompt/assemble` being a scope-filtered waterfall,
  `refreshContext()` reading the registry, the `agent/pre-step` waterfall order,
  and the preset→agent scope chain. On a platform without those seams, see the
  porting section in [`移植说明.md`](移植说明.md).
- ~~Tool *parameter* descriptions are not scrubbed~~: **fixed in 1.2.0**. Nested
  `description`/`title` fields are now rewritten recursively, while
  `enum`/`const`/`default`/`$ref` and property names are left alone — those are
  data or identifiers, and changing them would break argument construction.
- ~~Skill bodies are not scrubbed~~: **fixed in 1.2.0**. `skill-invocation` is
  appended by the same `agent/pre-step` hook as the catalog, so the body is
  scrubbed too (see `verify.mjs` case 6).
- ~~A `complete: true` prompt takeover~~: **fixed in 1.2.0.** An ancestor-layer
  section is shadowed by name; a same-layer one has its registry entry rewritten
  in place (case 9). Only a frozen or cross-layer-shared object falls back to a
  warning instead of a fix, and that is logged loudly rather than silently.
- **Skill NAMES** (e.g. `dsh-plugin-store`) and the on-disk `SKILL.md` files are
  untouched. The name is the call surface — renaming it breaks `skill()`. The
  file itself lives outside the prompt layer; this package scrubs it only as it
  enters the model context.
- **A path is data, not prose.** Both the bare-token regex and the tool-result
  scrub refuse to rewrite a string that is a path: `(?<![\w$.\-/\\])DSH(?![\w\-/\\])`
  leaves `/sdcard/DSH/notes.md` and `@deepseek-ai/dsh-tool-bash` alone, and
  `scrubValue()` bails on any leaf that looks like one. A rewritten path is a
  latent bug: the next `read` call names a file that does not exist. The cost
  is that prose *inside* a path-shaped string is not scrubbed — a fair trade,
  and case 24 pins it.
- **The phrase table is deployment-specific.** Shipped wording is the default;
  a deployment that changed its prompts should edit `config.replacements`. A
  bare `DSH` in prose is caught by the guarded regex; add new brand terms to the
  table. Re-run `verify.mjs` — and one mutation test — after any framework
  upgrade.

## Upgrading the clones

Both patches are verbatim clones. After a DSH upgrade, regenerate and diff:

```sh
node gen-presets.mjs <dsh-install>/node_modules/@deepseek-ai/dsh-web-app/presets
diff -u <shipped>/standard.patch.yml presets-standard.patch.yml
```

The diff must be exactly the header, the row id, the metadata block, the
`env-identity` row, and whatever the shipped presets themselves changed.
`0.3.0-rc.2` changed: `tool-fs` lost `applyPatch: false`, the standard
preset gained `tool-cordis`, `tool-office` became `tool-document`, PTC's
`skill-filesystem` regained `customSkillDirs`, `tool-executor-ptc` became
`tool-registry-ptc`, and the plugin-manager disabled expression moved to the
official one. Regeneration absorbs them by construction — which is the point
of cloning rather than hand-maintaining; **case 28** of `verify.mjs` also
compares both files row by row against the **installed** official declarations
and resolves every plugin package, so do not rely on eyeballing a diff.

### Changelog

**2026-12-19 — 1.4.0: DSH `0.3.0-rc.2` compatibility (root tool registries + section registration arrays).**

After the app upgraded to `0.3.0-rc.2`, the 1.3.0 preset clones referenced
packages that no longer exist (`@deepseek-ai/dsh-tool-office`,
`@deepseek-ai/dsh-tool-executor-ptc`, …), and the plugin called
`tools.view()` / `executable()` / `resolve()` / `schemas()` /
`definitions()`, all removed from the new engine — new sessions could not
compose the presets or leaked brand text.

This round:

- Both preset clones were regenerated from the **installed** `0.3.0-rc.2`
  declarations, absorbing: `tool-fs` losing its `applyPatch: false`
  (`apply_patch` now follows `edit`), the standard preset gaining
  `tool-cordis`, `tool-office` → `tool-document`, PTC's
  `skill-filesystem` regaining `customSkillDirs`, `tool-executor-ptc` →
  `tool-registry-ptc`, and the plugin-manager disabled expression matching
  the official one. `gen-presets.mjs` no longer hard-codes the shipped
  `order` (PTC is 3 in 0.3, not 2).
- `systemPrompt.sections` is now `Map<name, SectionRegistration[]>` in 0.3:
  own-layer detection, complete-section resolution, and the `complete: true`
  shadow all read registration arrays; an ancestor complete-section twin now
  follows source replacement and is collected when its source disappears, so
  a removed complete prompt cannot outlive it. The old map shape keeps a
  compatibility branch.
- Tool executors became root registries in 0.3 (a PTC root exposes only
  `run_code`), and `tools.view()` is gone: a new path enumerates scoped
  tool visibility from `tools.layers` (with old `view()` as fallback),
  `tools.register()` no longer takes `{ when }`, and `tools/post-execute`
  prefers `exec.definition` (while `exec.parent` is now an object and the
  definedness guard still holds).
- `verify.mjs` grew to **30 cases**: case 28 compares both clones row by row
  with the installed official declarations and resolves every plugin package;
  case 29 covers the complete-section twin's replacement/disposal lifecycle.
  `probe-restrict.mjs` and `probe-robust.mjs` migrated to the new package
  names and registry API.
- Measured on this machine: `node verify.mjs` (30/30 PASS) and both probes
  pass; mutation tests were rerun against the installed `0.3.0-rc.2`.
  Version bumped to `1.4.0`.

**2026-12-12 — 1.3.0: tool results, compound parentheses, and paths as data.**

Upgrading the app to `0.2.2-rc.3` regenerated the two preset clones
(`customSkillDirs`, `interrupt: false`, a `tool-office` row) and turned up the
one leak surface the six existing layers structurally cannot reach.

`customSkillDirs` now mounts `dsh-agent-preset/skills/dsh-doc` — 279 KB of
documentation about the harness. Its `SKILL.md` body is covered (the
`skill-invocation` pre-step already handles it), but its 16 `references/*.md`
are read with the `read` **tool**, so they arrive as *tool output*. A prompt
layer cannot see that, and PTC hands a `run_code` sub-call `result.value`, not
`content` — a content-only fix would have been invisible there.

Layer 7 closes it with a `tools/post-execute` listener that replaces **`value`
only**: the pipeline rejects a decision carrying both fields, and the value
path re-validates the schema and re-renders `content` from it. Failed results,
nested `parent` executions, and decisions another listener already authored are
skipped. `verify.mjs` proves it through a real `ctx.tools.execute()` dispatch.

Two defects found by using the package on itself:

- **Compound parentheticals.** `DSH (DeepSeek Harness)` was rewritten twice —
  the inner phrase first, then the outer — producing `the agentic coding
  environment (the agentic coding environment)`. It was visible in the live
  skill catalog. The four compound variants now run before the bare rules.
- **Paths were being rewritten.** A bare-token regex without `/` in its
  lookarounds turned `/sdcard/DSH/notes.md` into
  `/sdcard/the agentic coding environment/notes.md`. A path is data; only prose
  is rewritten now, enforced in both the regex and `scrubValue()`.

`verify.mjs` grew to 28 cases: case 26 pins the mount-time context scan
(asserted through `refreshContext()`), case 27 pins which scope owns the
agent-layer shadow.
Layer 7 carries six mutation tests and every one of them kills a different
named assertion — including two that a real dispatch
cannot reach at all: a `parent`-bearing call (only `ToolExecutionPipeline`
threads `parent`) and a synthetic `isError` result (a failed result has no
`value` to replace, so the guard is only reachable by hand).

A deployment lesson came out of the same upgrade. The profile had this bundle
pinned to a released version, so `node_modules` held a **copy**, not a link: the
repo was fixed and the running Host was not, and the symptom was the compound
parenthetical still rendering in the skill catalog. Copying the files in by hand
works only until the next `pnpm install` puts the release back. Both are
documented in [After installing](#after-installing) — check `ls -ld` on the
install before believing anything you read out of the repo applies at runtime.

**2026-11-14 — 1.2.1: stop claiming context names other presets own.**

Creating a session failed outright:

```
agent-preset/invalid: prompt context "tool:subagent:depth" is already registered in this scope
```

The context scan walked **every** scoped layer, so a name owned by a different
preset looked like an unshadowed global. This plugin then claimed it in its own
(later, farther) layer, and the preset's own `tool-subagent` row — mounted after
`env-identity` — could not register it in that same layer. One failed row fails
the whole preset, so every new session was refused.

Two more defects had the same root: asking a scoped registry the wrong question.

- The same name can legitimately exist **globally and in the preset**.
  Shadowing the global copy *from the preset layer* occupied the name and broke
  the preset's own row. Inherited contexts are now shadowed in the **agent's**
  layer; own-layer providers are rewritten in place. (Verified: without this
  plugin, a global and a preset copy of one name coexist fine — so this was our
  bug, not the presets'.)
- `tools.view()` without a scope reports the **global** view, which is empty in
  a deployment that disables its tool rows globally and re-declares them per
  preset. Every preset-layer tool kept its brand text.

And an agent-layer wrapper must resolve the **current** winner per call. Closing
over the provider froze the text: a replaced provider never reached the model.

`verify.mjs` grew to 24 cases, each with a mutation test that must fail.

**2026-11-14 — 1.2.0: the scrub now reaches what the model actually reads.**

A session running the `standard-env` preset still introduced itself as
"running inside DSH (DeepSeek Harness)". Pulling that request out of the
session log showed the leak came from **three surfaces 1.1.1 never touched**:

| Surface | Observed |
|---|---|
| Runtime context | `Current DSH file policy: … the DSH file sandbox …` |
| Tool schema descriptions | 11 occurrences, e.g. `Search the DSH Marketplace catalogue of DeepSeek Harness plugins` |
| Skill-catalog user message | 3 occurrences, `Find and install DeepSeek Harness (DSH) plugins` |

And the runtime context it *thought* it covered was only covered at the instant
`assemble()` runs: `dsh-agent-loop` calls `refreshContext()` after the
waterfall, re-resolving every provider and putting the original sentence back.
The old `verify.mjs` asserted on `assemble()`'s output, which is why all three
of its cases passed.

Fixes and hardening:

- **Delegating context shadows**, so `refreshContext()` resolves a scrubbed
  function instead of the original provider.
- **Tool shadowing** (forwarding `execute`/`output`/`when`), which also fixes
  PTC mode inlining the same descriptions into `tools:sdk`.
- **Skill-catalog scrubbing**, registered `{prepend:true}` so it runs outermost
  — the catalog is appended after `next()`, so a default inner registration
  would silently do nothing.
- Bare `DSH` now falls to a guarded narrow regex; identifiers such as
  `$DSH_HOME` stay byte-identical.
- `verify.mjs` grew from 3 cases to 7, each pinning one of the paths above,
  with mutation tests proving they can actually fail.

**2026-11-11 — re-cloned against DSH `0.2.2-rc.1` (fixes a broken row).**

Both files had drifted from the shipped declarations. The visible symptom was

```
tool-subagent-list-agents (@deepseek-ai/dsh-tool-subagent-control/list-agents): never started
```

reported by `@deepseek-ai/dsh-agent-preset-registry` while mounting
`standard-env` / `ptc-env`. The row imported
`@deepseek-ai/dsh-tool-subagent-control/list-agents`, but that package's
`exports` map has **no `./list-agents` subpath** — `list_agents` is registered
by its main entry (`apply()` calls `registerListAgents(ctx)`). The import could
therefore only fail with `ERR_PACKAGE_PATH_NOT_EXPORTED`, the Loader logged the
import error and left `entry.fiber` undefined, and the audit rendered it as
"never started". The shipped `standard`/`ptc` presets never declare such a row.

Fixed by regenerating both files verbatim from the 0.2.2-rc.1 declarations, so
the row is gone. The same regeneration also restored three drift items that had
silently changed behavior:

| Row | Before | After (matches shipped) |
|---|---|---|
| `tool-fs` | no `config` (applyPatch defaulted off, but the comment was gone) | `applyPatch: false` |
| `tool-subagent` | `modelSelectionSettings: true` (not a config key) | `modelSelection: true` + `modelDiscovery: true` |
| `tool-executor-ptc` (ptc only) | `@deepseek-ai/dsh-agent-tool-presentation` (`mode: ptc`) | `@deepseek-ai/dsh-tool-executor-ptc` |

**2026-11-13 — publishable manifest.** Renamed to the unscoped
`dsh-agentic-env-presets`, dropped `private`, added `license: MIT`,
`repository`, `icon`, `keywords`, `main`, and the locale `meta.detail` docs;
wide `peerDependencies` replaces any `engines.dsh` pin (see Compatibility).

**2026-11-14 (same day, after the compatibility audit) — two more real gaps closed; 9 cases.**

Auditing upgrade cost and cross-version compatibility surfaced two more surfaces:

| Gap | Symptom |
|---|---|
| Documentation inside `output.schema` | `dsh-tools` never shows it to the model, but PTC's `renderSdk()` renders it into `tools:sdk`, where nested `description` becomes a `#` comment |
| Skill **bodies** | `skill-invocation` is appended by the same `agent/pre-step` hook as the catalog; only the catalog was being scrubbed |

Also measured: 0.1.7-rc.2 and 0.2.2-rc.3 both work in either direction, and
`gen-presets.mjs` absorbs every shipped-preset change automatically (3 of them
between rc.1 and rc.3). The suite grew to 9 cases, with case 5b asserting on the
output of the **real `renderToolsSdkPy()`** while keeping `enum` data intact.

## License

[MIT](LICENSE) © 2026 Jing494

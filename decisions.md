# toghen-skills — decisions

## Ruled: a skills marketplace in Toghen (23 October 2026)

Egildo asked for Toghen to keep a Figma skill and a FigCraft skill, updated often and pinned to the version they document, and a skill for the pipeline from a repository to both; Toghen gains a package that is a skills marketplace. Researched first, by four agents: Figma's documentation online, FigCraft's latest release measured live, Toghen's own pipeline, and the marketplace format (`.reference/skills-research/`, 23 October 2026).

- **Where the marketplace lives.** Ruled: the manifest at the repository's root, the skills in this package. Rejected: everything inside the package, which a remote user could not add without an unconfirmed setting.
- **How many plugins.** Ruled: one, `toghen`, with three skills. Rejected: three plugins.
- **How a skill pins a version.** Ruled: `compatibility` and `metadata` in the frontmatter, and a table at the top; the plugin's version counts the text. Rejected: a table alone.
- **Which FigCraft.** Ruled: 0.10.0, the app and its command line both, upgraded on this machine.
- **Order.** Ruled: the FigCraft target finished first (figma 6.3.0), the skills after, so they describe it finished.

## What the writing found (23 October 2026)

The three skills were drafted by the agents that did the research, then checked against each other and against the code: the pipeline's author checked every Toghen command, flag, message and refusal in the other two; the FigCraft researcher checked the pipeline's statements about FigCraft against 0.10.0. Eleven errors were fixed before the first commit, among them a FigCraft start that would have waited forever (`open -a` hands an argument only to a new instance), `--library` listed as a per-component refusal when it is an argument error, and "FigCraft has no libraries", when FigCraft 0.10.0 has local libraries and lacks only keys.

**Defects in Toghen the research found, taught by the skills as they are today and not fixed here:**

- The command line's pairing hint names a *System pane*; the code field is in the Load pane's Source card (`cli/run.ts`).
- `toghen-query check` exits 0 when it lists problems, so it cannot gate a CI step on its own.
- Export to DTCG exists only on the plugin's screen; no command.
- `--library` beside a FigCraft flag says FigCraft has no libraries; it has local ones, without keys (`cli/main.ts`).
- `toghen-figma`'s docs are stale against Figma's documentation as of 23 October 2026 in twelve places (`.reference/skills-research/figma-docs-2026-10-23.md`, *Contradictions*): among them the per-plan mode limits, `clientStorage`'s 5 MB quota per plugin, pattern fills, vertical wrap, and the typings, at 1.139 where 1.142 is current.

## Fixed: the four defects the skills taught (23 October 2026)

The defects listed above under *What the writing found* were fixed in Toghen's round of the small defects (`.reference/plans/toghen-figma/plan-2026-10-23-small-defects.md`), and the skills stop teaching the workarounds. Plugin 0.3.0; the skills pin figma 6.3.1 and query 0.2.0.

- **The pairing hint** names the Source card at the foot of the Load pane (figma 6.3.1).
- **`toghen-query check`** exits 1 when it lists incomplete tokens, holes or non-factorable tokens, and a one-shot query exits 1 on an error or a usage error (query 0.2.0). Collisions do not fail it; the CI recipe keeps a grep for them as an optional stricter step.
- **Export** was recorded wrongly: it writes the loaded document at one combination, with the file's stamps, and reads nothing back from Figma. The skill says so; no command was built (`toghen-figma/specs.md`, *Not in this design*).
- **`--library` with FigCraft** now says FigCraft's libraries are local files with no published keys (figma 6.3.1).
- **Typings:** `toghen:figma` says Toghen builds against `^1.142.0`. The stale Figma facts were corrected in `toghen-figma`'s docs; the skill already stated them as Figma documents them.
- **Kept:** the *Known defects* table is now *Known limits*, holding the two that remain (a first dry run cannot see what the run creates; `layout=parts` learned only inside a run).

## Ruled: the FigCraft skills split by layer (23 October 2026)

Three skills described FigCraft 0.10.0 and all three fired on the word: `artcraft:figcraft` (the `egildo/skills` marketplace), `toghen:figcraft` and Egildo's personal one. Each was updated on its own, so they would drift apart. Planned in [plan-2026-10-23-figcraft-split.md](.reference/plans/plan-2026-10-23-figcraft-split.md).

- **One owner per layer.** Ruled by Egildo:
  - `artcraft:figcraft` owns the app: driving it, its surfaces, fields and traps.
  - `toghen:figcraft` owns Toghen into FigCraft: `--figcraft`, `--figcraft-file`, the pinned file, the stamps and the `-toghen` divider, what is built and refused, a run's messages.
  - The personal skill owns one machine.

  Rejected: three skills each holding the app, which is what drifts.
- **What moved.** The app material of `toghen:figcraft` went to `artcraft:figcraft` 1.1.0: the field table, write-then-bind with the corner and side cases, what is reported and what is only kept, slots, `node.reparent` against `node.reorder`, library copies' prefixes, the headless session. `commands.md` and `gotchas.md` went with it. `toghen:figcraft` keeps about thirty lines of driving essentials, so a reader without artcraft can follow a run.
- **How `toghen` refers to artcraft.** By name, in the text. Rejected: a declared dependency in `plugin.json`, which across marketplaces needs `allowCrossMarketplaceDependenciesOn`, unmeasured here.
- **Pushing.** `egildo/skills` and the personal repository are committed locally and pushed on Egildo's word; this repository goes through a pull request as always.

**What the move found:**
- **`node.get` reads one level whatever `depth` it is given, but only as a command.** That covers a batch, `run_command` and `figcraft-cli run`. The MCP `get_node` tool honours `depth` (measured against `figcraft-cli` 0.10.0). The first `toghen:figcraft` said it of `node.get` in general. Toghen reads through the command in pinned batches, so the target is unaffected.
- **`toghen:pipeline` named `toghen:figcraft` "for FigCraft itself"**; it now names it for what a run does in FigCraft, and `artcraft:figcraft` for the app. The guide's row changed the same way.

## Updated: FigCraft libraries (23 October 2026)

The skills now teach FigCraft libraries as built (`.reference/plans/toghen-figma/plan-2026-10-23-figcraft-libraries.md`): `--library <file.figcraft>` with FigCraft, `lock` in FigCraft, `--use` in both targets, and preferred values by name; the old refusal of `--library` beside a FigCraft flag is gone. Pinned to figma 6.4.0, plugin 0.4.0.

## Re-checked: the round of 24 October 2026 (24 October 2026)

Toghen moved to lib 6.0.0, postcss 0.21.0 and figma 7.0.0 (`.reference/plans/toghen-lib/plan-2026-10-24-computed-values.md`, `.reference/plans/toghen-figma/plan-2026-10-24-issues.md`). The skills were checked again by the routine in [specs.md](specs.md): against `toghen-figma/reference.md`, `guide.md`, `component-files.md`, `toghen-lib/reference.md`, both plans' *What the build found*, and the command line itself. Its usage text was read, and `check`, `members`, `toghen-query check` and the CSS build were run on the `mini` example and on broken copies of it, in a scratch folder. No Figma or FigCraft run was made. Plugin 0.5.0; the skills pin figma 7.0.0, lib 6.0.0, postcss 0.21.0 and query 0.2.0.

**What was untrue, and is fixed:**

- **The first build is no longer two phases** (`pipeline`: *Dry run first*, *Known limits*, the ten mistakes; `example.md`, B and D; `commands.md`, *A CI job*). Component files run in dependency order, and a first dry run counts the sets a file earlier in the run would create as present, checking instances of them by name only.
- **The plan lines** (`messages.md`, `SKILL.md`): `Variable plan:` and `Style plan:` count skips by cause, list every cause but `unchanged` ten rows at a time, and say `…and N more; --verbose lists them`. A set's dry run says `n would update`, not `0 updated`. After execute, `skipped` counts skips only.
- **The bare-number message** (`messages.md`, `example.md`): on a `width` or `height` it no longer offers `#null`. The example's broken copy now prints what the command prints, the folded-part error included.
- **A library collection's mode** (`figcraft/toghen-target.md`, which listed it as not built): built for FigCraft, not yet run against a real FigCraft; refused in Figma with its sentence until measured.

**What was added:** what a token's value may hold (CSS Color 4, `color-mix()`, `calc()` and its kin, composites computed, what needs the element refused with a sentence), the `{{` escape and its one open case, the three new `check` refusals, `--verbose` and the cycle message, `modes` through `--use`, an artboard instance's size, a bound paint compared by its variable only, and an unchanged FigCraft run that writes nothing.

**Kept as it was:** the Figma skill's Figma facts, still pinned to 23 October 2026; only its Toghen lines moved to 7.0.0, with the library-mode refusal and the two sizing behaviours not measured in Figma.

**The plan moved.** The skills' plan of 23 October now lives at [`.reference/plans/toghen-skills/plan-2026-10-23-figcraft-split.md`](.reference/plans/plan-2026-10-23-figcraft-split.md), beside the other packages' plans, and every pointer to a plan names its new path.

**What the docs contradict, left for Toghen's own docs:** `toghen-figma/specs.md:900` (a colour's alpha on a paint) still says a hand-edited opacity on a bound paint is drift, where the ruling of 24 October and `reference.md` (*The receipt*, line 1230) say a bound paint is compared by its variable only. The command's usage text (`cli/main.ts:44`) says component files run first, then artboards, and does not say they run in dependency order.

## Moved: a repository of its own, numbered from 0.1.0 (25 October 2026)

**Status:** done.

**The change.** The package left the Toghen monorepo for its own repository, [`Toghen/skills`](https://codeberg.org/Toghen/skills) on Codeberg, in one first commit. Its history before the split is not carried over. Its version starts again at 0.1.0; the last version before the split was 0.5.0 (the plugin). Links that crossed into other packages now point at their repositories.

**Why.** Ruled by Egildo on 25 October 2026: one repository per package, and a [house](https://codeberg.org/Toghen/house) repository for what they share (the constitution, the speckit preset, the Biome config, the purity check). The plan is in house, `.reference/plans/workspace/plan-2026-10-25-tooling-codeberg.md`.

**With it.** Biome lints and formats the code, `pnpm check` runs every gate, and speckit with the house preset runs the rounds. The plugin is numbered 0.1.0, and every pin names the new numbers, with the old ones beside them. Paths in the skills name the repository (`figma/guide.md`) instead of the monorepo folder.

## Checked again: `@toghen/figma` 0.1.10 (27 October 2026)

**Status:** done. The plugin is 0.1.1.

**Why.** The skills pinned figma 0.1.0, and ten releases followed in three days, each from a consumer's headless FigCraft run (`figma/decisions.md`, 25 to 27 October). Two of them add flags a pipeline uses: `--skip-unchanged` and `--prune`.

**How it was checked.** Each change was reproduced headless against `figcraft-cli` 0.10.0 with synthetic files when it was built; the usage text of 0.1.10 was printed and compared with `commands.md`; the new messages were read from the source and the tests.

**What changed in the skills.**

- `pipeline/commands.md`: the two flags in the usage, the flags table and the exit codes (a `--prune` dry run that lists anything exits 1); a quick check script with `--skip-unchanged`, and `--prune` on the full one.
- `pipeline/messages.md`: the hug-and-fill refusal, the `has no source` lines and the dry run's closing line, the `unchanged, its fingerprint the same` line, an artboard's `would create · would update · would delete`, and what the end of a pruning run says.
- `pipeline/SKILL.md`: the pins; the end of a run; the hug-and-fill refusal among the check's; the two dry runs and what each proves; a set or artboard with no source among the breaking steps.
- `figcraft/SKILL.md` and `toghen-target.md`: the pins, large files, and a table of what each release changed, with the warning that before 0.1.10 a stray reported removed in FigCraft stayed in the file.
- `figma/`: the Toghen lines name 0.1.10; the hug-and-fill refusal and FigCraft's instance sizing, neither measured in Figma.

**Kept as it was:** the Figma and FigCraft facts, pinned to 23 October 2026 and FigCraft 0.10.0; lib, postcss and query, unchanged since 24 October.

## Corrected: no Biome and no `pnpm check` here (23 November 2026)

The entry of 25 October, *With it*, says Biome lints and formats the code and `pnpm check` runs every gate. Neither holds for this repository: it has no code and no `package.json`. Its gate is the purity check, `node scripts/check-purity.mjs`, which CI runs; `claude plugin validate` checks the marketplace and the plugin by hand.

## Checked again: figma 0.1.17, lib 0.2.0, postcss 0.2.0, query 0.1.1 (25 November 2026)

**Status:** done. The plugin is 0.1.2.

**Why.** The fixes of the review of 23 November 2026 (house, `.reference/plans/workspace/review-2026-11-23.md`) were released on 24 and 25 November: figma 0.1.17, lib 0.2.0, postcss 0.2.0 and query 0.1.1. FigCraft stays 0.18.1. The check of 23 November, at figma 0.1.16, left no entry here and no bump; its commit says what it changed.

**How it was checked.** By the routine in [specs.md](specs.md), everything read at its tag with `git show <tag>:<path>`: the decisions entries of 23 November 2026 in all four repositories, the usage text in `figma/cli/main.ts` and `query/src/main.ts`, the lines `figma/cli/*.ts` and `figma/main/engines/styleSyncEngine.ts` print, `figma/reference.md`, `postcss/reference.md` (*Messages*), `postcss/guide.md` and `query/guide.md`. No command was run, so step 2 of the routine is not done.

**What changed in the skills.**

- **The pins.** Every skill names figma 0.1.17; the pipeline also lib 0.2.0, postcss 0.2.0 and query 0.1.1, with the numbers before the split kept. Each *Checked* row adds this check and keeps the earlier ones.
- **Headless library mode is no longer a limit.** figma 0.1.17 finds a FigCraft tab by the index its opening answers, and knows a file by its `id`, so `--figcraft-file` with `--library` runs against `figcraft-cli` 0.18.1 (`figma/decisions.md`, *Library mode headless*; `cli/figcraft.ts`, `pinPath` and `savePinned`). The row in the pipeline's *Known limits* is gone. The sentences in `pipeline` and `figcraft` that said such a run fails now say it needs 0.1.17.
- **Two FigCraft lines mean something else.** `FigCraft did not open <path>.` still exists, but prints only when `doc.list` has no tab at the index FigCraft answered. `… it was not saved at <path>.` prints when the library's tab is gone, or holds another file, at its save.
- **Paths** are read from `process.cwd()`, not `INIT_CWD` (`cli/bin.mjs`). `commands.md` says where that is, and its `INIT_CWD` row is gone.
- **A missing folder** for `--figcraft-file`, or for a `--library` the run builds, stops the run before it starts, with its own sentence (`cli/run.ts`). Before, the save failed at the end.
- **A set's dry run** says `N would create · N would update · N would delete` (`cli/run.ts`), in `pipeline`, `messages.md` and `figcraft`.
- **New lines in `messages.md`:**
  - the headless waits, 60 s and 10 minutes, and a standard output that is not MCP (`cli/figcraft.ts`);
  - a plugin window another one replaced (`cli/bridge.ts`);
  - a literal `fontWeight` a text style cannot hold (`main/engines/styleSyncEngine.ts`), which `example.md` now expects too;
  - postcss's three new reports, which a build under `'throw'` can now fail on (`postcss/reference.md`, *Messages*).
- **`toghen-figma --help`** exits 0 (`cli/main.ts`).
- **`toghen-query`.** An `across` with a row the core threw for shows the core's error on that row and exits 1. Flags may follow the query (`query/guide.md`, *Three ways in*).
- **The Lightning CSS order rule**, unit D of house's `.reference/plans/workspace/plan-2026-11-23-lightningcss.md`: two bullets in `commands.md`, *The CSS build*, taken from `postcss/guide.md` (*When Lightning CSS runs after the plugin*). Toghen runs before Lightning CSS, and a Vite 8 build excludes `Features.LightDark`.
- `figcraft/toghen-target.md` gains a 0.1.17 row in *Since 0.1.0*.

**What the check found.**

- The skills said a usage error of `toghen-query` exits 1. At 0.1.0 it exited 2, since `main` rejected; 0.1.1 makes it 1, so the sentence is true now.
- `toghen-query check` still prints four sections. Lib 0.2.0's `sameCssName` is not among them.

**Kept as it was:** the Figma and FigCraft facts, and lib's value rules in the pipeline (*What a token's value may hold*), which the fixes of 23 November do not change.

## Measured: the skills against the released tools (25 November 2026)

**Status:** done. The plugin is 0.1.3.

**Why.** The check that made 0.1.2 read the sources at their tags and ran nothing, so step 2 of the routine in [specs.md](specs.md) was open. This entry closes it, for everything but Figma.

**How it was measured.** The worked example was rebuilt from `example.md` in a scratch folder. figma 0.1.17, query 0.1.1, postcss 0.2.0 and lib 0.2.0 were installed from npm. FigCraft ran headless only, against `figcraft-cli` 0.18.1, with `FIGCRAFT_NO_SYSTEM_FONTS=1`. Figma and the FigCraft app were not run.

**What held.**

- `toghen-figma --help` exits 0, and paths are read from the directory the command runs in.
- `check`, `members` and `toghen-query check` give what `example.md` expects, including the broken copy's three errors.
- `toghen-query`'s `across`, flags after the query, and every exit code in `commands.md`; `--session` and the prompt were not run.
- The CSS build matches the example.
- The dry run's counts, the styles warning, and the `fontWeight` warning for both `type/label` and `chip/font`.
- A second run plans nothing and saves the same bytes.
- A missing folder stops the run before it starts, for `--figcraft-file` and for `--library`.
- **Headless library mode works at figma 0.1.17**: `kit.figcraft` is published and saved, `app.figcraft` uses it and is saved, and a rerun changes neither.
- Lightning CSS run first turns `t(palette.orange.500)` into `t(palette.orange.5)`. Toghen then reports it not found, or reads `palette.orange.1` with no error where that token exists.

**What the skills said wrongly, now corrected.**

- `Saved <path>.` prints the path absolute.
- A `left:` line is not only a hand edit: every report note prints as `left:`, such as a key of a `tokens` group a layer has no field for.
- With `preserve: true`, each `@apply` stays in the output even in the right order. The sign of the wrong order is an `@apply` with nothing expanded before it.
- `toghen-query --tokens` takes one file. Each file needs its own `--tokens`.
- `toghen-query css` wants the collection first; without it the answer is wrong with no error.
- `example.md`: `chip/font` is built but bound by nothing, since the Caption binds `type/label`; the artboard's frame is `Page`; the header now says what ran on 25 November.
- `messages.md` gains the `pending: modes …` line.

**What the measurement found in the tools.** These are behaviours of figma and query, not of the skills. They are reported to those repositories rather than taught here:

- A FigCraft library's lock entry, inside the target file, holds the library's path absolute. Whether a run on another machine, where that folder does not exist, still finds the library by its id was not measured.
- A missing entry document's message repeats the path: `the entry document "<path>": "<path>" could not be read`.
- A dry run after a real run says `a run would restack "Chip", "Page"`, and the real run moves nothing.
- The library lines mix absolute paths (Published, Enabled, Saved) with relative ones (Building, Using).
- `toghen-query`'s usage text, `--tokens <file>…`, reads as several files after one flag.
- `toghen-query css surface.page` answers `--page` with no error.
- `toghen-query check` passes a reference to a token that does not exist, `{nope}`, and exits 0.

## Measured again: figma 0.1.18, lib 0.2.1, query 0.1.2 (26 November 2026)

**Status:** done. The plugin is 0.1.4.

**Why.** The fixes the measurement of 25 November 2026 asked for were released on 26 November: figma 0.1.18, lib 0.2.1 and query 0.1.2. The plan is house's `.reference/plans/workspace/plan-2026-11-25-measurement-fixes.md`, ruled "1b 2a 3a 4a 5a". postcss stays 0.2.0, FigCraft 0.18.1.

**How it was checked.** By the routine in [specs.md](specs.md). Read at each tag: the entries *Fixed and built: what the measurement of 25 November 2026 found* in figma, lib and query; `figma/reference.md` (*The command line*, *Headless*, *Libraries in FigCraft*, *The lock*); `lib/reference.md` (`check()`, `cssPropertyNameOf`, *load*); `query/guide.md` and `query/specs.md`; and the diffs of `figma/cli/` and `query/src/` since the last tags. Then the worked example was copied to a fresh scratch folder, and the four packages installed from npm; `npm ls` showed one lib, 0.2.1. FigCraft ran headless only, against `figcraft-cli` 0.18.1, with `FIGCRAFT_NO_SYSTEM_FONTS=1`. Figma and the FigCraft app were not run.

**What held.**

- `check`, `members`, the broken copy's three errors, and the CSS build, with no `[object Object]` and no `t(` left.
- The dry and real runs, twice. The second plans nothing and saves the same bytes.
- Library mode: `kit` twice, `app` twice, and `lock`. Each second run changes neither file.
- A missing folder stops the run before it starts, dry runs included, for `--figcraft-file` and for `--library`.
- `--tokens` twice reads both files. A second file after one `--tokens` is still `unknown command`, so that note stays.

**What changed in the skills, and the line that showed it.**

- **`Saved <path>.` is as typed again:** `Saved design/mini.figcraft.` The correction of 25 November is undone, in `pipeline`, `messages.md` and `example.md`.
- **Paths in messages.** `messages.md` states the rule once: a typed path prints as typed, and a path nobody typed prints as it is.
- **The lock holds the id and no path:** the entry read back `{"id":"…","by":"build"}`. A target whose lock figma 0.1.17 wrote kept its `path` until the first `--use` run, which dropped it. In `figcraft` and `toghen-target.md`.
- **A moved library**, with its old file gone: `Dry run: "app" has the library at /…/kits/kit.figcraft; a run would point it at lib2/kit.figcraft.` `lock --dry-run` says the same. The real run pointed it there and changed nothing else. In `pipeline`, `messages.md`, `figcraft` and `toghen-target.md`.
- **The restack.** A dry run after a real run has no `a run would restack` line, and a file 0.1.17 built has none either. The line that names the sets a run would move is read from figma's reference, not measured. In `messages.md`, `example.md` and `toghen-target.md`.
- **`toghen-query check`** prints `same-css-name:` and `unresolvable:`, and exits 1 on either. Measured: `--space-a-b: space.a.b, space.a-b`, `color.broken in default: {nope} (not-found)`, `shadow.card in default: {color.missing} (not-found)` and `loop.a in default: {loop.a} (circular)`. In `pipeline`, `commands.md`, `messages.md` and `example.md`.
- **`toghen-query css`** takes the path with or without the collection: `css surface.page` and `css mini.surface.page` both answer `--surface-page`. `css nope.nothing` and `css surface` exit 1 with lib's error. The correction of 25 November is undone, in `commands.md` and `messages.md`.
- **The usage** reads `--tokens <file> [--tokens <file> …]` (`commands.md`).
- **Read errors.** `components/nope.component.kdl cannot be read: ENOENT: no such file or directory`. `messages.md` gains rows for a missing or broken entry document, in figma and in query.
- The pins, dates and *Checked* rows in every skill. The figma skill's Toghen line names 0.1.18. `toghen-target.md` gains a 0.1.18 row.

**What the measurement found in the tools.** These are behaviours of figma and query, reported to those repositories rather than taught here as faults:

- figma's line for a missing entry still holds its path twice, as typed and then as lib's absolute location: `tokens/nope.resolver.json: the entry document "/…/tokens/nope.resolver.json" could not be read. ENOENT: no such file or directory`. Each copy follows the rule of question 2a; query's line holds it once.
- A dry run with nothing waiting says `Dry run: "app" has 0 updates from design/kit.figcraft waiting; a run would publish the library first, then accept them.` `lock --dry-run` prints the same line, though `lock` publishes nothing.
- A `--doc` that does not load prints the usage after the error, though the arguments were right. It exits 2, as at 0.1.1.
- Still as the plan noted: an unchanged run prints `Chip: 1 step · 0 created · 0 updated · 0 deleted`, and a first headless library run names its target `"Untitled"`.

## Measured again: figma 0.1.19, query 0.1.3 (26 November 2026)

**Status:** done. The plugin is 0.1.5.

**Why.** The five leftovers that *Measured again: figma 0.1.18, lib 0.2.1, query 0.1.2* found in the tools were fixed and released the same day: figma 0.1.19 and query 0.1.3. The plan is house's `.reference/plans/workspace/plan-2026-11-26-leftovers.md`, ruled "1a 2a". lib stays 0.2.1, postcss 0.2.0, FigCraft 0.18.1.

**How it was checked.** By the routine in [specs.md](specs.md). Read at each tag: figma's *Fixed and built: the leftovers of the measurement of 26 November 2026* and query's *Fixed: the usage after a document that does not load*, with the diffs of `figma/cli/` and `query/src/main.ts` since the last tags. Then the worked example was copied to a fresh scratch folder, with no FigCraft file in it, and the packages installed from npm; `npm ls` showed one lib, 0.2.1. FigCraft ran headless only, against `figcraft-cli` 0.18.1, with `FIGCRAFT_NO_SYSTEM_FONTS=1`. Figma and the FigCraft app were not run.

**What changed in the skills, and the line that showed it.**

- **A missing entry is named once**, in lib's line alone: `the entry document "/…/tokens/nope.resolver.json" could not be read. ENOENT: no such file or directory`, from `check` and from a `sync` dry run, exit 1. Any other load error still starts with the entry as typed. In `messages.md`.
- **query prints no usage after a document that does not load:** `error: the entry document "/…/tokens/nope.resolver.json" could not be read. ENOENT: …`, exit 2, and nothing after it. In `messages.md`.
- **A set's step count leaves out the re-layout:** a second run prints `Chip: 0 steps · 0 created · 0 updated · 0 deleted`, as the artboard's `Chip reference: 0 steps · …`. A first build still prints `Chip: 1 step · 3 created …`. In `messages.md`, `figcraft` and `toghen-target.md`.
- **`lock --dry-run`** says `Dry run: "app" has 0 updates from design/kit.figcraft waiting; a run would accept them, then write the lock.`, then `Dry run: the lock in the target was not written.` A library run's dry run keeps both of its lines. In `messages.md`.
- **A first headless run names its new file as later runs do:** its dry run said `Dry run: design/kit.figcraft is not enabled in "app"` and left `design/` empty, and its real run `Enabled design/kit.figcraft in "app", with no update to accept.` and `The lock in "app" holds "kit" …`. No line said `Untitled`. No skill had taught the old name. In `toghen-target.md`.
- The pins, dates and *Checked* rows in every skill. `toghen-target.md` gains a 0.1.19 row.

**What the measurement found in the tools.** Nothing new. Two notes stay in figma's own `decisions.md`, under *Noticed, not fixed*: the bridge test that flakes, and a list of token files with one missing, whose line still holds paths twice.

## Measured again: figma 0.1.20, lib 0.2.2 (26 November 2026)

**Status:** done. The plugin is 0.1.6.

**Why.** The last note of *Measured again: figma 0.1.19, query 0.1.3*, a list of token files with one missing, was fixed and released the same day on Egildo's "Fix the token-file list too": lib 0.2.2 and figma 0.1.20. query stays 0.1.3 and takes lib 0.2.2 by its range. postcss stays 0.2.0, FigCraft 0.18.1.

**How it was checked.** By the routine in [specs.md](specs.md). Read at each tag: the entries *Fixed: a file of a list of token files named once* in lib's and figma's `decisions.md`, and the diffs of `lib/src/resolver/load.ts` and `figma/cli/run.ts`. Then the packages were installed from npm into a fresh scratch folder; `npm ls` showed one lib, 0.2.2. FigCraft ran headless only, a `sync --dry-run --figcraft-file`, which wrote nothing. Figma and the FigCraft app were not run.

**What changed in the skills, and the line that showed it.**

- **A file of a list of token files that does not load is named once**, in lib's line alone: `the entry's token file "/…/tokens/nope.tokens.json" could not be read. ENOENT: no such file or directory`, from figma's `check` and a `sync` dry run, exit 1, and `… is not JSON. …` for one that is not JSON. query's `--tokens` prints the same after `error: `, exit 2. 0.1.19 named the file three times and cited `tokens.resolver.json`, lib's wrapper, which is on no disk. In `messages.md` and `toghen-target.md`.
- The pins, dates and *Checked* rows in every skill. `toghen-target.md` gains a 0.1.20 row.

**What the measurement found in the tools.** Nothing new. lib's own `decisions.md` notes three messages left as they are: a listed resolver document and a listed file that holds no group still cite the wrapper, and a mapped reference names its location twice.

## Measured again: figma 0.1.21, postcss 0.2.1, FigCraft 0.20.0 (20 December 2026)

**Status:** done. The plugin is 0.1.7.

**Why.** Four issues, three on figma and one on postcss, were fixed and released the same day as figma 0.1.21 and postcss 0.2.1. figma now needs `figcraft-cli` 0.19.0, so the FigCraft pin moves from 0.18.1 to 0.20.0, the version installed. lib stays 0.2.2, query 0.1.3.

**How it was checked.** By the routine in [specs.md](specs.md). Read at each tag: figma's *Fixed and ruled: six faults of a FigCraft run* and postcss's *Fixed: a member read through a reference skipped the token it names*. For FigCraft: the release notes since 0.18.1, the changes of `docs/mcp.md`, `docs/cli.md` and `docs/control-protocol.md`, searched for what a Toghen run meets and not read whole, and the command list, kept as `.reference/skills-research/figcraft-commands-0.20.0.txt`. Then the worked example was written out from `example.md` into a fresh scratch folder, and the packages installed from npm; `npm ls` showed one lib, 0.2.2. FigCraft ran headless only, against `figcraft-cli` 0.20.0, with `FIGCRAFT_NO_SYSTEM_FONTS=1` unless said. Two older CLIs were stand-ins that answer as such a CLI would. Figma and the FigCraft app were not run. FigCraft 0.21.0, of 16 December, was not read.

**What changed in the skills, and the line that showed it.**

- **A headless run starts again, with no wrapper:** `Writing into design/mini.figcraft headless, with figcraft-cli 0.20.0.`, and a second run saved the same bytes. A library in another folder was built, published, locked and used. In `pipeline`, `commands.md`, `figcraft` and `toghen-target.md`.
- **The CLI's refusals:** `<cli> is 0.18.1: a headless run needs figcraft-cli 0.19.0 or later.` and `<cli> takes no --headless: …`, exit 1. A wrapper that adds the flags itself: `<cli> mcp ended (exit 2): error: the argument '--headless' cannot be used multiple times`. In `messages.md`.
- **A weight takes its face.** With FigCraft's own fonts, Inter lists Regular, Italic, SemiBold and Bold: 500 gave `"mini.type.label.fontWeight" is 500, and "Inter" has no face of that weight listed, so the style is "Regular".`, and `semi-bold` planned `update mini.type.label: fontName` with no warning. With the machine's Inter, 500 gave no warning. In `example.md`, `messages.md`, `figcraft` and `toghen-target.md`.
- **A style that follows its variable is not drift.** A size went from 14 to 12 and the token moved to a new one: `update mini.type.label: fontSize, fontSize binding`, no `drifted:` line, and the run after it skipped both styles. In `pipeline` and `messages.md`. That an older effect style reads as drift once more is read from figma's decisions, not measured.
- **A typography whose weight is a reference is no longer written on every run.** The line that called it known is gone from `pipeline`.
- **`mcp` without `--headless`** may go to the open app, and `--attach` is deprecated. Read in FigCraft's `docs/mcp.md`. In `figcraft`.
- postcss: under `references: 'var'`, `--chip-font-letter-spacing: var(--type-label-letter-spacing)`. No skill had taught the old reading.
- The pins, dates and *Checked* rows in every skill. `toghen-target.md` gains a 0.1.21 row.

**What the measurement found in the tools.**

- **FigCraft 0.20.0 binds a text style's weight.** `style.bind` with `fontWeight` answered `ok`, and the style then read `Semi Bold` with its `wght` axis at 600. 0.18.1's command list has no such field. figma's `specs.md`, `reference.md` and decisions of 0.1.21 still say FigCraft binds none, and figma asks for none. The styles come out right and are written once; only a weight changed in the app does not reach them.
- A `variables` run with no `--library`, into a file that already uses a library of the same collections, plans `21 creates`, then fails on ``a collection named `mini` already exists`` and saves nothing. The dry run does not foresee it. Not traced, nor tried on an earlier version.

## Measured again: figma 0.1.22 (20 December 2026)

**Status:** done. The plugin is 0.1.8.

**Why.** The two findings of the entry before this, a weight FigCraft can bind and a collection name a library has taken, were fixed in figma the same day. FigCraft stays at 0.20.0, lib at 0.2.2, postcss at 0.2.1.

**How it was checked.** figma's *Fixed: a font weight bound in FigCraft, and a collection name a library has taken*, read at the tag. Then a small synthetic document, not the worked example, with the package from npm, headless against `figcraft-cli` 0.20.0 and its own fonts. Figma and the FigCraft app were not run.

**What changed in the skills, and the line that showed it.**

- **A weight that refers to a token is bound.** A second run planned nothing, and after 600 became 700 the plan was `restamp mini.heading`. With 500, which Inter lacks there, `update mini.heading: fontName, fontWeight binding`, unbound. In `pipeline`, `figcraft` and `toghen-target.md`.
- **`variables` without `--library`, into a file that uses the library of the same tokens, stops in the dry run:** `This file uses a library that has a collection named "mini", …`, exit 1. In `pipeline`, `messages.md` and `toghen-target.md`.
- The pins and *Checked* rows. `example.md` was not run again and keeps its date: its weights are not affected, and its plan is as it was at 0.1.21.

**Closes:** both findings of the entry before this.

## Measured again: figma 0.2.1, lib, postcss and query 0.3, FigCraft 0.21.0 (24 December 2026)

**Status:** done. The plugin is 0.2.0.

**Why.** The review of December 2026 ended in figma 0.2.0 and in lib, postcss and query 0.3.0. figma 0.2.1 and query 0.3.1 followed the same day, and some of what they fix was found by this measurement. FigCraft moves from 0.20.0 to 0.21.0, and the figma skill to Plugin API Update 143, typings 1.143.0 and the REST changelog of 22 October. This entry covers all three skills.

**How it was checked.** By the routine in [specs.md](specs.md), in three passes, with the packages from npm.

- **The first pass** was at figma 0.2.0 and query 0.3.0, on synthetic files: the worked example whole; `messages.md` row by row, each message printed again from its input; the syncs, libraries, hand edits and sizes of the FigCraft skill. FigCraft's docs were read at the tag `v0.21.0`, and its command list is kept as `.reference/skills-research/figcraft-commands-0.21.0.txt`: 809 commands, none of 0.20.0's 716 gone. Figma's pages were read on 23 December.
- **A fresh reader,** an agent with only the skills, built a second synthetic system: three token files, two modifiers, two components, one with a slot, and one artboard. It took it through the checks, the CSS build, hand edits, breaking changes, a library, `--skip-unchanged` and `--prune`. The ordinary path held as written.
- **The last pass** was at figma 0.2.1 and query 0.3.1. The decisions entries of 24 December were read at the tags, and each change was run beside 0.2.0 or 0.3.0 on the same files. The worked example was written out from `example.md` into a fresh folder and run whole again.
- **A check of that work,** by another agent with the same packages, in a folder of its own: every row that the two patches changed, and more than forty others, word for word; then a third synthetic system, with two modifiers, a computed colour, an instance that follows a property and a library, taken from the first check through a modifier removed and hand edits. What it corrected is in the bullets below.

FigCraft ran headless, against `figcraft-cli` 0.21.0 and 0.20.0, but for the fresh reader's pass, on 0.21.0 alone, and most of the check's. Both gave the same results except where a skill names one. **Not run:** Figma; and the FigCraft app with 0.2.1. The one live run was made on 23 December, with the build that became 0.2.0.

**What changed in the skills, and the line that showed it.**

- **Toghen runs live against FigCraft 0.19.0 and later.** The skills had said it cannot. The run finds the control token by itself. In `pipeline`, `messages.md`, `figcraft` and `toghen-target.md`.
- **A computed value over a token a context changes** has one mode in Figma and FigCraft, with the default's value. The fresh reader found that nothing said so; 0.2.1 warns: `"Kit.bg.mixed" is computed from "Kit.bg.base", which has another value in theme=night. …`. The limit stays in *Known limits*, with what the warning advises. In a file already built the advice is a breaking step, `"bg/mixed" moves from "Kit" to "theme"`.
- **A modifier removed, or the last part of an axis,** leaves its collection. Found: every later run stopped as `is ambiguous`, `--allow-breaking` or not. Fixed in 0.2.1: `Card: 1 step · 0 created · 1 updated · 0 deleted`, then `0 steps`. That a person must delete the collection first is gone from the skills; they may, once nothing uses it.
- **A colour whose alpha figma 0.1.22 or earlier painted twice** in FigCraft. Found: 0.2.0 neither reported it nor corrected it. Fixed in 0.2.1: the opacity beside the colour is gone after one run. The `fill.set` workaround is gone from the skills. An opacity set there by hand is drift in FigCraft now, `"fills" was changed in Figma since Toghen wrote it`.
- **The styles of a variable changed by hand** were written on every run, to no effect. Fixed in 0.2.1: `Style plan: 0 creates · 0 updates · 2 skips (2 unchanged)`.
- **An instance that takes its component from a property** kept a component that was deleted and built again. Fixed in 0.2.1: `Wired: 2 steps · 0 created · 1 updated · 0 deleted`, then `0 steps`, with the variant the file gives it.
- **`check` refuses every token the sync cannot write,** with the plan's reason: `token {size.half} is skipped by the sync: "c.size.half" cannot be written in c / default: Cannot convert value "50%" to number.` The first pass had told the reader to look in the plan for it.
- **What a run that stops says.** A missing `--use` file is refused at the start, a dry run too: `--use lib/kit.figcraft: there is no file …; nothing was written`. A library the lock does not hold is named after the names not found; the fresh reader had met them alone. A headless run stopped after `Writing into …`, by a document that does not load or a `--use` library that does not open among others, ends with `… was not saved: the run did not complete.`; one kind does not, below.
- **`toghen-query` refuses words that name nothing:** `Axis 'state' at 'chip' has no value 'nope'. Values: hover, pressed.` from `applies`, which had dropped them; `No token has the custom property 'surface.page'. …` from `css`; and a wrong mode in every form.
- **Wrong before 0.2.0 too, and corrected.** A token that holds a value lib refuses stops the load; only one that comes to it through a reference is a skip. Three rows said `skipped:` where a `warning:` is printed, and the drifted rows were said to be, ten at most: they read `drifted: <path> — …`, and all are listed. `check` does not refuse files that name each other in a cycle; only a run does. A breaking step in a component file holds back that file's set, not the run. A dry run with `--prune` that lists anything exits 1. pnpm hands a `--` on to the command. A width written on an instance stays through a variant switch in FigCraft, and a library the run does not name may lie outside its folders.
- **Added.** What lib 0.3.0 and the check refuse, a token that moves to another collection, `pending:` for a set an earlier file changes, the late `@toghen mixins`, a modifier with one context, styles without modes, scopes, a property wired to no layer, what an unchanged source still plans in FigCraft, its UI kit, the timings of a large file, which Node, and where Toghen's documents are.
- **`toghen:figma`.** Update 143 clears one binding of an effect or a grid by itself; Update 142's 3D transforms are not written by Toghen. A composed colour's opacity is a percentage, documented. The REST limits have their Enterprise column, and the MCP limits tell a Dev seat from a Full one.
- **Removed.** The caveats on figma before 0.1.21, the refusal of a field that no component file can hold, and the history in the *Checked* rows and the headers of `pipeline`, `commands.md`, `messages.md`, `example.md` and `figcraft`: it is in the entries above, and in the log for the check of 23 November.
- The pins and dates in every skill. `toghen-target.md` gains a 0.2.0 and a 0.2.1 row. `scripts/check-purity.mjs` and the workflow are house's stronger ones.

**What the measurement found in the tools, and 0.2.1 leaves.**

- **A changed `--collection` is explained wrongly.** `sync … --collection Other` on a file built as `Kit` stops as `is ambiguous`, rightly, but the line says that the variable in `Other` "was written by an earlier sync", where this run wrote it. The warning says of `Kit`, the base collection, that a modifier or a part axis of that name is gone. 0.2.0 says the first too, and a modifier in the second.
- **`lock --dry-run` passes on a library file that does not exist:** `Dry run: lib/none.figcraft is not enabled in "app"; a run would enable it.`, exit 0. The real run stops with `step 0: …: No such file or directory (os error 2)`. `--use` had the same fault, and 0.2.1 fixed it there alone.
- **An artboard's instance keeps a property's old default in FigCraft,** and the run says `0 steps`. FigCraft gives an instance its values when it is made: `component.editProperty` by hand leaves it too. Now in `toghen-target.md`, with the way out: give the value on the instance.
- Read in figma's decisions, and run: an instance that follows a property and is swapped by hand in one member of a set is not seen; nor is one that 0.2.0 left on the old component after a new default. Both say `0 steps`, with `--overwrite-drift` too. Now in `toghen-target.md`, with the way out: delete the instance, and the next run makes it again.
- **A `--library` file that does not open stops a headless run with no word of the save.** After `Writing into design/app.figcraft headless, …` comes `not a valid FigCraft file: …` alone, exit 1, a dry run and 0.2.0 the same. So for a `--library` that is the target itself. figma's decisions say that every headless run that stops says that the file was not saved, a library that does not open included.

## Measured again: figma 0.3.0, lib, postcss and query 0.4.0 (24 December 2026)

**Status:** done on the builds of these versions, before their release. The version of the plugin is moved at the release.

**Why.** The maintainer ruled on what the review of December 2026 left open, and the packages now do what he ruled. The skills teach it as it is after the review of that work. FigCraft stays at 0.21.0 and Figma's pins do not move. The skills say nothing of gosfuig, so its changes touch no line here.

**How it was checked.** On the integration builds, not from npm, with synthetic files, headless against `figcraft-cli` 0.21.0 and 0.20.0. The worked example was written out of `example.md` and `commands.md` and run whole, its library scripts too, twice on each: every command exits 0, and the second run saves the same bytes. Each change below was run from the input that shows it, twice; where it writes, the second run planned nothing. A file built by figma 0.2.1 was taken to 0.3.0.

**Not run:** Figma, and the FigCraft app. What the skills say of a `TIMING`, an `EASING` and a `COLOR_OPACITY` in Figma, of `maxLines` refused there, of the plugin's screen at ten modes, and of a live run's lock entry is read in figma's documents and code. The rows that these versions did not change were not run again. The packages from npm are to be run once they are out.

**What a reader must now know,** and where a skill says it:

- **A file built before needs one run with `--allow-breaking`** (ruling 38) where a token is computed over what one modifier changes: `breaking: "bg/mixed" moves from "Kit" to "theme"; the old variable is removed.` Without the flag the run stops, `design/kit.figcraft was not saved`. With it, the component's fields follow and the next run plans nothing. In a library, the file that uses it bound the new variable after its next `--use` run.
- **A FigCraft file that holds an easing cannot be opened by 0.20.0** (ruling 20): ``not a valid FigCraft file: unknown variant `easing`, …``, exit 1. The way back was run: the token taken out, one run on 0.21.0 with `--prune --allow-breaking`, and 0.20.0 opens the file.
- **`--prune` on variables and styles** (17), what it lists, what it never lists, and that `variables` takes it.
- **Hand edits:** a style's name and a set's description are the file's (36, 18); a change that does not fit a layout changed by hand stops the build (33); ten modes (15); two documents in one file (16).
- **What `check` refuses more** (31, 32), and what it passes though FigCraft never settles.
- **A slot's limits in FigCraft 0.21.0** (21). No dry run foresees an artboard that overfills a slot. The first run on an older set writes the limits and still says `0 steps`.
- **Tokens:** no dot in a name, `$extends`, `$root`, `$ref`, a `$value` replaced whole, `uncomputable:` in `toghen-query check`, names with spaces in double quotes.
- **CSS:** the messages on a part that gives a composite whole and on two modifiers that set one property, and the comment a mixin leaves.

**What the measurement corrected on the way.** A changed document `name` leaves a second base collection, but does not stop a build as `is ambiguous`: only a changed `--collection` does.

**Closes,** of the entry before this, *What the measurement found in the tools*: the wrong line on a changed `--collection`, `lock --dry-run` on a file that does not exist, a `--library` that does not open and says nothing of the save, and a property's old default on an instance, but for the instances in a file that uses a library and those left behind by 0.2.1. An instance swapped by hand in one member of a set stays unseen.

## Reviewed: the skills at figma 0.3.0 (24 December 2026)

**Status:** done, by a second reader, on the same builds and with synthetic files of its own, headless against `figcraft-cli` 0.21.0 and 0.20.0. Figma and the FigCraft app were not run.

**What the entry before this says wrongly.** It says that a changed document `name` does not stop a build as `is ambiguous`. It does, wherever a component or artboard file names a token of the base collection: `token {space.lg} (line 3) is ambiguous, it matches Kit 2.0: "space/lg"; Kit 3.0: "space/lg"; …`, exit 1, nothing saved, on every run. A file whose tokens all live in modifiers' collections is not stopped. The way out was run: `--collection "Kit 2.0"` takes the variables over in place, and the second run plans nothing. So was the other: the old collection deleted by hand, one run binds the fields again. The skills now say both. figma's own line names no way out for this case, only for a changed `--collection`.

**Corrected in the skills too:**

- A renamed variable gets its name back with no `warning:`, only `· 1 renames` in the count, with `--verbose` too. A style and a set's description do get one.
- A layer moved out of a full slot is taken by FigCraft 0.21.0. What stops the run is the same run putting another in, or a frame round the only layer.
- A layout changed by hand stops the build for a field the file adds. A new value for a field it already gave is kept as drift, and the run goes on.
- postcss's warning under `references: 'var'` (`with a value that is not the one of the two together`) comes for a plain token, not for a text style alone, and names `bind: 'chain'`.
- Said nowhere before: in CSS a text style with no letter spacing writes `normal` over the one at rest.

**Added before the release, 24 December 2026.** figma 0.3.0 gained a last fix after the skills were measured: a component that extends another keeps its parts' values in every context, an inherited style is bound to its variables, and a renamed document's message names `--collection`. `messages.md` has the changed line and two new warnings, taken from figma's code and tests; they were not run again through the skills.

## Measured again: figma 0.3.1, lib, postcss and query 0.4.1 (25 December 2026)

On the builds before their release, with synthetic files, headless.

**The pipeline skill.** The worked example was written out from the skill and run: the checks, the CSS build, the FigCraft runs twice each, a library and a file that uses it, on figcraft-cli 0.21.0; the runs into one file on 0.20.0 too, with the same output. The new messages were run, but for the refusal of a field FigCraft does not build and the second wording of the dropped `layoutMode`, which were read.

**The figcraft skill.** Against figcraft-cli 0.21.0 and 0.20.0: the refusals by name, and what is planned again on every run. Against 0.21.0 alone: a slot's two limits, a dropped `layoutMode`, a library and a `--use` run, and files built by the tagged code of figma 0.1.22, 0.2.1 and 0.3.0.

- A refusal leaves out one file and the run goes on, where the skill said that the run stops.
- A sync of a library's tokens into a file that only has the library enabled goes through and makes a second set; the next `--use` run stops at each name.
- A literal size outside a limit that is a token is written on every run; a token size outside a literal limit settles.

**What moved.** The rules stand at the top of the pipeline skill, since only the beginning of a skill comes back after a conversation is compacted; `values.md`, `libraries.md` and `assets.md` hold what only some runs need. The table *Since 0.1.0* of `figcraft/toghen-target.md` is cut: its facts are in figma's decisions.md, and what an older file still shows is in *A file an older Toghen built*.

**`--fresh`.** FigCraft's docs at v0.21.0 name it, and the app's usage line does not. The app's code tests for it beside `--control`, seen in the binary; no app was started.

**Not run:** Figma, the FigCraft app, and the packages from npm.

## Ruled: only the commands that read run without asking (25 December 2026)

**Status:** built, not released. Answer 9a of house's `.reference/plans/workspace/plan-2026-12-25-questions.md`.

**What was wrong.** The three skills had a bare `Bash` in `allowed-tools`, so an agent could run any shell command without asking, `--allow-breaking` and `--overwrite-drift` included.

**Now** `toghen:pipeline` allows `Bash(pnpm toghen-query *)`, `Bash(pnpm toghen-figma check *)` and `Bash(pnpm toghen-figma members *)`; `toghen:figcraft` the second alone; `toghen:figma` no shell command. `Read`, `Grep`, `Glob` and `WebFetch` stay where they were.

**Why these three.** Read in the code of figma and query: none has a flag that writes a file or reaches a target, and `UPDATE_SESSIONS` is read by query's tests, not by its command. pnpm hands every word after the command's name on to it, `-C`, `--config.…` and `--` included (run on pnpm 10.17.1).

**What a wildcard lets through.** Claude Code's documentation (code.claude.com, *Configure permissions* and *Skills*, read on 25 December 2026), and a run of version 2.1.355 in Manual mode with fake commands and a skill with the pipeline skill's list:

| After an allowed command | The documentation | The run |
|---|---|---|
| `&& touch f`, `\| tee f` | each command of a compound one must be allowed by itself | asked |
| `> f` | the rule allows the command, not the target, which is checked by itself | asked, for a file inside the working folder too |
| `"$(touch f)"` | not said for a rule that allows | asked |
| `UPDATE_SESSIONS=1` before it | only variables known to be safe are passed over | asked |
| `2>&1 \| head` | file descriptors and the built-in reading commands need no yes | ran |

In a mode that accepts edits, a `>` inside the working folder may pass without a question: that is the person's choice of mode, and was not run.

**Left out, so they ask:**

- **Every dry run.** A wildcard cannot tell `--dry-run` from a run without it, and `*` takes in the two flags of the person.
- **`npx toghen-query` and `npx toghen-figma`.** Where the package is not installed, npx looks on npm for a package of the command's own name, and Toghen's are `@toghen/query` and `@toghen/figma`.
- **The package.json scripts.** What `pnpm tokens:check` runs is the repository's to say.
- **`figcraft-cli`.** It writes files, and its code was not read.

**The limits.** The permission lasts for the turn that loads the skill. A person's own settings can allow more, and a rule is no wall around a program. An unattended run has nobody to answer, so what is not allowed is denied: `commands.md`, *A CI job*, says to give it rules of its own.

## The skills follow the answers of 25 December 2026 (25 December 2026)

The rest of the answers, as the skills now say them, not released: a dry run that exits as the real run would, `lock --dry-run` too; the stop of a sync beside an enabled library; what `check` refuses more, blueprints and the names of a conventions file; a literal size outside a limit that is a token, refused in FigCraft; two new warnings of postcss and a wider one; query's `not-looked-at` and `read from`; the mode in lib's messages. The worked example and most of the messages were run on the branches, headless on `figcraft-cli` 0.20.0 alone; the warning for a library that cannot be read, the conventions file, `has no value in` and `takes lengths` were read in the code. Answer 2a is not built, so only `--prune` tells of a set left over.

## Reviewed: the permissions and the exit codes (25 December 2026)

By a second reader, on the same branches and Claude Code 2.1.355, not released.

- **No way round the three wildcards was found.** Asked, in Manual mode with fake commands: a second command after `&`, `||`, `;` or a new line, a subshell, backticks, `<(…)` and `>(…)`, `&>`, `>|`, `2> f`, and `| xargs touch`. Ran: a glob of component files, and a query in quotes.
- **`Bash(pnpm toghen-figma --help)` is allowed too,** whole and with no `*`. The pipeline skill tells the agent to read it, and it would have asked. It prints the usage and nothing else.
- **A dry run with `--prune` is not the real run's exit code.** With `--allow-breaking` it exits 1 for what it lists, and the real run removes it and exits 0 (run headless on `figcraft-cli` 0.20.0). The pipeline skill said it in some places and not in others; they now agree.
- **One limit more, read and not run.** A pnpm whose `verifyDepsBeforeRun` is `install`, the default in its current documentation (pnpm.io), runs an install before a command where `node_modules` is out of date. So an allowed command can write there; pnpm 10.17.1 did not in these runs.

## Every run says what no file of it declares (25 December 2026)

figma's answer 2a is built, not released, and replaces the last sentence of *The skills follow the answers of 25 December 2026*. A `components` or `sync` run without `--prune` prints one note for the sets and artboards no file of it declares. The pipeline skill, `commands.md` and `messages.md` say so, with the message as the command prints it, and that a run on some of the files names the others' too. The words *no word about the old one*, of a renamed component, are gone.

Two things were true before and not said: `--prune` in a library removes sets too, and in a file built from two token documents it lists the other's sets, since a set does not say its document.

Run on the branch, headless on `figcraft-cli` 0.20.0, and all but the two documents on 0.21.0. Figma and the running app were not used.

**Found in review.** In FigCraft a dry run with `--skip-unchanged` missed a set a person had put in a frame of their own. figma now reads such a frame; a set put inside an artboard is still missed, and `commands.md` says so. Run headless on 0.20.0 and 0.21.0, the set inside an artboard on 0.21.0 alone.

## Released: the plugin is 0.3.2 (25 December 2026)

It documents figma and ui 0.3.2, and lib, postcss and query 0.4.2. The entries of 25 December 2026 above that no earlier release holds are in this version.

## The skills follow the answers of 26 December 2026 (26 December 2026)

The texts that lib and postcss 0.4.3 and figma 0.3.3 made false were found by a reader who had built none of it, checked against the code, and replaced: 43 places in six files. A set now names the token document it was built from, a real removal with token files needs `--name`, a value the target cannot bind takes the modes the file pins, and postcss has four messages that were missing here.

Some of it was run headless, and the rest was read in the code. Figma itself and the running FigCraft app were not run.

## Released: the plugin is 0.3.3 (26 December 2026)

It documents figma 0.3.3, ui 0.3.2, lib and postcss 0.4.3, and query 0.4.2. The entry of 26 December 2026 above is in this version.

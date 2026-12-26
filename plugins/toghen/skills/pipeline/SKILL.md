---
name: pipeline
description: Use when design tokens (DTCG files, a resolver document) and component or artboard files (.component.kdl, .artboard.kdl) must become CSS, Figma variables, styles and component sets, or a FigCraft file, with toghen-figma, toghen-query or @toghen/postcss; when one of their messages, a failed check, or a drift or breaking line must be understood; or when writing the npm scripts and the CI job for it. Covers the order of a run, dry runs, pairing with the Figma plugin, headless FigCraft runs, libraries, and what only a person may decide. Load this first; then toghen:figcraft for what a run leaves in a FigCraft file, toghen:figma for what Figma allows.
license: MIT
compatibility: "Documents Toghen @toghen/figma 0.3.3 (lib and postcss 0.4.3, query 0.4.2) and FigCraft 0.21.0, checked 26 December 2026"
metadata:
  documents: "toghen"
  version: "0.3.3"
  checked: "2026-12-25"
allowed-tools: Bash(pnpm toghen-query *) Bash(pnpm toghen-figma check *) Bash(pnpm toghen-figma members *) Bash(pnpm toghen-figma --help) Read Grep Glob
---

# Toghen pipeline: from a repository to CSS, Figma and FigCraft

## Pinned

| What | Version | Source |
|---|---|---|
| `@toghen/figma` (the `toghen-figma` command and the Figma plugin) | 0.3.3 | `figma/package.json`; npm |
| `@toghen/lib` and `@toghen/postcss`; `@toghen/query` (`toghen-query`) | 0.4.3; 0.4.2 | each package's `package.json`; npm |
| FigCraft app and `figcraft-cli` | 0.21.0, measured on 0.20.0 too, which **cannot open a file that holds an easing** (*FigCraft, headless*, below). A headless run needs `figcraft-cli` 0.19.0 or later | FigCraft's `docs/` at tag `v0.21.0`; `figma/decisions.md` |
| Figma | the desktop app only; the browser app is not measured | `figma/decisions.md` (*Open questions › The command line*) |
| Checked | 25 December 2026, headless, on builds before the release: the whole on 0.3.1, what 0.3.2 changed by itself, and on 26 December what 0.3.3 changed, in part by reading the code. Figma and the FigCraft app were not run | the skills repository's [decisions.md](https://codeberg.org/Toghen/skills/src/branch/main/decisions.md) |

If the installed Toghen is newer, read `pnpm toghen-figma --help` and the guide before trusting a flag here.

Detail, read when its case comes up:

- [messages.md](messages.md), when a line of a run is not clear: search it for the fixed words of the line; do not read it whole.
- [commands.md](commands.md), for a command's flags, an exit code, an environment variable, the CSS build, the npm scripts or the CI job.
- [values.md](values.md), when a token's value is refused or skipped, and before writing `calc()`, `color-mix()`, a duration or an easing.
- [libraries.md](libraries.md), before any run with `--library`, `--use` or `lock`.
- [assets.md](assets.md), when fonts, icons or images are asked for or missing.
- [example.md](example.md), for a small synthetic system, `mini`, from files to CSS, Figma and FigCraft, and what its clean run prints.

The other skills of this Claude Code plugin: `toghen:figma` for Figma itself, `toghen:figcraft` for what a run does in FigCraft. FigCraft itself, the app, is `artcraft:figcraft`'s, in another marketplace (`egildo/skills`).

In this file: [Rules for every run](#rules-for-every-run) · [What the pipeline is](#what-the-pipeline-is) · [Set up once](#set-up-once) · [The order, and why](#the-order-and-why) · [The ways in](#the-ways-in) · [Dry run first](#dry-run-first) · [Pairing without blocking](#pairing-without-blocking) · [Drift](#drift-overwrite-drift-allow-breaking) · [Exit codes](#exit-codes-and-how-to-read-them) · [What needs a person](#what-needs-a-person) · [Known limits](#known-limits-and-what-to-do-today)

---

## Rules for every run

- **Every write run has a dry run before it,** with the same arguments plus `--dry-run`. There is no rollback.
- **`--allow-breaking` and `--overwrite-drift` are the person's decision, never the agent's.** The first takes steps that break instances or delete variables, the second throws away hand edits.
- **Every command that can write asks the person first, unless their settings allow it, and that is meant.** Only `pnpm toghen-query` and `pnpm toghen-figma check`, `members` and `--help` run unasked, in the turn that loads this skill: a dry run, an `npx` form and a `>` into a file ask too. A CI job or an unattended agent needs a permission of its own ([commands.md](commands.md), *A CI job*).

The ten mistakes an agent makes most:

1. **Blocking on pairing.** A Figma run waits for a person with no time limit. Run Figma commands in the background and hand the code over. After the first pairing, runs reconnect by themselves.
2. **Splitting the run.** `variables` then `components` with a `layout=parts` file ends in `names no variable`, and `components` on `tokens=` files without `--resolver` is refused by the check. Use `sync`.
3. **Trusting a first dry run past its names.** It checks instances of a set the same run would create by name only, and it never imports a key. Read the real run's report too.
4. **Adding `--allow-breaking` or `--overwrite-drift` to get a green run.** They break instances or throw away edits. Ask the person.
5. **Writing to Figma another way.** No `use_figma` scripts, no REST, no set made by hand under a component file's name, no edited stamps, no rebuilt set. Toghen adopts nothing by name. A rebuilt set gets a new key and breaks every instance.
6. **Changing `--collection` between runs, or dropping it once.** A second base collection duplicates every base token. Later builds stop on `is ambiguous`. A changed document `name` does the same: give the old name with `--collection` (*Known limits*).
7. **Expecting Toghen to make pages, files, fonts, icons or images.** `--page` must exist. Fonts must be installed or listed. Icons must already be components ([assets.md](assets.md)).
8. **Writing component files loosely.** A bare number or colour is refused: write a token, or `(literal)8` with a comment saying why. These are refused too:
   - a field beside `textStyle` that the style also sets;
   - `tokens=` on an `INSTANCE`;
   - `(property)` inside `set`;
   - the collection name in a token reference;
   - a folded part's name (`{chip.hover.backgroundColor}`): name the token it folds into, and let the member pin the mode;
   - `#null` on a `width` or `height`;
   - a `width` or `height`, bound or `(literal)`, beside `HUG`, `FILL` or a text's `textAutoResize` on that axis;
   - a frame that hugs an axis every child in its flow fills: give the frame a fixed size, or a child a size of its own;
   - `FILL` in a parent with no layout or on an `ABSOLUTE` layer, or `HUG`, a gap or a padding with no `layoutMode`;
   - a text's `HUG` or `FILL` against its `textAutoResize`, such as `FILL` beside `WIDTH_AND_HEIGHT`;
   - a `rotation` outside -180 to 180.

   A brace meant as text is doubled: `"{{space.sm}}"`.

   Run `pnpm toghen-figma check` after every edit (`figma/component-files.md`, *What is checked*).
9. **Misreading exit codes.**
   - `toghen-query check` passes with collisions listed.
   - `check` cannot see the Figma file.
   - A failed component does not stop the others.
   - A dry run exits 1 where the real run would stop: a `breaking:` step without `--allow-breaking`, or a file the run refuses.
10. **Expecting FigCraft to match Figma.**
    - Figma keys, preferred values by `key=` and `textTruncation` are refused there, and so is what FigCraft never settles on, such as a size of three decimals. `check` passes all of these.
    - A `--library` run publishes and accepts where Figma needs a person.
    - A library collection's mode is pinned in FigCraft and refused in Figma.
    - Easings need 0.21.0, and some fields are trusted, not read.
    - Run one program per instance. Headless, nothing is saved unless the run completes.

Close behind:

- running two runs at once (port 3055);
- a plugin imported from another version than the command;
- more than 10 contexts in a modifier, or a `figma.include` without the default;
- removing a context and expecting no breaking step.

---

## What the pipeline is

Every target reads the same `load()` from `@toghen/lib`, so none redefines a token.

A **component** is a group of tokens. A **part** is a state or a variant of it that changes some of them. A **modifier**, such as theme, is chosen for a whole page or area, and its values are its **contexts**. In Figma and FigCraft a modifier becomes a collection with a mode for each context. The parts of an axis, such as `state`, **fold**: they become the modes of one variable, unless the component file says `layout=parts`. The model is `lib/model.md`.

```
tokens/*.tokens.json ─┐
tokens/*.resolver.json ┼─ @toghen/lib load() ─┬─ CSS             @toghen/postcss, in the design system's own build
--overrides map.json ─┘                       ├─ Figma file      toghen-figma ── ws://localhost:3055 ── Toghen plugin
components/*.component.kdl ─┐                 ├─ FigCraft, live  toghen-figma --figcraft <port>
docs/*.artboard.kdl ────────┤                 ├─ FigCraft file   toghen-figma --figcraft-file <path.figcraft> (no app)
--input data.json ──────────┘                 └─ checks          toghen-figma check / members, toghen-query (no target)
```

The formats are documented once, in Toghen. Read them there: `<package>/<file>` is `https://codeberg.org/Toghen/<package>/src/tag/v<version>/<file>`, with the version you have installed (figma 0.3.3, ui 0.3.2; lib and postcss 0.4.3, query 0.4.2 here). Of these files, npm brings only figma's guide, reference and component files, in `node_modules/@toghen/figma/`.

- Tokens, resolver, parts, vocabulary: `lib/model.md`, `lib/guide.md`, `lib/reference.md` (*load*).
- Component and artboard files: `figma/component-files.md`.
- The command line, the plugin, the stamps: `figma/guide.md` (*From the repository to Figma*, *Syncing from a repository*, *Syncing into FigCraft*), `figma/reference.md` (*The command line: toghen-figma*, *Into FigCraft*, *Headless*).
- CSS: `postcss/guide.md` (*Set up the pipeline*).

---

## Set up once

1. **Node 24 or later first on `PATH`.** Every package asks for it (`engines`), and no command checks it. Node 12 stops with a bare `SyntaxError`; Node 20 ran what was tried, untested by Toghen. The packages are ESM only.
2. **In the design system's repository,** from npm (`figma/guide.md`, *From the repository to Figma*; `postcss/guide.md`, *Set up the pipeline*):
   ```sh
   pnpm add -D @toghen/figma @toghen/query @toghen/postcss @toghen/lib @csstools/postcss-mixins postcss
   ```
   A command then runs as `pnpm toghen-figma …` or `pnpm toghen-query …` (with npm, `npx toghen-figma …`), and by its bare name only inside a package.json script. Neither is on the shell's `PATH`.

   With pnpm 11 or later this ends with `ERR_PNPM_IGNORED_BUILDS` for `esbuild` and exit code 1, though everything is installed. Write `allowBuilds:` with `esbuild: false` under it in the project's `pnpm-workspace.yaml`.

   `@toghen/figma` brings the `toghen-figma` command and the built plugin. `@toghen/postcss` takes `@toghen/lib` as a peer: keep one copy of it.
3. **For Figma:** in the desktop app, Plugins → Development → Import plugin from manifest… → `node_modules/@toghen/figma/dist/manifest.json`. **The plugin and the command must come from the same installed version.** Nothing checks that they match.
4. **For FigCraft headless:** `figcraft-cli`, the same version as the app that opens the file (this skill pins 0.21.0; Toghen refuses one older than 0.19.0, and one older than 0.21.0 gets no easings). Put it on `PATH`, or name it with `FIGCRAFT_CLI=/path/to/figcraft-cli`.

   No wrapper is needed: the run passes `--headless` and its folders itself, and a wrapper that adds them again stops it.

---

## The order, and why

`toghen-figma sync` runs these steps, always in this order (`figma/cli/run.ts`):

1. **Read from disk.** Load the entry, read every `.kdl`, read `--input`.
2. **Reach the target.** Pair with the plugin, or connect to FigCraft.
3. **Load and check, writing nothing.** Every file is read and checked. With `sync`, every token and style a file names is held against the design system.
4. **Variables.** Plan, print, then execute.
5. **Styles.** Plan, print, then execute.
6. **Component files**, one at a time, in dependency order: each after every file that defines a component it names. Ties keep the order given; a name a `--use` library holds is no dependency. Files that name each other in a cycle stop the run before the variable plan.
7. **Artboard files**, one at a time.
8. **End of run.**
   - With `--allow-breaking`, strays are removed: members an earlier run left outside any set. With `--prune` too, so are the sets and artboards no file declares.
   - Toghen's sets are stacked again on each page it touched.
   - Last, with `--prune --allow-breaking` and no step failed, `sync` and `variables` remove the styles and variables no token has any more.

Why:

- **Variables before styles.** A text style binds its size or font to variables. Without them, the style takes plain values.
- **Styles before components.** A component finds its text and effect styles by name, and its tokens by variable name (`space.sm` is the variable `space/sm`). A name found nowhere, or twice, stops the run before it writes.
- **The check before the variables.** The check tells the variable sync which components use `layout=parts`. A run that skips the check folds every component. A `layout=parts` file then fails with `names no variable`. Hence `sync`.
- **Components before artboards.** An artboard places instances of components. An artboard's `INSTANCE` takes its size (`width`, `height`, the four limits, `layoutSizingHorizontal`, `layoutSizingVertical`), written after its properties and again after a variant switch, which resizes an instance. Measured in FigCraft; written the same way in Figma, not measured there.
- **Library before target.** A target file can only use a library's keys once the library is published and its update accepted: in Figma by a person, in FigCraft by the `--library` run.

---

## The ways in

| Way in | Command | Needs open or running | Runs in CI? |
|---|---|---|---|
| **Checks, no target** | `toghen-figma check …`, `toghen-figma members …`, `toghen-query --doc … check`, the CSS build | Nothing | Yes |
| **Figma, paired** | `toghen-figma variables \| components \| sync …` | Figma desktop; the target file open; the Toghen plugin running in it; paired; port 3055 free; every `--page` existing | No |
| **FigCraft, live** | the same, with `--figcraft <port>` | FigCraft started with `--control <port>`; the target file shown in its front window; every `--page` existing; nobody else driving that instance | No |
| **FigCraft, headless** | the same, with `--figcraft-file <path.figcraft>` | `figcraft-cli` 0.19.0 or later; the folder of the path existing | Yes |

### Checks, no target

Run these at every step of a change.

```sh
pnpm toghen-query --doc tokens/mini.resolver.json check
pnpm toghen-figma check tokens/mini.resolver.json components/*.component.kdl docs/*.artboard.kdl --input docs/chip.data.json
pnpm toghen-figma members tokens/mini.resolver.json components/*.component.kdl > members.json
node scripts/build-css.mjs     # @toghen/postcss with onUnresolved: 'throw'
```

- `check` prints `<file>:<line>:<column> <message>` per problem, then `N files read: no errors`. It cannot see a Figma file: whether a variable exists, or exists twice, is the dry run's to say. What only one target refuses passes it: `maxLines` without `textTruncation=ENDING` in Figma, a size of three decimals in FigCraft. So does a value that is refused only in a mode the file pins: `check` reads the defaults, and the run stops at that file.
- It also refuses, each with the fix in its sentence:
  - a folded part's name, such as `{chip.hover.backgroundColor}`, and says which to use: `name {chip.backgroundColor}; the member pins the mode`;
  - `#null` on a `width` or `height` (a size cannot be cleared; write `HUG` or `FILL`). The four limits keep `#null`;
  - a `width` or `height`, a `(literal)` or a token, written or from `tokens=`, beside `HUG` or `FILL` on its axis: a given size is a fixed size, and the target would settle on one of the two;
  - the same beside a text's `textAutoResize` that sizes that axis, a `height` on a text whose width is `HUG`, or `FIXED` on an axis the text sizes itself on;
  - a text whose sizing disagrees with its `textAutoResize`: `HUG` beside `NONE`, `FILL` beside `WIDTH_AND_HEIGHT`, or a width of `HUG` beside `HEIGHT` in a layout;
  - a `rotation` outside -180 to 180;
  - a `(literal)` size outside its own `(literal)` limits, or a minimum over its maximum;
  - a frame that hugs an axis every child in its flow fills, which has nothing to size it by;
  - `FILL` in a parent with no layout or beside `layoutPositioning=ABSOLUTE`, and `HUG`, a gap, a padding or an alignment on a frame with no `layoutMode` of its own (a padding that comes from `tokens=` is skipped into the notes);
  - a token of another type or purpose than the field takes: `token {elevation.low} is a shadow, and "fills" takes a color or a gradient`, or one that is no opacity on `opacity`;
  - a token or an effect style the sync cannot write, with the plan's reason: a colour that is `currentColor` or computed from a token that is, a number written as text (`50%`), a gradient or a shadow that holds `currentColor`, a type with no variable (`transition`).
- `members` prints each file's component, members and problems as JSON, to draw members somewhere Toghen does not.
- `toghen-query … check` prints nine lists, each `(none)` when clean. It exits 1 when one of the six that name a fault has entries. `mismatched-types`, `changing-types` and `collisions` are notes, and pass. A last line, `not-looked-at:`, names what the default build leaves out; `--build product` reads that too. What each list means: [commands.md](commands.md), *What `check` lists*.
- After the CSS build, search the output for `[object Object]` and an unresolved `t(` or `toghen(`. There should be none.

### Figma, paired

```sh
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --page Components --dry-run
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --page Components
```

The first run needs a person: *Pairing without blocking*.

### FigCraft, live

```sh
open -n -a FigCraft --args --control 7979 --fresh     # a new instance; elsewhere than macOS: figcraft --control 7979 --fresh
for i in $(seq 60); do nc -z 127.0.0.1 7979 && break; sleep 1; done   # wait up to a minute
nc -z 127.0.0.1 7979 || echo "FigCraft did not open port 7979"         # stop and tell the person
# open or create the target file in that instance, then check its name in the run's first line: Writing into "<file>" …
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft 7979 --dry-run
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft 7979
```

- **The control token.** FigCraft asks for one from 0.19.0, and the run finds it by itself (`figma/reference.md`, *The control token*). It never prints the token. Do not print it either, and put it in no script.
- When the run finds no token, or an old one, it stops before it reads the file, exit 1: `FigCraft closed the connection: this FigCraft control channel needs its token: …`. Then see [messages.md](messages.md), *FigCraft, live and headless*.
- The run writes into the file shown when it starts, and keeps writing there if someone looks at another tab.
- Each step is one undo step. The last is *Toghen stamps*.
- Closing a tab before the target during a run moves the target, and the run stops. The step it was on may have gone to the other file: undo it there.
- Always start a new instance with `-n`: plain `open -a FigCraft --args …` drops the arguments when FigCraft already runs, and the port never opens. `--fresh` keeps the new one from reopening the files the person had open, into which the run would write. Never restart the person's instance.
- One program per FigCraft instance. Toghen pins every batch to its file, but another program's unpinned commands would land in whatever tab the run just showed, and the person's view jumps between tabs. Give the other program, or the person, a second instance on another port.

### FigCraft, headless

```sh
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft-file design/mini.figcraft --dry-run
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft-file design/mini.figcraft
```

- No app, no window, no person. The command starts `figcraft-cli mcp --headless` itself, and lets it read and write only in the folders of the target, the `--library` and each `--use`.
- **Saved whole or not at all.** A dry run saves nothing. A run that stops partway saves nothing and exits 1: `design/mini.figcraft was not saved: the run did not complete.` A `--library` that does not open says so too. A run that completes prints `Saved design/mini.figcraft.`, the path as typed.
- A path with no file starts a new file. Its folder must exist: a missing one stops the run before it starts, exit 1, with nothing written. The same holds for a `--library` file the run builds.
- **A file that holds an easing cannot be opened by FigCraft 0.20.0,** app or command line: ``not a valid FigCraft file: unknown variant `easing`, …``, exit 1. A run on 0.21.0 writes one for each `cubicBezier` token, so move everyone who opens the file to 0.21.0 first.
  - A run on 0.20.0 skips them and writes a file both open.
  - To go back, take the tokens out and run `variables … --prune --allow-breaking` once on 0.21.0.
- A new file has one page, `Page 1`. Omit `--page`, or create the page in FigCraft once, save, and commit the file.
- Fonts are the machine's. `FIGCRAFT_NO_SYSTEM_FONTS=1` gives every machine FigCraft's own fonts only. It also narrows what `text.fonts` lists, which the style plan reads: a text style in a system font then falls back to a later family in its stack, or is skipped.
- Commit the saved file, or keep it as the job's artifact (`figma/guide.md`, *A FigCraft file with no app: continuous integration*).

**What FigCraft refuses,** live or headless, though `check` passes it: what it has no match for, and what it never settles on, so that every run would write it again. A run, dry or real, leaves out each such component, with a line for each fault, goes on, and exits 1. The list is in `toghen:figcraft`, *Built and refused*; the lines are in [messages.md](messages.md), *What FigCraft refuses*.

---

## Dry run first

Every file is checked before the first write, and each component again before it is written. A component refused then is left out, after the variables and styles are in. If Figma refuses a write in the middle, what was written stays, and the next run completes it.

Read its output in this order:

1. **Problems** (`<file>:<line>:<column> …`). Fix them first.
2. **`breaking:` lines.** Steps that would break instances, delete a mode or remove a variable or a style. They are the person's call (*Drift*, below). The dry run exits 1 for them, unless it is given `--allow-breaking`.
3. **`drifted:` lines** for variables and styles, and **`left:` lines** for components (`"<field>" was changed in Figma since Toghen wrote it`). These are hand edits, kept unless the person decides otherwise.

   A `left:` line also reports what is no edit, such as a key of a `tokens` group that a layer has no field for (`"color" has no field on this layer in Figma, skipped`).
4. **`warning:` and `skipped:` lines.** Font fallbacks, values Figma cannot hold, a computed value that two modifiers change, the mode limit, a style given its name back, variables another document wrote.
   - **`N variables here were written by the document "<other>"`** means two documents share names in one file, and each run takes them back: stop and ask the person.
   - **`N sets are built from the token document "<other>"`** means two documents declare a component of one name, and each run takes its set back: stop and ask the person.
   - A `warning:` under a component can be what stops its real run, such as a set of that name Toghen did not make. The dry run then ends with `A run does not build <name>: its warnings say why.` and exits 1, whatever flag it is given.
   - Skips are grouped by cause, ten rows each. `--verbose` lists all of them, and what each patch writes.
5. **`pending:` lines.** Names a dry run counts as present because an earlier step would create them: variables, styles, modes, and the sets a component file earlier in the run would build or change. They are expected in a dry run.
6. **The counts.** `Variable plan: 3 creates · 0 updates · 239 skips (180 unchanged · 40 cannot be written · 19 unsupported type)`, most frequent cause first, then `modes`, `renames`, `scopes`, `warnings` and `breaking` when not zero; the same for `Style plan:`.
   - `<Component> (dry run): N steps · c would create · u would update · d would delete` counts the members a real run would make, write to and delete, then `· b breaking` and `· n drifted` when not zero, the fields kept as hand edits.
   - An artboard's dry run counts layers in the same words, and lists them.
   - A second run with nothing changed plans nothing: `0 would update`, in FigCraft too.
7. **With `--prune`, what has no source.** The dry run exits 1 for any, with `--allow-breaking` too.
   - `breaking: the set … has no source`: a set or artboard no file of the run declares.
   - `breaking: "space/gone" in "Kit" has no token any more; …`: a variable, or a style, whose token is gone (`sync` and `variables` only).

   If a file was only left out of this run, add it back; if it was deleted, removing it is the person's call (`--allow-breaking`). Without `--prune` a `note:` counts them: `N variables are left over: …`, `N sets are declared by no file of this run: …`.

With `--skip-unchanged`, after one real run, a dry run leaves alone each set and artboard whose inputs have not changed: it answers in seconds on a large file, and does not look for hand edits there.

What a dry run proves, and what it does not:

| Proves | Does not prove |
|---|---|
| Every file reads and checks, and every name resolves or is pending, a set a file earlier in the run builds included | That a published key imports (a dry run imports nothing) |
| The variable and style plans, drift, breaking steps, the mode limit | The properties and slots set on instances of a set the same run would create or change: they are checked on the run that builds it |
| Which font each text style would take on this machine | That Figma accepts every write |
| FigCraft's refusals | What a `--use` library the file has not enabled yet would stop |
| The exit code of the real run with the same flags, but for `--prune` and this column | The look. Compare by eye |

**A first build is one run.** Component files run in dependency order, and a first-ever dry run counts each set a file earlier in the run would create as present. An instance of it, or of a set such a file would change, is checked by name, and the dry run says once per component: `pending: … the properties and slots of instances of "<name>" are checked when it is built`. A name nothing would create still stops the dry run.

---

## Pairing without blocking

A Figma run waits for the plugin **with no time limit**. Never run it in the foreground and wait.

1. **Run it in the background.** Read its output as it comes.
2. **Wait for one of these lines:**
   - `Pairing code: ABCD-2345`: a person must type it (step 3).
   - `Looking for the plugin paired earlier on ws://localhost:3055…`: a plugin paired before may come back by itself, within 3 seconds.
   - `The plugin is paired.`: go on reading the plan.
3. **Hand the code over in one message**, in these words or close:
   > In Figma, open the file, run **Plugins → Development → Toghen**. On the **Load** pane, in the **Source** card at its foot, type `ABCD-2345` and press **Connect**.
4. **Wait for `The plugin is paired.`** Then read the rest of the output.

What to know:

- The pairing lasts until the plugin closes. Later runs find the plugin by themselves, with no code. Closing, rebuilding or reopening the plugin ends it.
- With `--library`, the command prints two codes, one for the library file and one for the target file. Each goes into the plugin in its own file.
- **Only one run at a time.** A second run while one waits fails: `port 3055 is taken: …`.
- Ask the person not to press buttons in the plugin during a run. The command takes the first answer of the type it expects, and a click can produce one.
- A run never pairs by itself. Typing the code is the person's consent. Do not type it into their Figma unless they asked you to.

---

## Drift, `--overwrite-drift`, `--allow-breaking`

Toghen stamps everything it writes, and a second run writes only the difference.

- **Drift** is a field Toghen owns that someone changed by hand since Toghen wrote it. A run keeps the edit and reports it on every run. A field the file stops declaring keeps its value and is reported once, but for `layoutMode`, below.
- **A field whose variable the sync took away is written again, not kept.** A breaking variable sync can delete a variable and make it again elsewhere, which unbinds the fields bound to it. The stamp records what each field bound, so the component pass binds them again.
- **A style's field that follows its variable is not drift.** When the variable changes value, by the sync or by hand, the style shows it and is not written. When the token moves to another variable, the next run writes the field.
- **A bound paint is compared by its variable only, in Figma.** Its opacity is the variable's, in whatever mode the layer is in, so a hand change to a bound paint's opacity is not drift. The run writes it again only where it is still the one Toghen left and the modes the file pins give another. In FigCraft it is. An explicit paint opacity in the file is still compared.
- **`--overwrite-drift`** writes the source's value over **every** drifted value, scope, style and component field. All or nothing. It throws away designer edits.
- **Breaking** steps lose something in the file, and need `--allow-breaking`:
  - a member removed (a variant value removed or renamed);
  - a layer replaced by another kind;
  - a property removed or retyped;
  - a stray member removed;
  - an artboard layer removed (once, with what it holds);
  - with `--prune`, a set or artboard no file declares, and a variable or style no token has any more, removed at the end of the run; an empty page or collection stays;
  - a context's mode deleted. In a modifier with ten modes where one context replaces another, it goes before the new one is added, since Figma allows 10;
  - a token that moves to another collection: its variable is made there, and the old one removed.
- **A change that does not fit a layout a person changed** stops that file's build before it writes, and the dry run says it as a `warning:`: `its layoutMode was changed by hand and is kept, and the file gives it paddingTop; pass --overwrite-drift to write the file's layout, or put the layout back`.
  - That is for a field the file adds. One it already gave went with the layout: it is drift, a new value for it too, and the run goes on.
- **A file that drops `layoutMode`** from a frame that has a layout stops that file's build, with `--overwrite-drift` too, and the dry run says it as a `warning:`: `the file no longer gives it a layoutMode, and its layout, VERTICAL, would stay; write layoutMode=NONE to turn it off, or layoutMode=VERTICAL to keep it`. Write the one that is meant.
- **A name or a description of the file's own is not drift.** A renamed variable or style gets its token's name back, and a set's description that differs is written over.
  - A style and a description get a `warning:`; a variable is only counted in the plan (`· 1 renames`), with `--verbose` too.
  - FigCraft 0.20.0 does not report a set's description, so there it is written with no word.

**Both flags are the person's decision, never the agent's.** Show the person the dry run's `breaking:` and `drifted:`/`left:` lines and ask:

> The dry run lists 2 breaking steps (the member "state=pressed" is gone…) and 1 hand edit ("paddingTop" in "Chip/state=rest"). Take the breaking steps with `--allow-breaking`? Keep the hand edit, or write over it with `--overwrite-drift`?

Never put either in a default npm script.

### More on breaking steps

**Without `--allow-breaking`,** a breaking step among the variables, a stray, or a set `--prune` lists stops a real run before it writes. One in a component file leaves that file's set as it was, and the run goes on to the next file and exits 1; headless, nothing is saved.

**Instances of a removed member.** The run swaps the instances of the artboards it is given, once their file names a value that exists (`swap <layer>`). Every other instance keeps pointing at the removed member, in this file and in each that uses the library. Someone must swap them.

**A renamed component is a new set.** Change the name on a file's `component` line and the run builds a new set beside the old one. The run's files swap to it once they name it; every other instance stays on the old one. No `breaking:` line: a `note:` names the old set, a deleted file's, and what a partial run left out. Removing it (`--prune`, every file) is the person's call.

**A file built by figma 0.2.1 or earlier needs one run with `--allow-breaking`** when a token computed over what one modifier changes moves to that modifier's collection: `breaking: "bg/mixed" moves from "Kit" to "theme"; the old variable is removed.` The same run binds Toghen's component fields to the new variable, and the next plans nothing. A layer a person bound to the old one loses the link.

In a library the key of a moved variable changes too: the `--library` run needs the flag, and every other file that uses the library needs its lock filled again (`lock`, or in FigCraft its next `--use` run) and its files run.

**What `--prune` never lists:** what a person made, another document's variables, styles, sets and artboards, the collection a removed modifier left, and the variable of a token the plan skips.

Two documents of one name count as one, so `--prune` with either lists the other's. Token files take the name of their folder, so `--prune --allow-breaking` with them stops until it is given `--name`. A set two documents both declare counts as built from the one that ran last. One built by figma 0.3.2 or earlier has no record until it is built again. After a document is renamed, only a run under the old name lists what no file declares any more. A layer still bound by hand to a variable it removes is not looked for, nor is a file that uses this one as a library.

**A modifier removed whole,** or the last part of a part axis, is no breaking step among the variables: its collection stays, with a warning on every run, and the component files take the variables its tokens now have. A person may delete it once nothing uses it ([messages.md](messages.md), *Variables and styles*). In a component file that takes its axes from `tokens=`, the members of a removed axis go, and that is a breaking step.

---

## Exit codes, and how to read them

- **0** when every step succeeded, **1** when anything failed. A dry run exits as the real run would, but for `--prune` ([commands.md](commands.md), *Arguments and flags*). `toghen-query` exits **2** when it was given no document, or one it cannot read. The tables: [commands.md](commands.md), *Exit codes* and *toghen-query*.
- **A failed component does not stop the others.** Look for `<file>: was not built:` or `was not planned:` lines.
- Read standard error, where problems go, and standard output.

---

## What needs a person

Hand each over in one message: what to do, where, and why the run waits.

- **Figma:** opening the desktop app, the file and the plugin; importing the plugin; typing the pairing code once per plugin session; not touching the plugin during a run.
- **Pages and files:** `--page` must name a page that exists (`no page named "Docs" in this file`). Toghen creates no page or file in Figma. FigCraft can (`page.add`, `file.new`), outside Toghen.
- **Libraries, in Figma:** publishing the library; enabling it in the target file; accepting its update. No plugin can do these. In FigCraft the `--library` run does all three.
- **Decisions:** `--allow-breaking` and `--overwrite-drift`; swapping the instances of a removed member.
- **Unblocking a refusal:**
  - a component set of the file's name that Toghen did not make: rename or delete it;
  - a set Figma reports broken: delete or rename the members it names;
  - two sets stamped as one.
- **Fonts:** installing every face the typography tokens name where Figma runs.
- **Export to DTCG:** the plugin's Sync pane, Export; a person downloads it. It writes the loaded document at one combination of contexts, with the file's stamps if `$extensions` is ticked. It reads nothing back from Figma, so the repository already holds everything in it but the stamps. There is no command (`figma/specs.md`, *Not in this design*).

---

## Known limits, and what to do today

| Limit | Workaround |
|---|---|
| Figma: a `--use` library collection's mode in `modes` is refused until measured | Pin it in FigCraft, or use a local collection |
| Figma: an instance's size after a variant switch, and a bound size beside `HUG`, are not measured (`check` refuses the second) | Look at the result in the desktop app |
| A value computed over tokens that contexts of **two modifiers or more** change keeps the default's value in Figma and FigCraft | *A value that two modifiers change*, below |
| Two documents in one file with modifiers, tokens or components of the same names share the variables and the sets, and each run takes them back | Give each document's modifiers, tokens and components names of their own, or a file of its own |
| A value the target cannot bind, such as `x`, a dash pattern or, in Figma, a colour's alpha, is written for the modes the file pins, and does not follow a mode a person pins by hand | Pin the mode in the file (`modes`) |
| A document given another `name` gets a second base collection, and each component or artboard file that names a base token stops with `is ambiguous` | Pass the old name on every run, `--collection "<old name>"`: the variables are taken over in place. Or a person deletes the old collection, and a run binds the fields to the new one |
| FigCraft: some files `check` passes never settle there. The run refuses most of them by name; a few are still written again, or read as drift, on every run (`toghen:figcraft`, *Stamps, drift, and the `-toghen` divider*) | Change the file as the line, or that list, says |
| A data value that arrives as exactly one reference and lands on `characters` is read as a token reference, `{{…}}` included | Keep text around the braces, or put the text in the artboard file |

### A value that two modifiers change

A value computed with `color-mix()` or `calc()` over tokens that contexts of two modifiers or more change has a variable with one mode, which holds the default's value. The CSS follows, but for what the CSS build warns of ([messages.md](messages.md), *CSS*).

- The plan warns on every run, also where only two contexts together change the value (`theme=night with density=tight`). `check` does not warn. What only three contexts together change gets no warning.
- **The way out** is to write the computed token again, with the same value, in the contexts the warning names: its variable then has a value in each mode of that modifier. In a file already built this moves the token to the modifier's collection, a breaking step.
- Where the warning ends at `there.`, writing it again would not help: accept the default's value, or change what the token is computed from.

# Commands, flags and exit codes

*Pinned to `@toghen/figma` 0.3.3, `@toghen/postcss` 0.4.3 and `@toghen/query` 0.4.2, checked 25 December 2026, and what figma 0.3.3 changed the day after, against the usage text both commands print, and on the worked example. The authority is the usage text in `figma/cli/main.ts` and `figma/reference.md` (*The command line: toghen-figma*, *Into FigCraft*, *Headless*, *The lock*).*

In this file: [How to call it](#how-to-call-it) · [`toghen-figma`](#toghen-figma) · [`toghen-query`](#toghen-query) · [The CSS build](#the-css-build) · [npm scripts](#npm-scripts-a-full-set) · [A CI job](#a-ci-job)

## How to call it

- In a design system's repository: `pnpm toghen-figma …` (`npx toghen-figma …` with npm), or by its bare name in a package.json script. The bare name is not on the shell's `PATH`. The same holds for `toghen-query`.
- Inside a checkout of figma: `pnpm toghen-figma <args>`.
- Paths are read from the directory the command runs in. Under pnpm, as a command or in a script, that is the folder of the nearest package.json, whichever folder it was typed in. With `npx` it is where it was typed. A script may change folder first (`cd design && toghen-figma …`). `INIT_CWD` is not read.
- `toghen-figma --help`, or `-h`, prints the usage on standard output and exits 0.

## `toghen-figma`

```
toghen-figma variables  <entry.json>…          [--name <n>] [--overrides <map.json>] [--collection <n>] [--dry-run] [--allow-breaking] [--overwrite-drift] [--prune] [--verbose] [--figcraft <port> | --figcraft-file <path.figcraft>] [--library <library>]
toghen-figma components <file.kdl>…            [--resolver <entry.json>] [--name <n>] [--overrides <map.json>] [--input <doc>] [--page <n>] [--dry-run] [--allow-breaking] [--overwrite-drift] [--skip-unchanged] [--prune] [--verbose] [--figcraft <port> | --figcraft-file <path.figcraft>] [--library <library> | --use <library>…]
toghen-figma sync       <entry.json>… <file.kdl>… [--name <n>] [--overrides <map.json>] [--collection <n>] [--input <doc>] [--page <n>] [--dry-run] [--allow-breaking] [--overwrite-drift] [--skip-unchanged] [--prune] [--verbose] [--figcraft <port> | --figcraft-file <path.figcraft>] [--library <library> | --use <library>…]
toghen-figma check      <entry.json>… <file.kdl>… [--name <n>] [--overrides <map.json>] [--input <doc>]
toghen-figma members    <entry.json>… <file.kdl>… [--name <n>] [--overrides <map.json>] [--input <doc>]
toghen-figma lock       <library name>
toghen-figma lock       <library.figcraft> (--figcraft <port> | --figcraft-file <path.figcraft>) [--dry-run]
```

A `<library>` is the library's name as Figma names it, or, with `--figcraft` or `--figcraft-file`, the library's `.figcraft` file.

| Command | What it does | Target |
|---|---|---|
| `variables` | Loads the entry; syncs variables, then styles | Figma, FigCraft |
| `components` | Checks and runs component files, then artboard files, against variables and styles already in the file. Takes the design system only through `--resolver` | Figma, FigCraft |
| `sync` | All of the above, in order. Needs at least one `.kdl` file | Figma, FigCraft |
| `check` | Reads each file against the design system, with no target. Problems on standard error, a summary on standard output | none |
| `members` | Reads each file the same way; prints `[{file, component, artboard?, members, problems}]` as JSON. The types are in `figma/reference.md` (*Component files*) | none |
| `lock` | Figma: pairs a plugin in the library file and one in the target file; copies the library's keys into the target's lock. FigCraft: in the target only, enables the library, accepts its updates and writes the lock | Figma, FigCraft |

### Arguments and flags

| Argument or flag | Commands | Meaning |
|---|---|---|
| `*.json` positionals | variables, sync, check, members | The entry: one resolver document, one token file, or several token files merged in order, the last winning. `components` refuses one |
| `*.kdl` positionals | components, sync, check, members | `*.component.kdl` and `*.artboard.kdl`. Component files run first, in dependency order (each after the files defining the components it names; ties keep the order given), then artboards. A run refuses files that name each other in a cycle; `check` and `members` do not. No command reads a `*.blueprint.kdl`: it is the plugin's |
| `--resolver <entry.json>` | components | Loads the design system for files that take axes or bindings from the tokens (`tokens=`, `(modifier)`). Syncs nothing |
| `--name <n>` | all but lock | The collection's name for token files. Default: their common folder. Required when they share none, and for a real run with `--prune` and `--allow-breaking` ([below](#removing-what-has-no-source)) |
| `--overrides <map.json>` | all but lock | One JSON object: a `$ref` as written → the file to read instead (`lib/reference.md`, *The overrides map*) |
| `--collection <n>` | variables, sync | The base collection's name. Default: the document's `name`. Keep it the same on every run |
| `--page <n>` | components, sync | The page sets and artboards live on. It must exist. Default: the current page |
| `--input <doc>` | components, sync, check, members | The data an artboard reads with `(input)`: a resolver-like document. Refused when no artboard file is given. One per run |
| `--dry-run` | variables, components, sync; lock in FigCraft | Plans everything, writes nothing. Saves nothing headless. Exits as the run would, but for `--prune`: what it lists exits 1 with any flag, and a missing `--name` is only a `note:`. Give it the flags of the run after it |
| `--verbose` | variables, components, sync | Lists every skip of a plan, with no list cut at ten, every style a plan writes, and every patch of a component set with its fields. The line formats: [messages.md](messages.md), *Variables and styles* |
| `--allow-breaking` | variables, components, sync | Takes the steps that break instances, delete a mode or remove a variable or style. The person's call. A file built by figma 0.2.1 or earlier may need one run with it (`SKILL.md`, *More on breaking steps*) |
| `--overwrite-drift` | variables, components, sync | Writes the source over every hand edit. All or nothing. The person's call |
| `--skip-unchanged` | components, sync | Leaves unread each set and artboard whose inputs are as the last real run stamped them. See [below](#leaving-the-unchanged-unread) |
| `--prune` | variables, components, sync | The files given are the whole system: lists what no file declares and no token has, and with `--allow-breaking` removes it. See [below](#removing-what-has-no-source) |
| `--figcraft <port>` | variables, components, sync, lock | Runs into the file FigCraft shows, through `127.0.0.1:<port>`. The run finds FigCraft's control token by itself (*Environment*, below) |
| `--figcraft-file <path.figcraft>` | variables, components, sync, lock | Runs into that file with no app, through `figcraft-cli mcp --headless` (0.19.0 or later), and saves it if the run completes. The path must end in `.figcraft`, and its folder must exist before the run starts. A link to a file that does not exist is refused |
| `--library <library>` | variables, components, sync | Builds in the library file, then fills the target's lock. Figma: the library's name; a person publishes and accepts. FigCraft: its `.figcraft` file; the run publishes and saves it, enables it in the target, accepts its updates and writes the lock |
| `--use <library>` | components, sync | Repeatable. Declares a library the files may take components, tokens' variables and text and effect styles from. Not with `--library`. See [libraries.md](libraries.md) |

#### Leaving the unchanged unread

Every real run stamps on each set and artboard the fingerprint of what it wrote. With `--skip-unchanged`, one whose stamp holds the fingerprint of what this run would write is left unread, and the run says `unchanged, its fingerprint the same; not read`.

- It trusts the fingerprint: a hand edit in a skipped set or artboard is not looked for, so keep a run without it for that.
- A set or artboard whose stamp does not name the run's token document is read, once, and then records it.
- A new Toghen version reads everything once: run one real run after upgrading.
- In FigCraft a dry run with it reads an artboard's insides only where it compares it, so it does not see a set a person put in one: the note and `--prune` leave it out.

#### Removing what has no source

`--prune` says that the files given are the whole system for the file the run writes. Give it every file, or it takes the ones left out for gone.

- `components` and `sync` list each set and artboard Toghen made there that no file declares, but for those another token document built; `variables` and `sync` each variable and style whose token is gone. Each is a `breaking:` line.
- A dry run that lists any exits 1, with `--allow-breaking` too. A real run stops unless `--allow-breaking` is given too, and with it removes them at its end, the variables and styles only when no step failed.
- An empty page or collection stays.
- Without `--prune`, `components` and `sync` print one `note:` that counts the sets and artboards no file of the run declares, and names ten at most. It changes no exit code. A run on some of the files names the others' too, of the same document.
- Each set and artboard records the token document it was built from, by the document's name, and a run leaves another document's alone. One built by figma 0.3.2 or earlier has no record until its next build with a document, so any run may list it: build both systems once before you prune, and read the listing.
- **Two documents of one name count as one.** Token files with no `--name` take the name of their folder, so a real run of them with `--prune` and `--allow-breaking` stops before it writes, exit 1, and says the name in use. Pass that name to keep everything as it is. A dry run says so in a `note:`. A resolver document ignores `--name` and is not stopped.
- `components` without `--resolver` has no document. With `--prune` it leaves every set that records one alone, and says so in a `warning:`. Its exit code does not change for that.
- Two documents that declare a component of one name share its set. Each run takes it, with a `warning:` that names the other document, and it then counts as built from the one that ran last.
- With `--library` it cleans the library, whose sets, variables and styles other files may use.

### Exit codes

| Command | 0 | 1 |
|---|---|---|
| `variables`, `components`, `sync` | Every step succeeded; in a dry run, would succeed, and `--prune` listed nothing | Anything failed, as listed below |
| `check`, `members` | No file has an error (warnings do not count) | A file has an error or cannot be read |
| `lock` | Figma: keys copied. FigCraft: enabled, accepted and the lock written, or, in a dry run, what waits said | The library's file does not exist, or the target has it enabled and FigCraft cannot read it (a dry run too, for both), the plugins or FigCraft did not answer, or the lock was not written |

What makes `variables`, `components` and `sync` exit 1:

- before anything is read: a wrong argument; a `--figcraft-file`, or a `--library` the run builds, whose folder does not exist; a `--use` file that does not exist;
- before anything is written: a file that cannot be read, an error of the check, component files that name each other in a cycle, `--prune` with `--allow-breaking` for token files with no `--name`, a plan that stopped, a breaking step among the variables, a stray or a set with no source, without `--allow-breaking`;
- on the way: a write that Figma or FigCraft refused, a component not built (its own breaking step refused, among the reasons), the plugin gone, a headless request not answered in time;
- at the end: a headless save that failed;
- in a dry run, what would stop the run after it: a `breaking:` line without `--allow-breaking`, a file whose plan the run refuses, with any flag, and anything `--prune` lists, with `--allow-breaking` too.

### Environment

| Variable | Effect |
|---|---|
| `FIGCRAFT_CLI` | The `figcraft-cli` binary a headless run starts. Default: `figcraft-cli` on `PATH` |
| `FIGCRAFT_CONTROL_TOKEN` | The control token a live run sends, when it holds 32 characters or more. Start FigCraft with the same one. Needed only where the run cannot read FigCraft's own token file, as in a sandbox |
| `FIGCRAFT_CONTROL_DIR`, `FIGCRAFT_CONFIG_DIR` | Where a live run looks for that file, `<port>.token`: the folder that holds it, or FigCraft's settings folder, with `control/` in it. Needed only for a FigCraft that keeps its settings elsewhere |
| `FIGCRAFT_NO_SYSTEM_FONTS=1` | Reaches the headless `figcraft-cli`: FigCraft's own fonts only, the same on every machine. It also narrows `text.fonts`, which the style plan reads, so a text style in a system font falls back or is skipped |

Files the command keeps: the pairing code in `~/.toghen/figma-pairing`, and the library's in `~/.toghen/figma-pairing.library`.

## `toghen-query`

```
toghen-query [--doc <resolver.json> | --tokens <file> [--tokens <file> …]] [--overrides <map.json>] [--build sum|product|modifier=context,…] [--json] [<query> | --session <file>]
```

`toghen-query --help` prints this usage. There is no `-h`. The list of queries needs a document: `pnpm toghen-query --doc tokens/mini.resolver.json help`.

Give `--tokens` once for each file: `--tokens a.json --tokens b.json`. A second file after one `--tokens` is read as the query (`unknown command 'b.json'`).

Useful queries in a pipeline (`query/guide.md`):

| Query | Answers |
|---|---|
| `check` | What is wrong in the whole document, in nine lists ([below](#what-check-lists)) |
| `system` | Modifiers, contexts, defaults, modes built; with a map, its hash and unused keys |
| `value <path> across` | One row per mode, with the core's error on a row it throws for |
| `value <path> how` | The token's chain: for each modifier that has a say in it, a value for each context, or `read from <path>`, the next place to look |
| `parts <group> axes` | The axes a component's parts give it, the ones a component file takes |
| `applies <component> state=hover` | Which token supplies each key under a selection. Separate two pairs by a space: `state=hover tone=quiet`. A pair joined by a comma, or naming an axis or part there is not, is an `error: …`, exit 1 |
| `css <path>` | A token's custom property name, with or without the collection: `css surface.page` and `css mini.surface.page` both answer `--surface-page`. A path that names no token, or a group, is an `error: …`, exit 1 |
| `css <--property> <modifier>` | The custom property of a link: `css --surface-page theme` answers `--surface-page--theme`. A part axis goes in the modifier's place too. A first word that is no token's property, or a second that is no modifier and no axis, is an `error: …`, exit 1 |

A name with a space is one word, in double quotes where the query is one shell word: `toghen-query --doc … 'value "brand colors.dark blue" "color scheme=high contrast"'`, or `value 'brand colors.dark blue'`. Two modifiers are two words, `value <path> how theme=dark density=compact`; quoted as one word, `how` refuses them. Without `how` such a mode needs `--build product`. Put a path with `$root` in single quotes, or the shell takes it for a variable. `value`, `type` and `refs` take a path with the collection or without.

The flags may stand before or after the query. From the query's first word on, a `--word` is the query's unless it is one of the flags, so `css --surface-page theme` needs no `--` before it. After `--`, every word is the query's.

### What `check` lists

Each list reads `(none)` on its header's line when clean. With entries, the header stands alone and they follow, indented.

| List | What it names | An entry | Exit |
|---|---|---|---|
| `incomplete:` | Tokens with no value in some mode | `card.glow: no value in low/light, high/light` | 1 |
| `holes:` | The contexts that leave a property of a token with nothing | `card.glow $value: theme=light` | 1 |
| `non-factorable:` | Tokens whose `$extensions` a context gives in part, never a `$value` | `card.shadow $extensions: <why>` | 1 |
| `same-css-name:` | Tokens whose paths give one custom property | `--space-a-b: space.a.b, space.a-b` | 1 |
| `unresolvable:` | Tokens and modes where a reference resolves to nothing or goes round. The reason is `not-found`, `group`, `no-value`, `malformed`, `unsupported` or `circular` | `color.broken in default: {nope} (not-found)` | 1 |
| `uncomputable:` | Tokens and modes whose references resolve to a value the type cannot hold, such as a `dimension` that comes to the text `8px 12px` | `<path> in <mode>: <the core's error>` | 1 |
| `mismatched-types:` | Groups that state another `$type` than the group they extend | `small (color) extends button (dimension)` | 0 |
| `changing-types:` | Tokens whose type is not one in every mode. CSS can write one if it can write each of its types, which a gradient is not; Figma and FigCraft get no variable for it | `fill: color in day/loose, day/tight; gradient in night/loose` | 0 |
| `collisions:` | Tokens that two sources of one set, or of one context, both give, the last winning; `(redundant)` where the values are equal | `legacy.old in set base: a.tokens.json, b.tokens.json` | 0 |

Only the modes that were built are looked at, but for `holes`, which are found over every combination. With the default build a fault that shows only where two contexts meet can pass. Where the document has two modifiers or more, a last line says so, and changes no exit code: `not-looked-at: references, values and types where two contexts other than the defaults meet; --build product looks there`. `--build product check` reads every combination and prints no such line.

### Exit codes of `toghen-query`

| Code | For one query |
|---|---|
| 0 | An answer, `help` included; a `check` with entries only in the last three lists |
| 1 | An `error: …`; a usage error; an unknown command, or a word the query does not take; a double quote not closed; `--doc` together with `--tokens`; an `across` with a row the core threw for; a `check` with entries in one of the first six lists |
| 2 | No document was given, or the document, the overrides map or the `--build` cannot be read, or a line of the session file was refused |

A replayed `--session` exits 1 when it differs. The prompt always exits 0.

## The CSS build

`@toghen/postcss` ships no command. The design system builds its own:

```js
import { readFile, writeFile, mkdir } from 'node:fs/promises';
import postcss from 'postcss';
import postcssMixins from '@csstools/postcss-mixins';
import { load, Resolver } from '@toghen/lib';
import toghen from '@toghen/postcss';

const { document } = await load('tokens/mini.resolver.json', { read: (p) => readFile(p, 'utf8') });
const system = new Resolver(document).resolveContextsToDesignSystem();
const { css } = await postcss([toghen({ system, onUnresolved: 'throw' }), postcssMixins()])
  .process(await readFile('styles/index.css', 'utf8'), { from: 'styles/index.css' });
await mkdir('dist', { recursive: true });
await writeFile('dist/mini.css', css);
```

- List Toghen before the mixins polyfill, or no `@apply` is expanded. By default the polyfill removes the mixins and the `@apply` lines; `preserve: true` keeps both beside the expansion.
- List an import plugin before Toghen: a `@toghen mixins` or `@toghen spellings` that arrives after Toghen has written them is reported, and stays as text.
- List Toghen before anything that runs Lightning CSS, a PostCSS plugin such as Tailwind's included. Run first, Lightning CSS reads a number after a dot as a number, so it prints `t(palette.orange.100)` as `t(palette.orange.1)`; Toghen then reports a token that is not found, or reads another token that has the new path. Keep Vite's `css.transformer` at its default, `'postcss'`.
- A Vite 8 production build minifies its CSS with Lightning CSS by default, and at Vite's default targets Lightning CSS lowers each `light-dark()` pair. Lowered, a pair is decided at the root, so a subtree's own `color-scheme` is ignored; with no `color-scheme` in the stylesheet, the colour is lost.
  - Exclude the lowering: `css: { lightningcss: { exclude: Features.LightDark } }` in `vite.config.js`, with `Features` from `lightningcss` in the dev dependencies. See `postcss/guide.md` (*When Lightning CSS runs after the plugin*).
- `onUnresolved: 'throw'` makes a missing token fail the build. Use it in CI.
- For a build with no PostCSS step (Bun, Rspack, or a script that calls Lightning CSS), see `postcss/guide.md` (*When the build has no PostCSS*). Not for Vite, which has PostCSS inside.
- The stylesheet holds `@layer tokens { @toghen contexts; }` and `@toghen mixins;` at its top level. See `postcss/guide.md`.

## npm scripts, a full set

```json
{
  "scripts": {
    "tokens:check":    "toghen-query --doc tokens/mini.resolver.json check",
    "figma:lint":      "toghen-figma check tokens/mini.resolver.json components/*.component.kdl docs/chip.artboard.kdl --input docs/chip.data.json",
    "css":             "node scripts/build-css.mjs",

    "figma:check":     "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --page Components --dry-run",
    "figma:sync":      "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --page Components",
    "figma:all:check": "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl docs/chip.artboard.kdl --input docs/chip.data.json --page Components --dry-run",
    "figma:all":       "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl docs/chip.artboard.kdl --input docs/chip.data.json --page Components",

    "figcraft:check":  "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft 7979 --dry-run",
    "figcraft:sync":   "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft 7979",

    "figcraft:file:check": "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl docs/chip.artboard.kdl --input docs/chip.data.json --figcraft-file design/mini.figcraft --dry-run --prune",
    "figcraft:file:quick": "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl docs/chip.artboard.kdl --input docs/chip.data.json --figcraft-file design/mini.figcraft --dry-run --skip-unchanged",
    "figcraft:file":       "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl docs/chip.artboard.kdl --input docs/chip.data.json --figcraft-file design/mini.figcraft",

    "figma:library":   "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --page Components --library \"Mini Library\"",
    "figma:lock":      "toghen-figma lock \"Mini Library\"",
    "figma:app":       "toghen-figma components docs/chip.artboard.kdl --resolver tokens/mini.resolver.json --input docs/chip.data.json --use \"Mini Library\""
  }
}
```

A FigCraft library and a file that uses it, headless: `design/kit.figcraft` holds the variables, styles and components; `design/app.figcraft` places them.

```json
{
  "scripts": {
    "kit:check": "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft-file design/app.figcraft --library design/kit.figcraft --dry-run",
    "kit":       "toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft-file design/app.figcraft --library design/kit.figcraft",
    "kit:lock":  "toghen-figma lock design/kit.figcraft --figcraft-file design/app.figcraft",
    "app:check": "toghen-figma components docs/chip.artboard.kdl --resolver tokens/mini.resolver.json --input docs/chip.data.json --figcraft-file design/app.figcraft --use design/kit.figcraft --dry-run",
    "app":       "toghen-figma components docs/chip.artboard.kdl --resolver tokens/mini.resolver.json --input docs/chip.data.json --figcraft-file design/app.figcraft --use design/kit.figcraft"
  }
}
```

`kit` builds into `kit.figcraft`, publishes and saves it, then enables it in `app.figcraft`, accepts its updates, writes the lock entry `kit` and saves `app.figcraft`. `app` takes the chip and its tokens from the library through that lock. Run `kit` before `app`; `kit:lock` is for a library published by hand. Live, the same with `--figcraft <port>` in place of `--figcraft-file design/app.figcraft`: the target is the file FigCraft shows, and the person saves it.

No script carries `--allow-breaking` or `--overwrite-drift`. A person adds them to one run, after reading its dry run:

```sh
pnpm figma:sync --allow-breaking
```

With npm it is `npm run figma:sync -- --allow-breaking`. pnpm hands a `--` on to the command, and the run ends with `unknown option -- for sync`.

`--prune` in a check is safe: it lists, and fails the check, but removes nothing without `--allow-breaking`. `figcraft:file:quick` answers in seconds once a real run has stamped the fingerprints, and does not look for hand edits; `figcraft:file:check` reads everything, finds hand edits, and fails on a set, artboard, variable or style whose source is gone.

## A CI job

Figma cannot run in CI. FigCraft files can.

An agent that does this work unattended needs a permission of its own: nobody is there to answer, so what neither this skill nor the project's settings allow is denied. Give it a rule for each script it is to run, whole and with no `*`, in the project's settings or on the command line (`--allowedTools "Bash(pnpm figcraft:file)"`). Leave out `--allow-breaking` and `--overwrite-drift`: they stay a person's.

```yaml
env:
  FIGCRAFT_NO_SYSTEM_FONTS: 1        # the same fonts on every machine
steps:
  # first: the checkout, Node 24, pnpm, the install, and figcraft-cli 0.19.0 or later on the PATH
  - run: pnpm tokens:check
  - run: pnpm figma:lint
  - run: pnpm css
  - run: mkdir -p design             # the folder must exist
  - run: pnpm figcraft:file:check
  - run: pnpm figcraft:file
  # then commit design/mini.figcraft, or keep it as the job's artifact
```

What fails, and what passes:

- **`tokens:check`** fails when one of the first six lists of `toghen-query check` has entries, and passes with the three notes ([What `check` lists](#what-check-lists)).
- **To fail on a note too,** such as collisions, read the output of `tokens:check`: a clean list reads `collisions: (none)`, one with entries is a bare `collisions:` with them beneath (`pnpm --silent tokens:check > query.txt && ! grep -qE '^collisions:\s*$' query.txt`).
- **`figcraft:file:check`** fails on a breaking step, as the build after it would, and after a token is deleted, until a person runs `pnpm figcraft:file --prune --allow-breaking`.
- A first-ever `figcraft:file:check` may hold the artboard: the chip its component file would create counts as present (`SKILL.md`, *Dry run first*).

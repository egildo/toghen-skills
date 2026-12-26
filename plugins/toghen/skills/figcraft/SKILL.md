---
name: figcraft
description: Use when Toghen writes into FigCraft, the open-source Rust design app with Figma's model (github storytold/figcraft) — `toghen-figma variables | components | sync | lock` with `--figcraft <port>` or `--figcraft-file <path.figcraft>` — or when reading what such a run left behind (its messages, the `-toghen` divider, `toghen.stamp` layer data, drift, the lock, and what Toghen builds in FigCraft and refuses by name). Covers the pinned file, write-then-bind as Toghen meets it, headless runs in CI, FigCraft libraries (`--library <file.figcraft>`, `lock`, `--use`, keys, preferred values by name, a library collection's mode in `modes`), instance sizes on an artboard, and the few driving essentials a reader needs. For driving FigCraft itself, use `artcraft:figcraft`. Not the Figma plugin of the same name.
license: MIT
compatibility: Documents FigCraft 0.21.0 (app and figcraft-cli), docs tag v0.21.0, through Toghen @toghen/figma 0.3.3; checked 25 and 26 December 2026 with builds of figma 0.3.1, 0.3.2 and 0.3.3 before their release, headless against figcraft-cli 0.21.0 and 0.20.0; one live run into the 0.21.0 app, on 23 December with the build that became figma 0.2.0
metadata:
  documents: figcraft
  version: "0.21.0"
  checked: "2026-12-25"
allowed-tools: Bash(pnpm toghen-figma check *) Read
---

# Toghen into FigCraft

| Pinned | Value | Source |
|---|---|---|
| App | FigCraft 0.21.0 (16 December 2026) | `gh release list -R storytold/figcraft` |
| Command line | `figcraft-cli` 0.21.0; a headless run needs 0.19.0 or later | the same release |
| Docs | tag `v0.21.0` | `docs/` in the repository at the tag, never `main`; `figcraft-cli commands --json` prints the command list |
| Toghen | `@toghen/figma` 0.3.3; what a file built by an older one still shows is in [toghen-target.md](toghen-target.md), *A file an older Toghen built* | `figma/specs.md`, *FigCraft*; `figma/reference.md`, *Into FigCraft*, *Headless*, *Libraries in FigCraft*, *The lock* |
| Checked | 25 and 26 December 2026, headless against `figcraft-cli` 0.21.0 and 0.20.0; what ran, and what was only read, is below | the skills repository's `decisions.md`, and its earlier entries for what older versions did |

A source written `<package>/<file>` is a file of Toghen's repositories, `https://codeberg.org/Toghen/<package>/src/branch/main/<file>`. The `reference.md` meant here is figma's, which is in the npm package too.

What was run, with synthetic files:
- **With the build of figma 0.3.1, before its release:** the refusals and what is planned again, on both versions of FigCraft; on 0.21.0 alone, a slot's limits, a library and a `--use` run, and files built by 0.1.22, 0.2.1 and 0.3.0.
- **With what 0.3.2 changed,** on 0.20.0 alone: the exit codes of a dry run, `lock --dry-run`, the stop beside an enabled library, and a size outside a limit that is a token.
- **With what 0.3.3 changed,** on both: the token document a set records, the stop for a missing `--name`, and the values written in place in a pinned mode.
- **With the build of 0.3.0,** on 24 December: syncs, library, `--use` and `lock` runs, each twice. With 0.2.0 and 0.2.1, from npm: the other hand edits and messages. Both versions of FigCraft gave the same results except where a sentence names one.
- **Live,** one run into the 0.21.0 app, on 23 December, with the build that became 0.2.0. The messages about a tab that moves, the waits and the undo steps were read, not run.

FigCraft runs no Figma plugin, so Toghen reaches it from its command line. It uses FigCraft's own control socket, or a headless `figcraft-cli mcp --headless` with no app. The plans, the dry run, the stamps (what Toghen wrote, kept on what it wrote, so that a later run can tell a hand edit) and the report are the Figma run's; only the reads and the writes are FigCraft's.

**Who owns what.**
- This skill covers Toghen's side: the two flags, what a run does, libraries, what it builds and refuses, and how to read what it leaves.
- The app itself belongs to `artcraft:figcraft` (marketplace `egildo/skills`): driving FigCraft, its commands and fields, and its traps. That skill is pinned on its own and may describe another version: where the two differ, go by the pin that matches `figcraft-cli --version`.
- The commands of a whole pipeline and their order belong to `toghen:pipeline`.

**In this file:** [Safety](#safety) · [Driving essentials](#driving-essentials) · [What a run does](#what-a-run-does) · [Libraries](#libraries) · [Write, then bind](#write-then-bind) · [Stamps and drift](#stamps-drift-and-the-toghen-divider) · [Built and refused](#built-and-refused) · [When FigCraft or Toghen moves](#when-figcraft-or-toghen-moves)

## Safety

- **`--figcraft` writes into the file the app shows when the run starts.** Before running, make sure that file is the target. Never let it be a file the person has open for other work unless they said so.
- **One program per FigCraft instance.** Toghen pins its file in every batch, so its own writes land where they should. But another agent's unpinned commands then go to whatever tab Toghen brought forward. Run Toghen against an instance nobody else is driving, or a second instance on its own port.
- **Never quit or restart the person's instance.** It may hold unsaved work. Start a second one, on macOS:

  ```sh
  open -n -a FigCraft --args --control 7979 --fresh    # elsewhere: figcraft --control 7979 --fresh
  ```

  - `-n` starts a new instance, since one already open ignores the port.
  - `--fresh` keeps it from reopening the files the person had open, into which a run would write (*documented* from 0.20.0).
  - Then open or create the target file, and check its name in the run's first line, `Writing into "<file>" …`.
  - The second instance keeps its windows and tabs in the person's preferences, so their next start may reopen those instead of their own. To keep it apart, give the app (`open --env …`) and the run the same `FIGCRAFT_CONFIG_DIR=<scratch folder>` (*documented*, not run).
- **Do not edit Toghen's data by hand:** the `-toghen` divider page, a layer's `toghen.stamp`, a layer's `toghen.unreported`. A lost record is not an error, but the next run becomes a first run.
- **Nobody edits variables or styles while a run writes.** The run reads them back once, after its last write, and stamps what it finds: a value a person changed meanwhile is taken for Toghen's, and never reported as drift (a value changed by hand).
- **Dry-run first.** `--dry-run` writes nothing and saves nothing, headless included, and exits 1 where the real run would stop.
- **Every command here but `pnpm toghen-figma check` asks the person first,** a dry run and `figcraft-cli` included, and that is meant. An unattended agent needs a permission of its own (`toghen:pipeline`, `commands.md`, *A CI job*).
- **`--library` saves the library file, live too.** The run publishes the library and saves it at its path, since FigCraft shows a library to other files only once it is saved. Name a library file that is the run's to save.

## Driving essentials

Enough to follow a run and check its result. The full material, with the field table, is in `artcraft:figcraft`.

**The ways in.**
- **The control socket.** The app started with `--control <port>` listens on 127.0.0.1 only. It takes one JSON object per line: `{"id", "method", "params"}`, answered by `{"id", "ok", "result" | "error"}`.
  - `engine.execute {command, params}` runs any command; `engine.commands` lists them all, with a doc of their parameters. A parameter the doc does not list is refused, naming it.
  - A connection's first request also carries `"token"`, or FigCraft answers it with an error and ends the connection. Each launch writes its token to `<settings folder>/control/<port>.token`, unless `FIGCRAFT_CONTROL_TOKEN` sets it. It is a secret: never print it, and never write it into a script, a file or a message.
- **MCP.** `figcraft-cli mcp --headless` is a long session with no window. It takes `--automation-read-root` and `--automation-write-root`, the folders it may read and write, and does not start without both.
  - Pass `--headless` always. Without it, where the person lets agents use FigCraft (*Preferences › AI agents…*, off by default), `mcp` goes to the open app, and by default starts it when it is closed; else it is headless (*documented*). `--attach <port>` wraps the control socket, and is deprecated.
  - In a session, `run_command {command, params}` runs the same commands, `open_file` and `save_file` handle the file.
  - An MCP call is an agent's, so `doc.list` gives it each file's `id` and name and no `path`; over the socket, a call that names no `agent` gets the paths.
- **One-shot scripts.** `figcraft-cli run <script> [--in f] [--out f]` is all-or-nothing: a step that fails takes back the document's edits and skips the save. The script holds `{"command", "params"}` objects, in a JSON array or one a line. To save over the file it reads, name it in both and add `--in-place`; without it the run is refused, exit 2. Toghen does not use it.

**Versions.** Keep the app and `figcraft-cli` on one version, 0.21.0 or later where the tokens hold a `cubicBezier`. On macOS the app carries its own: `FIGCRAFT_CLI=/Applications/FigCraft.app/Contents/MacOS/figcraft-cli` runs headless on the app's version, whatever is on the PATH. **FigCraft 0.20.0 cannot open a file that holds an easing:** ``not a valid FigCraft file: unknown variant `easing`, expected one of `color`, `number`, `string`, `boolean` ``. Toghen writes one from 0.21.0 on, and with 0.20.0 skips the token (`unsupported token type cubicBezier`). To go back, take the tokens out and run once on 0.21.0 with `--prune --allow-breaking`.

**The pinned batch.** A command acts on the tab the window shows, never on a file it names, and tabs move. Every Toghen write is one request:

```json
{"command": "command.batch", "params": {"label": "<operation>", "commands": [
  {"command": "doc.switch", "params": {"index": <the target's tab>}},
  {"command": "command.batch", "params": {"commands": [<the steps>]}},
  {"command": "doc.list", "params": {}}]}}
```

Over the socket it also names the `window`. One batch is one undo step, rolled back whole when a step fails. `{"$step": n}` in a step's params is the `id` step n returned, counted within its own `command.batch`.

**Reading back.** The `node.get` command reads one level of children, or as many as a `depth` says (64 at most; 0 for the layer alone). 0.20.0 refuses a `depth` there: ``unknown parameter `depth` ``. Layer data reads back as `pluginData: {"toghen.stamp": "…"}`. To look at a run's result yourself, run the commands in a batch pinned to the file, as above. Headless, a script does: `figcraft-cli run look.json --in design/app.figcraft`, with `page.list`, `variable.list`, `style.list`, or `node.get` on a page's id.

## What a run does

**`--figcraft <port>`, live.**
- **It finds the control token itself:** `FIGCRAFT_CONTROL_TOKEN` when it holds 32 characters or more, else the file the app wrote for that port (`reference.md`, *Into FigCraft*, has the folders). It never prints it, and nobody else needs to read it.
- With no token found it stops before it reads the file, exit 1: ``FigCraft closed the connection: this FigCraft control channel needs its token: send `"token"` with the first request, …``. The app then keeps its settings elsewhere: give the run the `FIGCRAFT_CONFIG_DIR` or `FIGCRAFT_CONTROL_DIR` the app was started with. A wrong token stops it too: unset a `FIGCRAFT_CONTROL_TOKEN` left from another launch.
- It prints `Writing into "<file>" in FigCraft on port <port>.` and pins that file: its tab's index, and the file by the `id` `doc.list` gives it, or by its name and path where it gives none.
- Someone looking at another tab during the run sees the target come back, and the write still lands in it.
- If a tab before the target closes, the target moves and the run stops: `FigCraft no longer has "<file>" at the tab it was in …`. The step it was on may have gone into the file now at that index; undo it there.
- Nothing listening on the port stops the run with exit 1: `Nothing answered on 127.0.0.1:<port>: … Start FigCraft with --control <port>.`
- The person saves the file.

**`--figcraft-file <path.figcraft>`, headless.**
- It starts `figcraft-cli mcp --headless`: the binary named by `FIGCRAFT_CLI`, else the one on the PATH. A version below 0.19.0 stops the run before anything is opened. A CLI that refuses to start has its whole error printed: `<cli> mcp ended (exit <n>): …`.
- It lets FigCraft read and write only in the folders that hold the target, the `--library` and each `--use`, and the files behind their links. A library the target already uses and the run does not name may lie outside: it is left as it is. A wrapper that adds the folder flags or `--headless` again stops the run: remove it.
- It prints `Writing into <path> headless, with figcraft-cli <version>.`
- It opens the file, or starts a new one when the path has none. A folder that does not exist, or a link that leads to no file, stops the run before it starts.
- **It gives up on a silent session.** `initialize` is waited for 60 s, every later request 10 minutes; then the run stops, exit 1: `<cli> mcp did not answer <command> within <s> s, so the session was stopped`.
- **It saves whole or not at all.** `Saved <path>.` comes only after every step and the stamps. A run that stops after `Writing into …` says `<path> was not saved: the run did not complete.`, exits 1, and leaves the file on disk as it was. A dry run never saves, and does not say so when it stops.
- An app that has the file open loads the saved one by itself, unless its tab holds unsaved edits (*documented*, 0.21.0). Ask the person to save or drop those first.
- **Fonts are the machine's.** `FIGCRAFT_NO_SYSTEM_FONTS=1` in the environment narrows them to FigCraft's own on every machine. A text style naming a system family then takes the next family of its list (`"mini.type.label" uses "Inter": "Helvetica Neue" is not available in Figma.`), or is skipped (`"mini.type.body" has no family Figma can load: "Helvetica Neue" is not available.`).
- This is the CI route: Figma cannot run in CI, but a `.figcraft` file can be synced and committed.

**A dry run of a set** says `<Name> (dry run): N steps · c would create · u would update · d would delete`, the members (the components of a set) a real run would make, write to and delete, then `· b breaking` and `· n drifted` when not zero; `--verbose` adds `patch <member> <address>: <fields>` per patch. An artboard's counts layers: `N steps · c would create · u would update · d would delete`. `N` leaves out a set's re-layout, so an unchanged set and an unchanged artboard both say `0 steps`. So a freshness check in CI can read `0 would update`.

**Large files.** For a check that must answer in seconds, `--skip-unchanged` leaves alone each set and artboard whose inputs are as the last real run stamped them (`unchanged, its fingerprint the same; not read`), and does not see hand edits there. Measured with a synthetic file of 9,680 layers in 80 artboards on 0.21.0: a build 17 s, a dry run 6 s, 3 s with the flag. A first sync of variables is slower, and slower for each as the file grows: 2,850 variables and 80 styles took 197 s on 0.21.0 and 92 s on 0.20.0 (`figma/decisions.md`, 23 December 2026). A second run plans nothing, in seconds.

**One operation, one batch.** A variable with its scopes, a style with its bindings, or a whole new component set lands as one undo step, or not at all. The last step of a run is *Toghen stamps*.

## Libraries

A FigCraft library is a `.figcraft` file, published, and enabled in another file by its path. Everything is local: the run calls no server. Toghen keeps the same model as in Figma (a library file, a target that uses it, a lock in the target), and the run does the steps a person does in Figma.

**The library run.** `--library` names the library's file; the target is the file FigCraft shows, or the `--figcraft-file`:

```sh
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft 7979 --library design/kit.figcraft
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft-file design/app.figcraft --library design/kit.figcraft
```

1. **Both files are pinned.** Live, the library is used in its tab if open, else opened in a tab and left open. Headless, both files are open in one `figcraft-cli mcp` session. A library file that does not exist yet is made. A target that is the library itself stops the run.
2. **The build goes into the library**: variables, styles, component files, as any run.
3. **The library is published** (`library.publish`, local) **and saved** at its path. With nothing new since its last version it is only saved: `The library <path> is already published as version <n>: nothing to publish.` A hand edit in the library that the run keeps, as drift, is published with the rest.
4. **In the target:** the library is enabled (`library.add`, which also re-points a moved file: the library's id lives in its file), that library's updates are accepted and no other's, and the target's lock is written from the target's own listing of it (`library.list {assets}`).
5. **The target is saved last**, headless, only when everything before completed. Live, the person saves it.

- **A dry run** builds, publishes, enables and accepts nothing. It says whether the target has the library enabled and what updates wait. It finds the library by the id the target's lock holds, so one that moved reads `Dry run: "<target>" has the library at <old path>; a run would point it at <path>.`
- **A failed build publishes nothing** and leaves the target untouched.
- **`lock`** does step 4 alone: `pnpm toghen-figma lock design/kit.figcraft --figcraft-file design/app.figcraft`. Use it after publishing by hand. It takes `--dry-run`, which exits 1 where the target has the library enabled and FigCraft cannot read its file. A file that does not exist stops both: `lock <path>: there is no file <absolute path>; nothing was written`.
- **`--prune` with `--library`** removes from the library the sets no file declares and the variables and styles no token has any more, which other files may use: their locks keep the keys until their next `lock` or `--use` run.

**The lock in FigCraft** has the shape of Figma's (`reference.md`, *The lock*), kept in the record on the `-toghen` divider. Its entry is keyed by the library file's name without `.figcraft` (`kit`), and holds the library's `id`, and no path, beside the components, styles and variables. Every run is given the path again. FigCraft's own link to the library, in the same file, stays absolute.

**Keys** are `<library id>:<asset id>`: sixteen hex digits, then the library's own id for the asset (a node id, `VariableID:n`, `S:n`). A `(key)` in a component file is accepted in FigCraft only in that form; a Figma key is refused by name. A file meant for both targets names components by name.

**A run into a file that uses libraries.** `--use <library.figcraft>`, repeatable, on `components` and `sync`, declares the libraries the component and artboard files may take names from: components, tokens' variables, text and effect styles, through the target's lock.

```sh
pnpm toghen-figma components docs/*.artboard.kdl --resolver tokens/mini.resolver.json --input docs/chip.data.json --figcraft-file design/app.figcraft --use design/kit.figcraft
```

- Before resolving, the run enables each library and refreshes its lock entry, without accepting updates. A dry run does neither, and resolves through the lock as it is.
- A file that does not exist stops the run before it starts, a dry run too: `--use <path>: there is no file <absolute path>; nothing was written`.
- A name in the file and in a declared library stops the build. Without `--use`, every name is found in the file, as before.
- `--use` and `--library` together are refused.
- **Do not sync the library's own tokens into the file that uses it.** Change them with `--library`, and build the file's own components and artboards with `components … --use`.
  - Once the file holds a variable taken from the library, `variables` or `sync` without `--library` stops, a dry run too: `This file uses a library that has collections named "mini", … and FigCraft keeps one collection of a name in a file. …`
  - Before that, with the library only enabled, it stops too: `This file has enabled the library "kit", which already has "mini/palette/white", … A sync would make them here a second time, …`. A library FigCraft cannot read, as one in a folder a headless run does not name, is answered from the lock; where that has none of the names, the run warns and goes on.

**Copies.** What a file takes from a library is a read-only copy: variables, collections and styles under the library's id as a prefix, components on no page. Toghen never reads a copy as the file's own.

**FigCraft's UI kit.** From 0.21.0 `library.list` shows a built-in library, `builtin:ui-kit`, beside the file's own. What a person takes from it is a copy like any other, and a component of the same name as one of its (`Card`) builds beside it. `--library`, `--use` and `lock` take a `.figcraft` file, never the kit: `--use takes the library's .figcraft file with --figcraft or --figcraft-file; got builtin:ui-kit`.

**The relink.** When a library makes a component again (a new asset under the same name), FigCraft keeps the old copy and lists no update. The next `--use` run swaps each instance Toghen made to the new one: a `swap <layer>` line in an artboard's plan, a dry run included. A person's instances are left on the old copy.

**A library collection's mode.** `modes <collection>=<mode>` in a component or artboard file may name a collection of a `--use` library, found by the lock's variable ids. The run pins it with `library.setVariableMode`, which copies the collection in, linked and read-only. A dry run resolves through the lock as it is, so lock the library before one, and it does not check the mode's name. A mode the collection lacks stops the real run, exit 1, with nothing saved: ``invalid parameters for `library.setVariableMode`: step 8: no such mode; this batch pinned a library collection's mode at modes theme=dusk (line 4)``. Figma refuses the same pin until it is measured there.

**Not built:** team libraries on a `figcraft-server` (`library.publishToServer`, share links). A share link to `--library`, `--use` or `lock` is refused before anything runs.

## Write, then bind

FigCraft unhooks a variable when another plain value is written to the bound field, so Toghen writes every value first and binds after. Where FigCraft keeps the variable instead (a value equal to the one it shows, a list of effects or layout grids written again), Toghen lets it go itself when the file no longer names it.

- **Lists with parts are written whole, then each part bound.** That covers the four corners, the four stroke sides, paints, `effects` and `grids`, for example `fills/0/stops/1/color`, `effects/0/radius`, `layoutGrids/0/gutter`.
- **A corner of its own.** Writing the four corners unhooks them all. So a layer with a corner of its own has them written as a list and each corner bound, never `cornerRadius`.
- **A side of its own.** Writing a side unhooks every side binding and a bound `strokeWeight`. So a layer with a side of its own binds each side, never `strokeWeight`.
- **A patch to one corner or side** writes again every corner, or every side, that the file declares.
- **Paints.** A paint goes out with a stand-in colour, then its colour is bound. FigCraft paints the variable's own alpha and multiplies it by the paint's opacity, so Toghen writes no opacity beside a bound colour.
  - **A file built by figma 0.1.22 or earlier** still has that opacity: a colour at 0.4 shows at 0.16. The next run takes it away. Where the colour's alpha changed since, the run reports drift instead, and `--overwrite-drift` settles it.

## Stamps, drift, and the `-toghen` divider

- **Variables and styles hold no data in FigCraft.** Their stamps live together in the page data of a divider page named `-toghen`, under the key `toghen`, keyed by object id.
  - FigCraft shows the divider as a line in the pages list and never opens it.
  - It is found by its data, so renaming or moving it changes nothing.
  - The first run that writes makes it; a dry run makes nothing.
- **A layer keeps its own stamp** in its layer data, `toghen.stamp`. A set, a member, an artboard and each layer Toghen made carry one.
- **What FigCraft does not report** is kept beside the stamp in `toghen.unreported`, as the file declares it. A hand change to these is not seen:
  - normal against pass-through;
  - corner smoothing on square corners;
  - constraints where they do nothing, as on a layer in an auto layout's flow;
  - a stroke's weight, sides, align, join, cap and dashes on a layer with no stroke;
  - the grid cell, and the alignment in it, of a child that is hidden or absolute.
- **Ids can come back.** FigCraft reuses variable and style ids (the highest in use plus one), so each record entry notes what it was written on. An entry that no longer matches is dropped. Node ids never come back.
- **A bound paint's opacity is compared too:** one set by hand is drift on `"fills"`. One equal to the colour's own alpha is taken away with no word, as an old run's.
- **A slot's limits** are read from FigCraft from 0.21.0. For 0.20.0, which takes none, they are kept in `toghen.unreported`, and a run on 0.21.0 writes them. A slot's description is always kept there: a hand change to it is not seen.
- **Drift.** A value changed by hand is drift: kept, and reported on every run as `"<field>" was changed in Figma since Toghen wrote it, and was left as it is`. The wording names Figma in both targets. It covers a layer's wiring to a property, its pinned modes, a line's cap and an exposed instance too. `--overwrite-drift` writes over it.
- **Not drift, and written over:** a variable's or a style's name, and a set's description. The last two get a `warning:`; a variable is only counted (`· 1 renames`). 0.20.0 does not report a set's description, so nothing is said there.
- **A layout changed by hand is kept,** and a file that then adds what only its own layout holds (a padding, a place in a grid) stops the build of that set, naming the layer: put the layout back, or `--overwrite-drift`.
- **Layers placed by constraints** (`STRETCH`, `SCALE`, `MAX`, `CENTER`) go back to the file's place when a run resizes their frame. A frame resized earlier in the run, by a new value of a variable or a nested component, still makes them read as drift: `--overwrite-drift` settles it.
- **A lost record** (the divider deleted, the *Toghen stamps* step undone, a killed run) makes the next run a first run, which adopts existing objects by name.
- **An unchanged source plans nothing and writes nothing:** `0 steps · 0 created · 0 updated · 0 deleted`, `Variable plan: 0 creates · 0 updates · <n> skips (<n> unchanged)`. Headless, the file stays byte for byte the same. A target's bytes change where a `--library` run follows a `--use` or `lock` run, or the other way: its lock says which of the two wrote it. What is planned again all the same:
  - after an earlier figma, once: [toghen-target.md](toghen-target.md), *A file an older Toghen built*;
  - on the second run alone: a frame that hugs across its flow, whose first layer fills it (`layoutSizingVertical` of the frame);
  - on every run, though `check` and the build pass them. Change the file:
    - a text with `textAutoResize` and a `minWidth` or a `maxWidth`, by how long its words are: `WIDTH_AND_HEIGHT` where the limit sets the width, `HEIGHT` beside `layoutSizingHorizontal=HUG` where the words do;
    - a `fontSize` below 1;
    - an instance that follows an `INSTANCE_SWAP` property, with a `set` text equal to a component's name.

  Anything else is a FigCraft change worth reporting.

## Built and refused

**Built:**
- **Variables:** collections, modes, aliases, scopes and Web code syntax. Colours, numbers, strings and booleans; a `duration` as a number of milliseconds, offered to every field unless `figma.scopes` narrows it; a `cubicBezier` as an easing, from 0.21.0. A `transition` is skipped. A token whose `figma.scopes` names `COLOR_OPACITY` is skipped, since FigCraft has no such scope. Live, the run asks the app for its commands to learn whether it takes easings; that was not run.
- **Styles:**
  - text styles with family, style, size, line height, letter spacing and weight bound, in the family's face at the token's `fontWeight`. A bound weight makes FigCraft name the face itself, `Semi Bold` for every family, so Toghen binds it only where the family lists the face and the token has no `fontStyle`;
  - effect styles of drop and inner shadows;
  - paint styles of gradients.
- **Component sets:** members, and variant, boolean, text, instance-swap and slot properties, a slot's limits and settings from 0.21.0; wiring; instances and swaps. A property's new default reaches the instances Toghen made in the file. A member added to an existing set gets the set's properties and its wiring before it joins.
- **Libraries:** a library built, published and saved; enabled and its updates accepted in the target; the lock; components, variables and styles taken from a declared library; the relink; a declared library collection's mode pinned on a frame.
- **Preferred values by name** (`preferred COMPONENT name="…"`, `preferred COMPONENT_SET name="…"`), from the file or a declared library, written as ids.
- **Artboards,** with what fills their instances' slots, and an instance's size: `width`, `height`, the four limits and both sizings, written after its properties and again after a variant switch. In FigCraft a width written on the instance stays through a switch or a swap; without one, a switch gives the new variant's size. A fill axis keeps filling. Writing `width` on a hugging instance fixes that axis, and a bound width wins over `FILL` until it is unbound.
- **Fields:** auto layout and grid layout with tracks, sizing, padding and gaps, corners and per-side strokes, paints with gradients, effects, layout grids, constraints, dashes, blend modes, lines and their caps, text fields and styles, visibility, modes, slots.

**Refused by name before that component is written,** a dry run included. The run says `<file>: was not built: will not build "<component>": nothing was written` (`was not planned:` in a dry run), then one line for each reason. It goes on with the other files, and exits 1. "Nothing" is that component alone: live, the variables, the styles and the other sets of the run are in the file (read in the code, not run live); headless, nothing is saved. So dry-run first. Refused are:
- a component named by a Figma key; FigCraft's keys are `<library id>:<asset id>`;
- preferred values by `key=`, which names a published key: use `name=`;
- `textTruncation`, since FigCraft's truncation is a text's sizing;
- the line cap `TRIANGLE_FILLED`, and the text case `SMALL_CAPS_FORCED`;
- a text or boolean property whose default is a token;
- what FigCraft would keep as something else, so that every run would write it again. `check` passes these, since nothing says Figma does the same:
  - more than two decimals on `width`, `height`, `x`, `y`, `rotation`, `lineHeight` or `letterSpacing`, in a token written there as its value too, such as a unitless line height of 1.33333, read in the modes the layer stands in;
  - `rotation=-180`: write 180;
  - a turned layer that fills one axis and has a `(literal)` size on the other;
  - a layer that fills the axis its frame hugs, beside another, along the flow or in a grid;
  - `maxLines` beside `maxHeight`;
  - a `(literal)` size outside a limit that is a token, `width=(literal)4` under `minWidth="{space.sm}"`, which is 8, on a layer a layout holds. A size that is a token passes;
  - a minimum over its maximum, where one of the two is a token and the other `(literal)`, on any layer. Two tokens pass. A limit that is a token is read in the modes the layer stands in.

**A layout the file drops.** Where a frame or a slot has a layout and its file no longer gives a `layoutMode`, that file is not built, `--overwrite-drift` or not, in Figma as here: write `layoutMode=NONE`, or the layout back. **A dry run says it as a warning, and exits 1:** `warning: member "Lay", layer "Lay": the file no longer gives it a layoutMode, and its layout, HORIZONTAL, would stay; …`.

**What `check` refuses stops the whole run** before anything is written, with `<file>:<line>:<column> …`. Two kinds were built before 0.3.1: a `rotation` past half a turn (270 is written -90), and a text whose sizing denies its `textAutoResize`, such as `HUG` beside `NONE`.

`--library`, `--use` or `lock` given anything but a `.figcraft` file is an argument error before anything runs. Not written, and not said: a property's description; and on 0.20.0 a slot's limits and settings.

**A slot's limits, from 0.21.0.** FigCraft holds an instance's slot to its limits, for a person and for an artboard. The dry run passes; the real run does not build that artboard, exits 1, and headless saves nothing. 0.20.0 builds it. An artboard is stopped where it:
- puts more in than `maxChildren`, puts a frame round a full slot's only layer, or moves a layer out while it puts another in: ``command `instance.create` is not available right now: step 1: the slot "Body" holds at most 1 layer``;
- puts in, under `allowPreferredValuesOnly`, a layer that is no instance of a preferred component: `… "Zap" can't go into the slot "Body": it only takes instances of its preferred components (Dot)`.

[toghen-target.md](toghen-target.md) has every message, the table of what is built, and the reasons.

## When FigCraft or Toghen moves

- **A FigCraft release:**
  1. Check the target against it in a file of your own, under the safety rules.
  2. Diff `figcraft-cli commands --json` against the last list.
  3. Run a sync twice, and a library run and a `--use` run twice: each second run must plan nothing.
  4. Update the pins and the date here.
- **A Toghen release** that changes the target updates *Built and refused* and `toghen-target.md`.
- **The app's own facts** are re-pinned in `artcraft:figcraft`.

# Toghen's FigCraft target, at `@toghen/figma` 0.3.0

What `toghen-figma` does when it writes into FigCraft, as an agent needs it to read a run and to know what will be refused. The commands, their order and the CSS and Figma sides are `toghen:pipeline`'s. The authority is Toghen's own `figma/specs.md` (*FigCraft*) and `reference.md` (*Into FigCraft*, *Headless*, *Libraries in FigCraft*, *The lock*). The messages of a headless run, the libraries, the hand edits and the refusals were run on 24 December 2026 against `figcraft-cli` 0.21.0 and 0.20.0; a tab that moves, the waits and the undo steps are the reference's.

## Two ways in

| Flag | Into | Saved by | Needs |
|---|---|---|---|
| `--figcraft <port>` | the file the app shows when the run starts | the person | the app started with `--control <port>` |
| `--figcraft-file <path.figcraft>` | that file, headless (a new one when the path has none) | the run, once it completed | `figcraft-cli` 0.19.0 or later, from `FIGCRAFT_CLI` or the PATH; the file's folder |

Both go on `variables`, `components` and `sync`, and on `lock`. They exclude each other. With either, `--library` and `--use` take a `.figcraft` file (*Libraries*, below).

- **Over the socket**, the run prints `Writing into "<file>" in FigCraft on port <port>.`
  - It pins that file for every batch: its tab's index, and the file by the `id` `doc.list` gives it, or by its name and path where it gives none.
  - If the file leaves its tab, the operation stops with `FigCraft no longer has "<file>" at the tab it was in …`, and every later request is refused before it is sent.
  - Nothing answering on the port is exit 1: `Nothing answered on 127.0.0.1:<port>: … Start FigCraft with --control <port>.`
  - It sends FigCraft's control token with its first request and never prints it: `FIGCRAFT_CONTROL_TOKEN` when that holds 32 characters or more, else what `<port>.token` holds, in the folder `FIGCRAFT_CONTROL_DIR` names or else in `control/` in FigCraft's settings folder, which `FIGCRAFT_CONFIG_DIR` may name.
  - With no token found it is exit 1, nothing read or written: ``FigCraft closed the connection: this FigCraft control channel needs its token: send `"token"` with the first request, read from the token file the app wrote (docs/control-protocol.md)``. The run looked in another folder than the app wrote to: give it the app's `FIGCRAFT_CONFIG_DIR` or `FIGCRAFT_CONTROL_DIR`.
- **Headless**, the run prints `Writing into <path> headless, with figcraft-cli <version>.`
  - On success it ends with `Saved <path>.`
  - A run that stops after that line saves nothing and says `<path> was not saved: the run did not complete.` The file on disk is as it was.
  - A dry run never saves.
  - The session is `figcraft-cli mcp --headless`, with `--automation-read-root` and `--automation-write-root` for each folder that holds the target, the `--library` or a `--use`. Where one of them is a link, the folder it leads to is given too. FigCraft opens and saves nothing elsewhere. A library the target already uses and the run does not name may lie elsewhere: the run leaves it as it is.
  - A CLI older than 0.19.0 stops before opening anything: `<cli> is <version>: a headless run needs figcraft-cli 0.19.0 or later.`, or `<cli> takes no --headless: …`. One that ends at once has its whole error printed: `<cli> mcp ended (exit <n>): …`. A missing binary says `<cli> was not found: put figcraft-cli on the PATH, or name it with FIGCRAFT_CLI.`
  - A folder that does not exist, for the file or for a `--library` the run builds, stops the run before it reaches FigCraft: `<flag> <path>: the folder <folder> does not exist, so the run could not save the file there; nothing was written`. A link that leads to no file stops it too: `<flag> <path>: a link to a file that does not exist, and FigCraft saves nothing through one; nothing was written`. So does a `--use` or `lock` file that is not there, in a dry run too: `--use <path>: there is no file <absolute path>; nothing was written`.
  - `initialize` is waited for 60 s, every later request 10 minutes. Past that the session and the run stop, exit 1: `<cli> mcp did not answer <command> within <s> s, so the session was stopped`. A line on the child's standard output that is not MCP stops them too: `<cli> mcp wrote what is not MCP on its standard output: "<line>"`.
  - The fonts are the machine's; `FIGCRAFT_NO_SYSTEM_FONTS=1` in the environment reaches the child.

## How a run writes

- **One operation, one `command.batch`**: one undo step in FigCraft, named after the operation, rolled back whole if a step fails.
- **Variables and styles.**
  - Read from `variable.list`, `style.list` and `text.fonts`; library copies (prefixed with the library's id) are left out, styles as variables.
  - Written with the `variable.*` and `style.*` commands.
- **Components and artboards.**
  - Read a level at a time with `page.list` and `node.get`.
  - Written by a component writer, one batch per step.
  - A new set is one batch: members built whole, combined, named, given properties and wired.
  - A member added to an existing set gets the set's properties and its wiring before it joins. A slot added to a set that has members, or renamed there, is given to each.
  - A library's component copies belong to no page, and are never read as the file's own.
  - A new artboard whose instances have slots takes two batches: the frame and its layers, then what fills the slots.
  - An instance's sizing is written after its properties (`instance.setProperties`), and again whenever a step writes them, since a variant switch resizes an instance.
  - Component files run in dependency order, each after the files defining the components it names; artboards last.
- **Write whole, then bind.** Lists with parts (corners, sides, paints, effects, grids) are written whole, then each part is bound.
  - A layer with a corner of its own binds each corner, never `cornerRadius`.
  - A layer with a side of its own binds each side, never `strokeWeight`.

## Libraries

| Command | Library file | Target |
|---|---|---|
| `variables \| components \| sync … --library <library.figcraft>` | built, published (`library.publish`, local), saved | enabled (`library.add`), that library's updates accepted, lock written, then saved last headless |
| `lock <library.figcraft> (--figcraft <port> \| --figcraft-file <target.figcraft>) [--dry-run]` | untouched | enabled, updates accepted, lock written |
| `components \| sync … --use <library.figcraft>…` | untouched | each library enabled and its lock entry refreshed, no update accepted; then the files resolve through the lock, a `modes` collection of the library included |

- **Both files at once.** The library is pinned by its path: `file.open` (headless, `open_file`) opens it or shows its tab, and the `index` it answers is that tab. The file is then known by its `id`. Live, a tab the run opens is left open. Headless, the library is a second document in the same `figcraft-cli mcp` session. A library file that does not exist is made, with no path until the run saves it; one the run made and did not save is closed. The save is checked by what `file.save` answers: a tab gone, or holding another file, by then stops the run with `FigCraft no longer has "<name>" at the tab it was in: it was not saved at <path>.`
- **Order.** The library is published and saved only after its build completed; the target is touched only after that. A failed build publishes nothing and writes no lock. A library with nothing new since its last version is saved and not published: `The library <path> is already published as version <n>: nothing to publish.`
- **A dry run** of `--library` or `lock` builds, publishes, enables and accepts nothing; it reports what the target's `library.updates` lists from that library. It looks the library up by the id the target's lock holds, and by its path where the lock holds none, so a moved library is found where it is enabled: `Dry run: "<target>" has the library at <the path FigCraft lists>; a run would point it at <path>.` A dry run with `--use` neither enables nor refreshes, and resolves through the lock as it is.
- **The lock entry** is keyed by the library file's name without `.figcraft`, and holds `id` beside `components`, `styles` and `variables`, filled from the target's `library.list {assets}`, and no path: every run is given it again. It lives in the root's data, kept in the record on the `-toghen` divider. The id is what makes a moved file the same library: `library.add` with the new path re-points it. FigCraft's own link to the library stays absolute, so a committed target still changes when a run on another machine points it at that machine's folder.
- **Keys** are `<library id>:<asset id>`. A component file's `(key)` is accepted only in that form. Imports go by `library.import` and `library.importVariable`; a library style is applied with `library.applyStyle`. A dry run imports nothing.
- **The relink.** A component the library made again is a new asset, not an update, so the target keeps the old copy. The next `--use` run swaps every instance Toghen made (`swap <layer>` in an artboard's plan, a dry run included) by `instance.swap`. A person's instances, which carry no stamp, are left. FigCraft's `library.swap`, which would move the person's too, is not used.
- **The library's own stamps travel** onto its copies and onto every instance in the target. Toghen never takes them for the target's.
- **A library collection's mode.** A `modes` line naming a collection no local one is named after is looked for among the `--use` libraries, as the one whose variables' ids in the lock begin with `<collection>/`. Found in the file and in a library, or in two libraries, it stops the build naming each. It is written by `library.setVariableMode {library, collection, mode, ids}`, which copies the collection in, linked and read-only, and checks the mode's name; FigCraft's refusal comes back as its own message, then `; this batch pinned a library collection's mode at <what>`. A dry run needs the library locked first, and does not check the mode's name. A mode the collection lacks stops the real run, exit 1, with nothing saved: ``app/dusk.artboard.kdl: was not built: invalid parameters for `library.setVariableMode`: step 8: no such mode; this batch pinned a library collection's mode at modes theme=dusk (line 4)``.
- **FigCraft's UI kit,** built in from 0.21.0 (`builtin:ui-kit` in `library.list`), cannot be named: `--use takes the library's .figcraft file with --figcraft or --figcraft-file; got builtin:ui-kit`. What a person took from it into the file is left alone.
- **Not built:** team libraries (`library.publishToServer`, share links), a library's extended collections.

## The stamps

A stamp is what Toghen wrote, kept on what it wrote, so the next run can tell a hand edit from a change in the source.

- **Variables and styles hold no data in FigCraft.** Their stamps live together in the page data of a divider, `-toghen`, under the key `toghen`, keyed by object id.
  - The divider is found by its data, not its name. A dry run never makes it.
  - The record is written once, at the end of a run or when a run fails partway, as one undo step labelled *Toghen stamps*, and only when the run stamped something. The variables and styles are read back once, after the last write, so a value a person changes during the run is stamped as Toghen's.
- **Layers keep their own stamp** in their layer data, under `toghen.stamp`.
- **What FigCraft does not report** is kept beside the stamp, under `toghen.unreported`, as the file declares it, and answers only where FigCraft's silence says nothing. A hand change to these is not seen:
  - normal against pass-through;
  - corner smoothing on square corners;
  - constraints where they do nothing, as on a layer in an auto layout's flow;
  - `strokeWeight`, the four sides, `strokeAlign`, `strokeJoin`, `strokeCap` and `dashPattern` on a layer with no stroke;
  - `grid` and the two grid alignments of a child that is hidden or absolute.
- **Reused ids.** Since variable and style ids are reused, each record entry notes what it was written on. An entry that no longer matches its object is dropped.
- **A lost record** (the divider deleted, the *Toghen stamps* step undone, a killed run) makes the next run a first run. That run adopts existing objects by name and stamps them.

FigCraft paints a bound variable's value in the layer's mode, alpha included, and multiplies it by the paint's own opacity, so Toghen writes none. An opacity found there is drift, but for one equal to the colour's alpha at the default: figma 0.1.22 and earlier wrote it, and a run takes it away, a person's own of that value too.

With stamps, a value changed by hand is drift: kept, and reported on every run, until `--overwrite-drift` writes over it. The wording names Figma in both targets:
- **On a layer:** `left: member "<m>", layer "<address>": "<field>" was changed in Figma since Toghen wrote it, and was left as it is; pass --overwrite-drift to write the file's value`. The field may be `characters`, `visible` or `component` taken off its property, `modes`, `strokeCap` or `isExposedInstance` too. On an artboard it starts `left: artboard "<name>", layer "<layer>"`, and an instance's property is `"set <property>"`.
- **On a variable or a style:** `drifted: kit.space.sm — Changed in Figma since the last sync (default). Figma no longer holds the value that was written, so this is a local edit — it is left alone rather than overwritten; pass --overwrite-drift to write the document's value.`

What a run does not see:
- **An instance swapped by hand in one member of a set,** where the file takes its component from a property (`component=(property)Icon`): `0 steps`, with `--overwrite-drift` too. So is one that figma 0.2.0 left on the old component when the file named a new default. Delete the instance in that member, and the next run makes it again.
- **A property's old default on some instances.** FigCraft gives an instance its values when it is made. A run that changes a default gives the new one to each instance Toghen made in the same file that shows the old one, a designer's choice of the same value included. The old one stays, and the run says `0 steps`, on the instances in a file that uses the library, and on those a default changed by figma 0.2.1 or earlier had left behind. Give the value on the instance (`set Word="new"`, `set Icon=Dot`), and the next run writes it.
- **A slot's description** changed by hand.

## What it builds

- **Variables:** collections, modes added and removed (never the default), colours, numbers, strings, booleans, durations as numbers of milliseconds, easings from 0.21.0, values per mode, aliases, scopes, Web code syntax, renames, deletes.
- **Styles:**
  - text styles with family, style, size, line height, letter spacing and weight bound, in the family's face at the token's `fontWeight`, spelled as FigCraft lists it; `Regular`, with a warning, when the family lists none. A weight that refers to a token is bound where the family lists its face and the token has no `fontStyle`; `style.list` then gives FigCraft's own name for the face, `Semi Bold`;
  - effect styles with drop and inner shadows;
  - paint styles with gradients.
- **Component sets:**
  - members, and variant, boolean, text, instance-swap and slot properties;
  - wiring of `visible`, `characters` and `mainComponent`;
  - instances with their properties: a token drives a text or boolean property, and a swap goes by component id. An instance that takes its component from a property follows the property to a new default, or to a component deleted and built again, and keeps the variant the file gives it. One whose component changes takes the new component's default where it showed the old one's;
  - preferred values by name, from the file or a declared library, written as ids;
  - instances of a declared library's components, its variables bound and its text and effect styles applied;
  - an axis renamed, members added and deleted, layers added, replaced, moved, patched and deleted.
- **Artboards:** frames of layers and instances, pinned to modes (a `--use` library's collection included), with what fills their instances' slots, and each instance's size (`width`, `height`, the four limits, both sizings).
- **Fields:**
  - auto layout and grid layout with tracks and placement, wrap and content alignment;
  - sizing with min and max, absolute position, padding and gaps;
  - corners and per-side strokes, stroke align, join, cap and dashes;
  - paints with solid colours and gradients, effects, layout grids;
  - constraints, blend modes, opacity, visibility, rotation and position;
  - text fields and text styles, effect styles, explicit modes, slots, exposed instances.

## What it refuses by name

These are refused before anything is written, a dry run included. The run stops with `will not build "<component>": nothing was written` and one line each:

| Refused | The line says | Why |
|---|---|---|
| a component named by a Figma key | `a component named by a Figma key is not built in FigCraft, whose keys are <library id>:<asset id>; name the component, and declare its library with --use` | a Figma key names nothing in FigCraft |
| preferred values by `key=` | `the preferred values of "<property>" name Figma's published keys, which FigCraft does not hold; name the components with name=` | `name=` is resolved through the file or a declared library and written as ids |
| `textTruncation` | `textTruncation is not built in FigCraft, whose truncation is a text's sizing (textAutoResize "truncate"), not Figma's ending` | the two mean different things |
| the line cap `TRIANGLE_FILLED` | `the line cap TRIANGLE_FILLED has no match in FigCraft, whose one triangle is ARROW_EQUILATERAL` | no such cap |
| the text case `SMALL_CAPS_FORCED` | `the text case SMALL_CAPS_FORCED has no match in FigCraft, whose one small caps is SMALL_CAPS` | no such case |
| a text or boolean property whose default is a token | `the default of "<property>" is a token, which FigCraft does not bind to a property yet` | |

No other field of a component file is refused. Layers are never bound by convention, as the plugin does: their bindings come from component and artboard files.

Not written, without a refusal:
- **A property's description:** FigCraft's properties have none.
- **A slot's description:** kept beside the stamp.
- **A slot's settings on 0.20.0.** From 0.21.0 `minChildren`, `maxChildren`, `allowPreferredValuesOnly`, `stretchChildOnInsert` and `displayEmptyByDefault` are written as FigCraft's `minItems`, `maxItems`, `preferredOnly`, `fillItems` and `showEmpty`, and compared. 0.20.0 takes none: they are kept beside the stamp, and the first run on 0.21.0 writes them, its count still `0 steps`.

Skipped in the variable plan, with a line: a `transition`; a `cubicBezier` on 0.20.0; a token whose `figma.scopes` names `COLOR_OPACITY`.

## Reading a run's result in FigCraft

- `doc.list` and `page.list` show the `-toghen` divider beside the pages.
- `node.get` on a set, a member or a layer Toghen made shows `pluginData["toghen.stamp"]`. A layer may also show `toghen.unreported`.
- A second run with no change in the source plans nothing and writes nothing: `0 steps · 0 created · 0 updated · 0 deleted`, `Variable plan: 0 creates · 0 updates · <n> skips (<n> unchanged)`. What is planned again all the same is in SKILL.md, *Stamps, drift, and the `-toghen` divider*.

## Since 0.1.0

Up to 0.1.16, each was reported by a consumer's FigCraft run and reproduced with synthetic files: against `figcraft-cli` 0.10.0 up to 0.1.15, against 0.15.1 for 0.1.16. 0.1.17's came from the review of 23 November 2026; its library fix rests on what `figcraft-cli` 0.18.1 answers headless. 0.1.18's came from the skills' measurement of 25 November 2026. 0.1.21's came from a consumer's run again, and were measured against `figcraft-cli` 0.20.0. 0.2.0's came from the review of December 2026, and 0.2.1's from a patch round on it, both against 0.20.0 and 0.21.0; 0.3.0's from the maintainer's rulings on what that review left open, against the same two (`figma/decisions.md`, 25 October to 24 December 2026).

| Version | What changed | What an agent sees |
|---|---|---|
| 0.1.1 | A frame that hugs an axis every child in its flow fills is refused by the check: FigCraft sets the child back to `FIXED`, so it never settled. An instance set to `HUG` or `FILL` with no size of its own lets its main's bound size go first, since FigCraft keeps a bound size fixed | `FRAME "Face" fills the width of FRAME "Chip", which hugs it: …`; an instance that fills, filling |
| 0.1.2 | A slot's default content, stamped as the component's, is the component's, not the artboard's | No more removals planned for it on every run |
| 0.1.3 | The file is read once a run, and again only where a write reached | A large run in seconds or minutes, not an hour |
| 0.1.4 | An artboard's dry run counts its layers; a new instance whose slot the artboard fills can be added to an artboard that exists | `would create · would update · would delete` |
| 0.1.5 | A dry run takes a library's variable or style already copied into the file, as the real run would | No longer `115 would update` straight after a real run |
| 0.1.6 | `--skip-unchanged`: a fingerprint of what the run would write is stamped on each set and artboard; a run with the flag leaves an unchanged one unread | `unchanged, its fingerprint the same; not read`. A new version reads everything once |
| 0.1.7, 0.1.8 | The design system's sum and its snapshots are built once a run | A skipped set costs milliseconds, not a second, on a large document |
| 0.1.9 | A removed layer takes what it holds in one step; the writer passes over a layer already gone | A run that removes a frame with layers in it no longer stops on `no such node` |
| 0.1.10 | `--prune`; and the removals at the end of a run reach the file | Before 0.1.10, a stray the end of a run reported `removed` stayed in the file: the next run with `--allow-breaking` removes it |
| 0.1.11 | A guard written with no body by a part key's name is supplied; a token named outright that some members' parts replace is warned of | `warning: {…} names the rest's variable, which a member's parts replace: …` |
| 0.1.12 | A `SLOT` built into FigCraft no longer keeps the white fill a new frame starts with | A slot built before keeps its white until it is cleared by hand or the set is rebuilt |
| 0.1.13 | `textAlignHorizontal`, `textAlignVertical`, `textCase` and `textDecoration` reach FigCraft | Before, none was written, and every run planned the same patch again |
| 0.1.14 | A member binds the variable that carries what the precedence picks, folded parts included | A member whose folded part wins a tie binds that part's variable, and draws what the stylesheet draws |
| 0.1.15 | The stamp records the variables each field bound; a field whose variable the sync removed is written as moved, not kept as drift. A set's summary counts its drift | `· 3 drifted` on the summary line. A stamp from before needs one run with `--overwrite-drift` |
| 0.1.16 | The stamps are read with no `depth` | Before 0.1.16, every headless run against `figcraft-cli` 0.15.1 or later stops at reading the stamps: `unknown parameter "depth"` in `node.get` |
| 0.1.17 | A library's tab is the index its opening answers, and a file is known by its `id`. A missing folder stops the run before it starts. A headless session gives up after 60 s on `initialize`, 10 minutes on any other request. A set's dry run counts what it would create and delete. A set or artboard whose update fails loses its fingerprint | Headless `--library` runs against `figcraft-cli` 0.18.1, where before every one failed. `N would create · N would update · N would delete`. The next run reads a failed set or artboard whole, `--skip-unchanged` or not |
| 0.1.18 | The lock keeps a library's id and no path. A path in a message is as typed. A dry run finds a library by the lock's id, and names only the sets the restack would move | `Saved design/app.figcraft.`, not an absolute path. A moved library's dry run says `a run would point it at <path>`. After a real run, the next dry run has no `a run would restack` line |
| 0.1.19 | A first headless run names its new file as later runs do. `lock`'s dry run says what `lock` would do. A set's step count leaves out the re-layout. An entry lib could not read is named once | `Enabled design/kit.figcraft in "app"` on the first run, not `in "Untitled"`. `Dry run: "app" has 0 updates from design/kit.figcraft waiting; a run would accept them, then write the lock.` An unchanged set prints `Chip: 0 steps · 0 created · 0 updated · 0 deleted`, a first build still `1 step`. `the entry document "/…/tokens/nope.resolver.json" could not be read. ENOENT: no such file or directory` |
| 0.1.20 | A file of a list of token files that does not load is named once, on lib 0.2.2 | `the entry's token file "/…/tokens/nope.tokens.json" could not be read. ENOENT: no such file or directory`, where 0.1.19 named it three times |
| 0.1.21 | A headless run passes `--headless` and the folders it may read and write, and needs `figcraft-cli` 0.19.0. A text style takes its family's face at its `fontWeight`, and one whose weight is a reference is written once. A style's field that follows its variable is not drift. One `strokeWeight` or `cornerRadius` lets a layer's own sides or corners go. `--verbose` names the styles a plan writes | Runs against `figcraft-cli` 0.20.0, where before every one stopped. `"mini.type.label.fontWeight" is 500, and "Inter" has no face of that weight listed, so the style is "Regular".` `update mini.type.label: fontSize, fontSize binding`. An effect style stamped before reads as drift once more, until it is written |
| 0.1.22 | A text style's weight is bound to its variable. A collection name a library has taken stops the plan, the dry run included | `bound.fontWeight` in `style.list`; a style an earlier version wrote is written once more, `update <path>: fontWeight binding`. `This file uses a library that has a collection named "mini", and FigCraft keeps one collection of a name in a file. …`, where the run failed on `a collection named … already exists` after a clean dry run |
| 0.2.0 | A live run sends the control token. Wiring, pinned modes, a line's cap, an exposed instance and a cleared text field are read from FigCraft. No opacity is written beside a bound colour. One run gives the file's layer order. `textAlignVertical=CENTER` builds; `SMALL_CAPS_FORCED` is refused. A library with nothing new is not published again. A plan counts its renames | `--figcraft` reaches FigCraft 0.19.0 and later, where every live run of 0.1.22 stopped at the token. The first run may report old hand changes as drift: `left: member "Tone=calm", layer "Mark": "visible" was changed in Figma …`. It may write a stroke's weight or a corner radius once: `patch Tone=calm Card: cornerRadius, strokeWeight`. `The library design/kit.figcraft is already published as version 1: nothing to publish.` `Variable plan: 0 creates · 0 updates · 13 skips (13 unchanged) · 1 renames` |
| 0.2.1 | An instance that takes its component from a property is relinked, and keeps its variant. The alpha that 0.1.22 or earlier painted twice is taken back; another opacity beside a bound colour is drift. The collection a removed modifier or axis leaves no longer stops the component files. A style whose variable was changed by hand is not written. A computed value that a context changes is warned of. A `--use` file that is not there stops the run at its start, and a headless run stopped by a document that does not load, or by a `--use` library that does not open, says that the file was not saved | On an older file, once: `Chip: 1 step · 0 created · 1 updated · 0 deleted`. `warning: "Kit.bg.mixed" is computed from "Kit.bg.base", which has another value in theme=night. …` on every run. `--use lib/kit.figcraft: there is no file …`. In a dry run with `--use`, `library "kit" is declared, and the lock holds nothing for it: …` after the names not found |
| 0.3.0 | **Breaks:** a value computed over what one modifier changes moves to that modifier's collection; a file built before needs one run with `--allow-breaking`. A file that gains an easing cannot be opened by FigCraft 0.20.0. Also new: durations and easings; `--prune` for variables and styles; a slot's limits; a new default reaches the instances of the file; a layer placed by constraints goes back to its place; a style's name and a set's description are the file's. A change that does not fit a layout changed by hand stops the build. More pairs of fields that never settled are refused by `check`. `lock --dry-run` refuses a file that is not there | `breaking: "bg/mixed" moves from "Kit" to "theme"; the old variable is removed.` `note: 1 variable is left over: …`. `warning: Kit.text.lead — The style of "Kit.text.lead" was renamed "Intro" in Figma; it is named "text/lead" again.` `warning: the description of "Panel" is not the file's; …`. A slot's limits in a set built before are written with no word: `0 steps` |

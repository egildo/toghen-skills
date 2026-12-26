# Messages a run prints, and what to do

To find a line, search this file for the words between its names, such as `is ambiguous, it matches` or `names no variable: looked for`; names, numbers and paths vary, and stand in `<angle brackets>` or as an example's.

*Pinned to `@toghen/figma` 0.3.3, `@toghen/lib` and `@toghen/postcss` 0.4.3 and `@toghen/query` 0.4.2, checked 25 December 2026, and what the newer versions changed the day after. Not run, read in the code: Figma's lines and pairing, a live run's, and in FigCraft the fonts, the effects and paints not translated, the stamps not written and a lost tab. What was run and against which build: the skills repository's [decisions.md](https://codeberg.org/Toghen/skills/src/branch/main/decisions.md). Sources: `figma/cli/*.ts`, `figma/main/components/resolve.ts`, `figma/main/engines/styleSyncEngine.ts`, `figma/reference.md`, `lib/reference.md` (*load*), `query/guide.md`, `postcss/reference.md` (*Messages*).*

In this file: [Arguments and files](#arguments-and-files) · [Pairing](#pairing-figma) · [The check](#the-check-check-and-step-3-of-every-run) · [Variables and styles](#variables-and-styles) · [Components and artboards](#components-and-artboards) · [FigCraft](#figcraft-live-and-headless) · [Libraries](#libraries) · [CSS](#css-toghen-postcss) · [`toghen-query`](#toghen-query)

Problems go to standard error, plans and reports to standard output. A message that ends a run is marked **stops**.

A `<path>` someone typed (an entry, a `.kdl` file, `--overrides`, `--input`, `--figcraft-file`, `--library`, `--use`) is printed as typed, so a line reads the same on every machine. A path nobody typed is printed as it is, often absolute: a folder the run derives from a typed path, a location lib names, a path FigCraft lists.

## Arguments and files

A wrong argument prints its line first, then the whole usage: read the first line, not the last.

| Message | Meaning | Do |
|---|---|---|
| `no entry given: a resolver document or token files (.json)` **stops** | No `.json` argument | Add the entry |
| `components takes the design system with --resolver; <x> is not a component file` **stops** | A `.json` given to `components` | `--resolver <x>`, or use `sync` |
| `variables takes the entry and nothing else; sync runs component files too` **stops** | `.kdl` given to `variables` | Use `sync` |
| `no component file given; variables syncs the tokens alone` **stops** | `sync` with no `.kdl` | Use `variables`, or add files |
| `--input is read only when an artboard file (<name>.artboard.kdl) is among the files; none is` **stops** | | Drop `--input`, or add the artboard |
| `--library takes the library's .figcraft file with --figcraft or --figcraft-file; got <x>` / the same with `--use` or `lock` **stops** | In FigCraft a library is its `.figcraft` file | Name the file |
| `--library <x> names a team library on a figcraft-server, which reaches outside this machine and is not built: name a .figcraft file` / the same with `--use` or `lock` **stops** | A share link; team libraries are not built | Name a `.figcraft` file |
| `--use and --library do not go together: --library runs the files into the library, --use runs them into a file that uses libraries` **stops** | | Two runs: the library first, then the file that uses it |
| `lock takes the library's .figcraft file, and nothing else` / `lock takes the library's name, as Figma names it, and nothing else` **stops** | | One library per `lock` |
| `lock --dry-run is FigCraft's: in Figma, lock writes nothing a dry run could hold back` **stops** | | Drop `--dry-run` |
| `--figcraft and --figcraft-file do not go together: …` **stops** | | Choose the app or the file |
| `--figcraft-file takes a .figcraft file, which the run saves; got <path>` **stops** | | Use a `.figcraft` path |
| `unknown option <flag> for <command>` / `<flag> needs a value` / `unknown command <x>` / `no command given` **stops** | | Fix the arguments |
| `--figcraft takes the port FigCraft's control socket listens on, a number; got <x>` **stops** | | Give the port |
| `<file> is a blueprint, the component and artboard files of one page in one document, and no command reads one: the plugin's Build pane keeps it, checks it and lists what it needs; give each component and artboard as its own file` **stops** | A `.blueprint.kdl` given to any command that reads files | As it says |
| `no component file given` **stops** | `check`, `members` or `components` with no `.kdl` | Add the files |
| `<entry>: --overrides <file> cannot be read as JSON: …` / `… must hold one JSON object: …` **stops** | | Fix the map |
| `<file> cannot be read: <reason>` **stops** | Node's reason, such as `ENOENT: no such file or directory`, without Node's copy of the path | Fix the path; paths are relative to the directory the command runs in (`commands.md`, *How to call it*) |
| `the component files name each other in a cycle, so none of them can be built first: a.component.kdl → b.component.kdl → a.component.kdl; nothing was written` **stops** | Files run in dependency order, and these cannot. Only a run says so: `check` passes them | Take one of the instances out |
| `the entry document "<location>" could not be read. <reason>` / `… is not JSON. <reason>`, and `the entry's token file "<location>" …` for one of a list of token files **stops** | lib's line alone, which names the file once: `<location>` is the absolute path lib read. Any other load error starts with the entry as typed, `<entry>: <message>`, and so does each of an `--input` document | Fix the path, or the JSON |
| `<entry>: "<location>" is a resolver document with no "resolutionOrder" array. A resolver document has no "resolutionorder": is it misspelt?` **stops** | The key is missing, or misspelt | Fix the key |
| `<entry>: The "sources" of set "<s>" in "<file>" must be an array.` / `… The "contexts" of modifier "<m>" in "<file>" must be an object.` **stops** | A set with no `sources`, or a modifier with no `contexts`: often a misspelt key. Asked also of a set nothing names | Fix the key; a set meant to be empty is `"sources": []` |
| `<entry>: The "sources" of set "<s>" in "<file>" must hold objects only, got "a.tokens.json".` **stops** | A path where a reference was meant | `{ "$ref": "a.tokens.json" }` |
| `Modifier "<m>" declares no default context. …` **stops** | | Give the modifier a `default` |
| `Modifier "<m>" has only one context, which is equivalent to a set. Use a set instead, or add more contexts.` **stops** | | Keep two contexts, or make it a set. For a file already built, see `Collection "<c>" holds variables …`, under *Variables and styles* |
| `Modifier "theme" has the contexts "night" and "Night", which differ only in case. An input names either in any case, so rename one.` (or two modifiers) **stops** | | Rename one |
| `Invalid name "1.5" in "space": a dot separates the names of a path. Write "1_5", in the references to it too.` **stops** | A dot in a token's or a group's name | As it says. In a file already built the variable gets a new name: a dry run shows what is left over |
| `"small": $extends "{nope}" names nothing in the document.` **stops** | A `$extends`, or a `$ref` in place of a token or group, that leads nowhere. It points into the same tokens, never to a file | Fix it |
| `Token "mini.shadow.card" (mode "light/regular"): offsetX, offsetY and blur are required.` **stops** | A composite with a member missing. A context's `$value` replaces the one beneath it whole | Give all its members in that context |
| `Cannot add 'color.ink.soft': 'color.ink' is already a token, so it cannot also be a group.` **stops** | A token inside a token, also where one context alone makes the two meet | Rename one, such as `color.ink.base` |
| `Token "mini.color.page" (mode "light/regular"): hex must be '#' and six hex digits, got "#fff".` **stops** | The `hex` of a colour written as an object | Write six digits |
| `Token "mini.font.body" (mode "light/regular"): fontFamily "'70s Retro" has a quote that is not closed.` **stops** | | Write the family as an array, `["'70s Retro"]` |
| `Token "mini.color.page" (mode "light/regular"): '<value>' cannot be computed: <reason>` **stops** | A value only an element can give ([values.md](values.md)). Reached through a reference it is one skip of the plan instead, and `check` refuses a file that names it | Change the value, or give it as a mode |
| `<entry>: $ref "<ref>" in "<file>" …` **stops** | `load` could not follow a reference: a missing or non-JSON file, a pointer to nothing, a cycle | Read the message; it names the reference and its file |
| `<entries>: the token files "<a>", "<b>" share no folder to take a name from; give --name.` **stops** | Their only common folder is the root | Add `--name <n>` |
| `--prune with --allow-breaking needs --name here, and nothing was written: the token files were given with no --name, so the name in use, "tokens", is only that of their folder. Another system whose folder has the same name would count as the same one, and what it built would be removed too. To keep the name in use, pass --name "tokens".` **stops** | A real `variables`, `sync` or `components --resolver` run of token files, one file too, whether or not there is something to remove | Add `--name` with the name it gives. Another name makes it another document |

A `(mode "…")` names the first mode the value is refused in, `default` where the document has no modifiers. A pair, `(mode "density=compact")`, can also name the context the value is written in: lib says so where the document loads, since another modifier covers the value at its default. That mode alone may still resolve. The rows from `Modifier "<m>" declares no default context` to `… cannot be computed` start with `<entry>: ` in `check` and `members`, and with `LOAD_DOCUMENT: ` in a run, where they come after `Writing into …` and, headless, before the line that says what was not saved.

## Pairing (Figma)

| Message | Meaning | Do |
|---|---|---|
| `Pairing code: <XXXX-XXXX>` then `Open the Toghen plugin in the target file, type the code into the Source card at the foot of its Load pane, and press Connect.` then `Waiting for the plugin on ws://localhost:3055…` | The run waits for the plugin, with no limit | Hand the code over: Load pane, Source card at its foot, field *Code from toghen-figma*, **Connect** |
| `In the library file "<n>", enter <code>; in the target file, enter <code>.` | A `--library` run: two codes | Each code into the plugin in its own file |
| `Looking for the plugin paired earlier on ws://localhost:3055…` | A kept code; 3 seconds' grace | Wait |
| `The plugin is paired.` / `Both plugins are paired.` | | Read on |
| `port 3055 is taken: another toghen-figma, or another program, is listening on it. …` **stops** | One run at a time | Stop the other run |
| `5 connections gave a wrong pairing code, so the run stopped. …` **stops** | | Check what else uses port 3055; run again |
| `another plugin window paired with the same code and took the place of the one answering, so its answer will not come` **stops** | A second Toghen window paired with the run's code during the run; the first stops trying | Keep one plugin window per file; run again |
| `the plugin disconnected: it was closed, or Figma lost it` / `the plugin is not connected` **stops** | Earlier writes stay | Reopen the plugin, pair, run again; the next run completes the writes |
| Plugin screen: `Nothing answered on localhost:3055 (tried at <time>). Run toghen-figma; this keeps trying.` | No run is waiting | Start the run |
| Plugin screen: `Convention "fill" has the "variableType" "color", which Figma does not have; the variable types are BOOLEAN, COLOR, EASING, FLOAT, STRING, TIMING.` / `Convention "fill" has the "nodeTypes" name "FRAMES", which no Figma layer has; the layer types are …` | The conventions file has a name that would match nothing, and is not loaded | Write one of the names it lists |
| Plugin screen: `The command line did not accept that code (<time>). Type the one it printed.` | A code from before the plugin closed | Type the code the current run printed |

## The check (`check`, and step 3 of every run)

Each problem is `<file>:<line>:<column> <message>`; a warning is `<file>:<line>:<column> warning: <message>`. Summary: `N files read: no errors` or `N files read: K errors[, M warnings]`. Any error **stops** a run before it writes.

| Message | Do |
|---|---|
| `token {space.xl} is not in the design system "mini"` | Fix the reference or add the token |
| `"width" takes a token reference or a (literal) number of at least 0: a bare 12 would be a number nobody chose, write (literal)12 or a token reference` | Write a token, or `(literal)12` with a comment. The sentence names the field's range, `of at least 0` or `from 0 to 1`, and on a limit (`minWidth` and the rest) `, or #null` |
| `"opacity" takes a token reference or a (literal) number from 0 to 1, not (literal)3` | A literal outside the field's range |
| `"width=#null": a width cannot be cleared; to let the layer size itself, write layoutSizingHorizontal=HUG (or FILL)` | Write the sizing; `#null` is for the four limits |
| `token {chip.hover.backgroundColor} is the "hover" part of "chip.backgroundColor", which is one variable with a mode per "state": name {chip.backgroundColor}; the member pins the mode (a tokens= axis, or modes state=hover)` | Name the token it folds into |
| `FRAME "Chip": "width" is (literal)200 while layoutSizingHorizontal=HUG: a given width is a fixed size; drop one of the two` (or `FILL`, or a text's `textAutoResize`) | Choose one |
| `TEXT "Label": "height" is (literal)20 while layoutSizingHorizontal=HUG: a text that hugs its width hugs its height too; drop one of the two` / `TEXT "Label": layoutSizingVertical=FIXED while textAutoResize=WIDTH_AND_HEIGHT: the text sizes itself there; drop one of the two` | As it says |
| `TEXT "B": layoutSizingHorizontal=FILL while textAutoResize=WIDTH_AND_HEIGHT: a text that takes both sizes from its characters fills nothing; drop one of the two` | As it says. The same for `HUG` beside `NONE` (`a text of a given size hugs nothing`), and for a width of `HUG` beside `HEIGHT` in a layout (`only the height follows the characters, so the width hugs nothing`) |
| `"rotation" takes a number of degrees from -180 to 180, not 270: write -90` | As it says |
| `FRAME "Box": "width" is (literal)50 and "minWidth" is (literal)100: a width is not under its own minimum; change one of the two` (or over its maximum, or a minimum over its maximum) | Change one. Only literals are compared |
| `FRAME "Box" has itemSpacing, but no layoutMode: only a frame with a layout spaces and pads what it holds` (or a padding, an alignment) | Give it a `layoutMode`, or drop the field |
| `FRAME "A" has layoutSizingHorizontal=FILL and layoutPositioning=ABSOLUTE: a layer placed by hand fills nothing; drop one of the two` | As it says |
| `token {motion.fast} is a TIMING variable, but a dimension or opacity needs a FLOAT one` / `token {space.sm} is a FLOAT variable, but a fill or stroke needs a COLOR one` | Bind a token of the field's type. A run into FigCraft says of a duration `token mini.motion.fast in member "…" is a duration, bound to strokeWeight (line 2)` |
| `token {elevation.low} is a shadow, and "fills" takes a color or a gradient` / `text style {space.sm} is a dimension, and "textStyle" takes a typography` | The token's type is none the field takes. Name another token. A run says the same, with `(line N)` |
| `token {edge.dashed} is "dashed", and "dashPattern" takes lengths` | A stroke style that is a keyword has no dashes. Use one with lengths |
| `token {scale.half} is bound to opacity but is not an opacity; declare figma.scopes ["OPACITY"] on it` / `token {fade.half} is an opacity, bound to width` | Declare the scope, or bind a token made for the field. A run says `token <path> in member "…" is bound to …` |
| `token {glow} has no value in <context>, which the file is built from` | Give the token a value at the defaults |
| `FRAME "Chip": "height" is bound to {chip.height} while layoutSizingVertical=HUG: a bound height is a fixed size; write layoutSizingVertical=HUG and drop the height token, or keep the token and drop HUG` | Choose one. Beside a text's `textAutoResize` the sentence ends `or keep the token and write textAutoResize=NONE` (`HEIGHT` for a width) |
| `FRAME "B" has layoutSizingHorizontal=FILL, but its parent "A" has no layout to fill; give "A" a layoutMode, or "B" a size` | As it says |
| `FRAME "A" has layoutSizingHorizontal=HUG, but no layoutMode: a frame hugs what its own layout places` | Give it a `layoutMode`, or a size |
| `token {color.dimmed} is skipped by the sync: <reason>` / `effect style {lift} is skipped by the sync: <reason>` | The sync cannot write it. The reason is the plan's own: `currentColor`, alone or in a colour, a gradient or a shadow; a number written as text (`50%`, `calc(1 + 2)`); a type with no variable (`transition`); a value its type cannot hold; a name another token takes. Fix the token, or bind another |
| `component tokens="{nothing}" names no token and no group of the design system` | Fix the group |
| `FRAME "Face" fills the width of FRAME "Chip", which hugs it: a frame cannot hug children that only fill it; give "Chip" a fixed width, or a child a width of its own` (or `height`; several children: `FRAME "A", FRAME "B" fill …`) | A hugging frame whose every child in its flow fills it has nothing to size it by, and never settles in FigCraft. Do as it says |
| `VARIANT "State" takes its values from the modifier "state", which the design system does not have` | Remove the `(modifier)` axis; states are parts (`figma/guide.md`, *Move a component file off state modifiers*) |
| `… "dark" is a context of the modifier "theme" that Figma does not get, since its figma.include leaves it out` | A context left out of `figma.include` is named in an axis, a guard, `exclude` or `modes` |
| `warning: [Tone=loud] TEXT property "Word" is wired to nothing in this member` | A property that does nothing in some member. Never stops anything; read it |
| `TEXT property "Word" is wired to no layer in any member; a layer wires it with characters=(property)"Word"` | As it says, or drop the property |
| `warning: {chip.color} names the rest's variable, which a member's parts replace: "<member>" selects {<token>}; …. Bind the group with tokens= to follow them, or keep the rest if that is meant` | A token named outright that some members' parts replace. Bind the group with `tokens=`, or keep it if the rest is meant |

The whole list of checks: `figma/component-files.md` (*What is checked*).

## Variables and styles

The plan prints `Variable plan: <c> creates · <u> updates · <s> skips (<n> <cause> · …)[ · modes · renames · scopes · warnings · breaking]`, the causes most frequent first, then one line per row worth reading; `Style plan:` the same.

- **The causes,** in the line's words: `unchanged`, `drifted`, `copies`, `unsupported type`, `refused`, `in a closed collection`, `type conflict`, `cannot be written`, `cannot be built`, `no font`, `font not loaded`.
- **Skips.** Every drifted row is listed, as `drifted: <path> — …`. Every other cause but `unchanged` lists its rows as `skipped: <reason>`, ten per cause, then `…and <n> more; --verbose lists them`.
- **With `--verbose`** every row is listed, `unchanged: <path>` included, and every style the plan writes: `create <path>`, `update <path>: <fields>`, `restamp <path>`.
- **After a real run,** `Variable sync: <a> applied · <s> skipped`. `applied` counts every operation that ran, collections, modes and code syntax included, so it is more than the creates and updates together.

| Message | Meaning | Do |
|---|---|---|
| `Variable sync stopped, so nothing was written and no style or component was run.` **stops** | A plan warning that stops: one of the three rows below, or `Collection "<n>" was built by an earlier sync: it holds mode(s) light, dark besides "default". …`, a collection of the document's name with other modes | Rename or remove that collection, or sync under another name with `--collection` |
| `"<modifier>" has 14 contexts for Figma and Figma allows 10 modes per collection; keep at most 10 of them in figma.include.` **stops** | | List at most 10 in `$extensions["com.toghen"].figma.include`, the default among them |
| `This file uses a library that has collections named "<n>", …, and FigCraft keeps one collection of a name in a file. To write these variables into the library, name it with --library; or sync under another collection name.` **stops** | `variables` or `sync` with no `--library`, into a file that uses a library holding a collection of that name | Add `--library <file>`; for variables of another design system, `--collection <name>` |
| `This file has enabled the library "kit", which already has "mini/palette/white", "mini/palette/ink", "mini/palette/blue" and 14 more. A sync would make them here a second time, and a component that uses the library would find each name twice. …` **stops** | `variables` or `sync` with no `--library`, into a file that has a library of these tokens enabled and none of the document's variables yet. A dry run stops too, in Figma as in FigCraft | One of the three it names: `--library` to write into the library; `components` with `--use` to use the library's; or a person disables the library in the file |
| `warning: The enabled library "Kit" could not be read, so whether it already has these variables is not known; if so, this sync makes a second set of them: <reason>` (or `The libraries enabled in this file could not be read, …`) | The run goes on. Headless, a library in a folder the run does not name reads so | Check that the library is another system's before the real run |
| `The part axis "state" folds into a collection of that name, and the base collection or a modifier already has it. …` **stops** | | Rename the axis in the vocabulary, or `layout=parts` |
| `Variable sync will not run: 1 step would lose something in Figma, and nothing was written; pass --allow-breaking to take it` **stops** | With `breaking: the mode "<ctx>" of collection "<m>" is gone: …`, or `breaking: "radius/full" moves from "mini" to "density"; the old variable is removed.`: a modifier came to change the token, or no longer does, or figma 0.2.1 or earlier wrote a computed one. With `--prune`, `The sync will not run: 2 steps would lose …` | The person decides. What was bound by hand to the old variable loses the link, and a library must be published and locked again (`SKILL.md`, *More on breaking steps*) |
| `A run without --allow-breaking stops at what is listed as breaking.` (exit 1) | The end of a dry run that lists a `breaking:` line, of a variable, a set, an artboard or a stray. With `--allow-breaking` it is not said, and the exit code is 0 | The person decides; then give the flag to the dry run and to the run |
| `breaking: the mode "c9" of collection "hue" is gone: values in it are lost, …; it is deleted before "c20" is added, since Figma allows 10 modes` | One context for another in a modifier of ten. The plugin's own screen refuses it before its first write | The person decides on `--allow-breaking` |
| `note: 1 variable is left over: no token of the document has it any more; --prune lists it, and with --allow-breaking removes it.` (or `styles`) | A token was removed or renamed; its variable stays | `sync … --prune --dry-run` to see which |
| `breaking: "space/gone" in "Kit" has no token any more; it is removed at the end of the run.` / `breaking: The text style "text/old" has no token any more; …` | `--prune`, on `variables` and `sync` | The person decides on `--allow-breaking`; then the run ends with `removed the variable "space/gone" of "Kit"`, `removed the style "text/old"` |
| `note: a run with --prune and --allow-breaking will need --name "tokens": the token files were given with no --name, so the name in use is only that of their folder.` | A dry run with `--prune` of token files, with `--allow-breaking` or not. It changes no exit code, and the real run stops | Add `--name "tokens"` to both runs |
| `warning: 4 variables here were written by the document "One", in "theme", "density"; this sync takes them, and they hold this document's values from now on. If both documents are synced into this file, each run takes them back.` (or `styles`) | Two documents share names in one file, or a document was renamed. Said once by each | Stop, and ask the person: give each document names, or a file, of its own. A renamed document: pass its old name with `--collection`, or its component files stop as `is ambiguous` |
| `warning: Kit.text.lead — The style of "Kit.text.lead" was renamed "Intro" in Figma; it is named "text/lead" again.` | A name given by hand is not kept, in FigCraft too; counted under `renames`, not `warnings` | To keep the name, rename the token |
| `warning: Collection "<c>" holds variables this document wrote, but nothing in the document is named "<c>" any more (a modifier or a folded part axis of that name is gone). It is left alone.` | A modifier was removed, or the last part of a part axis. The run makes the variables anew where the tokens now live, and binds the component files' fields to them. What a person bound to an old one stays bound to it | A person may delete that collection once nothing uses it (in FigCraft `variable.deleteCollection {collection}`); until then the line comes on every run |
| `warning: Collection "Kit" holds variables this document wrote, and this run writes the document's base collection as "Other" (--collection changed). It is left alone: delete it in Figma once nothing uses it.` | `--collection` changed, or was dropped once. Component files then stop as `is ambiguous` | Go back to the first name, or have a person delete the old collection |
| `warning: "Kit.space.twice" is computed from "Kit.space.sm", which has another value in theme=night, density=compact. The variable keeps the value computed at the defaults there; to give it its own, write "space.twice" again in the tokens of each such context.` | Two modifiers or more change it, so the CSS follows the context and the variable does not (`SKILL.md`, *A value that two modifiers change*). On every run; it stops nothing. It ends `… again in the tokens of brand=b.` where that helps in some of the contexts, and at `there.` where it helps in none | Write the token again as it says, or accept the default's value. In a file already built, writing it again is a breaking step |
| The same, naming a pair: `… which has another value in theme=night with density=tight. The variable keeps the value computed at the defaults there.` | Neither context alone changes the value there; the two together do. No collection has a mode for both, so nothing the tokens can say gives the variable that value | Accept the default's value there, or tell the person which pair is wrong |
| `warning: Kit.fill — Token has different types across contexts (color, gradient); a Figma variable has one type, so it cannot be synced.` | `toghen-query … check` lists the token under `changing-types:` | Give it one type in every context. Or leave it to the CSS, where CSS can write each type; it writes no gradient token |
| `warning: "<path>" refers to "<other>", which does not become a variable, so the value is written instead of an alias. The document gives it another value in theme=dark.` (or `Its value cannot be computed in theme=dark.`) | The variable is right only outside the contexts named | Point the token at one that becomes a variable, or tell the person which contexts are wrong |
| `warning: "<part>" leads to "<rest>", whose variable shows "<other part>" in the mode "hover", so Figma shows another value than the document in theme=dark.` | A part refers to another component's rest through a token that a modifier changes; one alias cannot be right in every context | Point the part straight at the token that holds the colour |
| `skipped: "<path>" cannot be written in <collection> / <mode>: <reason>` / `skipped: "<path>" cannot be built in <mode>: <reason>` | A value Figma cannot hold, or one lib refuses with its sentence, such as `… cannot be computed: currentColor has no value until an element uses it.` | Read the reason; change the token, or give it `figma.value` where the guide allows |
| `warning: <path> — lib cannot read this token across contexts: Token "<path>" (mode "density=compact"): <reason>` | A context gives a value lib refuses, and another modifier covers it at its default, so the document loads. That token alone is not written, and `check` refuses a file that names it: `… is skipped by the sync: …` | Mend the value in the context named. With no `(mode …)`, the value is a set's |
| `skipped: "Kit.motion.go": unsupported token type transition` / `… unsupported token type cubicBezier` | No target holds a transition. An easing needs FigCraft 0.21.0 | Informational. A file that holds an easing no longer opens in 0.20.0 |
| `skipped: "Kit.fade.half" has figma.scopes ["COLOR_OPACITY"] (declared on the group "fade"), but FigCraft has no COLOR_OPACITY scope; skipped.` | Figma takes it, alone or with `OPACITY` | Drop it for FigCraft, or accept the skip |
| `drifted: <path> — Changed in Figma since the last sync (<modes, or a style's fields>). …` | A hand edit in Figma or FigCraft, kept. A style's field that follows its variable is not one | Report it; the person decides on `--overwrite-drift` |
| `warning: <path> — "<path>" is currentColor, which Figma cannot hold; skipped.` | | Add `figma.value` (`figma/guide.md`, *A value only CSS can hold*) |
| `warning: <path> — "<path>" is a letter spacing in em, and a Figma variable bound to letter spacing carries pixels; skipped.` | | Same |
| `warning: <path> — "<path>" is defined only in theme=dark and has no value where theme=light, the default; …` | | Give it a default value |
| `skipped: "chk.space.1/2" and "chk.space.1.2" are both "space/1/2" in the collection "chk", which holds one variable of a name; "chk.space.1/2" is skipped. Rename one of them.` | Two tokens give one name. For text styles, `are both the text style "…"` | Rename one |
| `skipped: "<path>" is FLOAT in the document but a STRING variable named "<name>" already exists. Figma cannot change a variable's type — delete it to have it recreated.` | | A person deletes that variable |
| `note: N variables are offered to every field: …; declare figma.scopes to narrow them.` | | Optional: add `figma.scopes` |
| `warning: Figma styles have no modes, so these are built from the document's default mode "<mode>". Values in <modes> are not represented; …` | On every run of a system with modifiers. A member bound to a variable follows its modes | Informational |
| `"<style>" uses "<family>": "<a>" and "<b>" are not available in Figma.` / `skipped: "<style>" has no family Figma can load: "<a>" and "<b>" are not available.` | A font fallback on this machine, or no family left to fall back to | Install the face, or accept it |
| `"<path>.fontWeight" is <weight>, and "<family>" has no face of that weight listed, so the style is "Regular".` | A typography token with no `fontStyle`, whose family lists no upright face of exactly that weight on this machine | Give the token a weight the family lists, install the face, or add a `fontStyle` member |
| `warning: "<component>": folds "<axis>" (modes …); "<axis>" stays in the path, one variable per part: no rest value: "chip.disabled.opacity" needs "chip.opacity", which is not defined.` | How parts became variables, and what kept an axis from folding | Informational. To fold the axis, define the token named |
| `Variable sync: <a> applied · <s> skipped · <f> failed[ · <c> cancelled]` then `failed: <reason>[ (N operations)]`, once for each reason, and `Variable sync did not complete, so no component was run.` **stops** | Figma refused a write. `skipped` counts skips, failed prerequisites and cancellations, not warnings or notes | Read the reason; run again after fixing |

## Components and artboards

How a report prints:

| Line | What it counts |
|---|---|
| `<Name>: N steps · c created · u updated · d deleted[ · b breaking][ · n drifted]` | A real run. `drifted` is the fields kept as hand edits, each with its `left:` line below |
| `<Name> (dry run): N steps · c would create · u would update · d would delete`, for a set | The members a real run would make, write to and delete, with the same `breaking` and `drifted` |
| the same, for an artboard | Its layers; a removed layer counts once, with what it holds. The layers follow: `create`, `patch`, `replace`, `move`, `remove`, and `swap` for an instance Toghen made whose component the lock now answers with another (the relink) |
| `<Name> (dry run): unchanged, its fingerprint the same; not read` (without `(dry run)` in a real run) | A set or artboard left alone by `--skip-unchanged` |
| `  patch <member> <address>: <fields>` | With `--verbose`, one line per patch of a set |

`breaking` and `drifted` count in `N` too. `N` leaves out the re-layout that ends every set's plan, so an unchanged set prints `0 steps`, as an unchanged artboard does. Then come the lines starting `pending:`, `breaking:`, `warning:`, `left:`.

Found in the target file before anything is planned; `check` does not see these:

| Message | Do |
|---|---|
| `breaking: "<name>" (<id>) is a member outside any set, left by an earlier run; it is removed with --allow-breaking.` | A stray. Stops a real run without `--allow-breaking`, whose line has no `breaking: `; the person decides |
| `breaking: the set "<n>" (<id>) on page "<p>" has no source: no file in the run declares component "<n>"; it is removed with --allow-breaking.` (or `the artboard …`, `declares artboard …`) | `--prune` only: its file is gone. A set another document built is not listed. Stops a real run without `--allow-breaking`, whose line has no `breaking: `; a dry run lists it and exits 1. If the file was only left out of this run, add it back |
| `note: 2 sets and 1 artboard are declared by no file of this run: "Gone", "Old", "Page"; if these files are the whole system, --prune lists them, and with --allow-breaking removes them.` (one: `1 set is declared … lists it … removes it`; past ten names, `and 7 more`) | Every `components` and `sync` run without `--prune`, dry or real; no exit code changes. Sets another document built are not counted. A run on some of the files: expected. On all of them: a component or artboard was renamed or deleted, and what was built stays. `--prune --dry-run` with every file lists it; the person decides |
| `one set or artboard has no source; a run with --prune and --allow-breaking removes it.` / `N sets and artboards have no source; …` (exit 1) | The end of a `--prune` dry run that listed any. The person decides. For tokens: `one variable and one style have no token; a run with --prune and --allow-breaking removes them.` |
| `warning: 1 set is declared by no file of this run and is left alone: "Gone"; it was built from the token document "Kit", and this run has no token document, so it cannot tell that it is its own; pass --resolver with that document to list or remove it.` | `components --prune` without `--resolver`. The exit code does not change. Give `--resolver` to prune it |
| `warning: 1 set and 1 artboard are built from the token document "Kit": "Card", "Board"; this run takes them, and they count as built from this run's document from now on. If both documents are built into this file, each run takes them back.` | Two token documents declare a component or an artboard of one name in one file, or a document was renamed. `components` with `--resolver` and `sync`, dry or real, one line for each other document; no exit code changes. Stop, and ask the person: give each component a name of its own, or each system a file of its own. After a rename, prune under the old name first |
| A broken set: its members at fault, with ids, `ours` or `made by hand`, ending `delete or rename the members named, then run again` | A person fixes the set in Figma |

A component that cannot run prints `<file>: was not planned: <headline>` or `<file>: was not built: <headline>`, then `  - <problem>` lines. **The run goes on to the next file and exits 1 at the end.** A dry run gives as `warning:` what would stop the real run while it builds, such as a set of the same name that Toghen did not make. It then ends with `A run does not build Chip: its warnings say why.` (`Chip, Badge: their warnings say why.` for more) and exits 1, with `--allow-breaking` too.

| Problem | Do |
|---|---|
| `token {space.xl} (line N) names no variable: looked for "space/xl" in "<collection>", …`, or `looked for no collection` in a file that has none | Run `sync`. In a `--use` dry run, the lock may not hold the library yet, and a line below says so: run `--library` or `lock` first. Also the sign of a `layout=parts` file after a split run, or, from `components` alone, of a token the plan skipped: `check` gives the reason |
| `token {x} (line N) is ambiguous, it matches <collection>: "x/y"; <collection>: "x/y"; …` | Two base collections. The next two rows are its two endings. With neither, it is a duplicate made by hand: a person removes it |
| the same, ending `sync it with --collection "<old name>", which takes its variables over` | The document's `name` changed. Pass the flag on every run. Where the file already has both collections, the line asks for the new one to be deleted |
| the same, ending `both were written for this token, one under another --collection name: delete the one you no longer sync into` | `--collection` changed. Go back to the first name. A headless run that stops has saved neither |
| `<file>:1:1 component tokens="{chip}" takes its axes from the tokens it names, and no design system is loaded; load its resolver document in the plugin, or pass it to the command line` (the check, **stops**) | `components` without `--resolver`: add it, or run `sync` |
| `component "Chip" (line N) is ambiguous, this file has 2 of that name (<id>, <id>)` | Often a person's copy of Toghen's set. A person renames or removes the copy |
| `component "Icon" (line N) is not in this file` | No file of the run defines it, and the file does not hold it: create or import it first, or add its component file to the run. Where a file of the run does define it, that one was refused further up: mend it first |
| `modes <collection>=<mode> (line N): a library collection's mode ("<collection>" in library "<library>") is not measured in Figma yet; pin it on FigCraft, or use a local collection` | Figma does not pin a `--use` library's collection yet. Pin it in FigCraft, or use a local collection |
| `modes <collection>=<mode> (line N): no local variable collection named "<collection>" (this file has …), and no library is declared` (with a `--use`, `and library "<library>" holds none`) | Fix the name, or `--use` the library that holds it |
| `modes …: the collection "<collection>" is in this file and in library "<library>": a name found in both stops the build; rename one` | A person renames one |
| `a component set named "Chip" already exists (<ids>) and Toghen did not make it; rename or delete it, or build on a page where it is not. Toghen never adopts a set by name` | A person renames or deletes it |
| `no page named "Docs" in this file` | Create the page first |
| `INSTANCE "One" (line N): "calm" is not a value of component "Chip" property "state" ("rest", "hover", "pressed")` / `INSTANCE "One" (line N): component "Chip" has no property "Dot" (it has "Label", "state")` | Fix the `set` line, or the data it reads. An axis that comes from the parts names the state without a part `rest` |
| `was not built: will not change "Chip": 1 step would break instances, and nothing was written; pass --allow-breaking to take it`, then `the member "state=pressed" is gone: instances of it lose their variant` | The person decides on `--allow-breaking`, then swaps the instances no artboard file of the run places |
| `token <path> in member "…" is bound to opacity but is not an opacity; declare figma.scopes ["OPACITY"] on it` | Fix the token or the field. `check` finds it first |
| `will not build "<c>": nothing was written`, then `member "<m>", layer "<address>": its layoutMode was changed by hand and is kept, and the file gives it paddingTop; pass --overwrite-drift to write the file's layout, or put the layout back` | A dry run says it as a `warning:` and exits 1. The person puts the layout back, or decides on `--overwrite-drift` |
| the same headline, then `member "<m>", layer "<address>": the file no longer gives it a layoutMode, and its layout, VERTICAL, would stay; write layoutMode=NONE to turn it off, or layoutMode=VERTICAL to keep it` (or `the file gives it no layoutMode, it has a layout, VERTICAL, and the file …`) | The file dropped a layout it had. Write one of the two; `--overwrite-drift` does not help. A dry run says it as a `warning:` and exits 1 |
| ``command `instance.create` is not available right now: step 1: the slot "Body" holds at most 1 layer`` | FigCraft 0.21.0 holds a slot to its limits, and no dry run foresees it. Put fewer layers in, or raise `maxChildren` |
| ``command `instance.create` is not available right now: step 1: "Zap" can't go into the slot "Body": it only takes instances of its preferred components (Dot)`` | The slot has `allowPreferredValuesOnly`. FigCraft 0.21.0 holds to it, and no dry run foresees it. Put in an instance of a preferred component, or add this one to the slot's `preferred` list |
| `<what>: <from> did not import: not published, or not this key: publish the library, then accept its update in this file` | A person publishes and accepts |
| `token {at.y} (line N) on "y" is written as its value, which Figma cannot bind, and …, in theme=dark` | The value is wrong only in the modes the layer is pinned to. `check` reads the defaults and passes it. Mend the token there, or name another. Ending `the loaded design system has no theme=<mode>`, the `modes` line pins a context the document no longer has |

| Line | Meaning |
|---|---|
| `pending: token {space.xl} (line 12): the variable sync would create "space/xl"` | Expected in a dry run |
| `pending: modes state=rest: the variable sync would create it` | A `modes` line pins a mode the variable sync of this run would create. Expected in a first dry run |
| `pending: component "Chip" (line N): a file earlier in this run would create it; the properties and slots of instances of "Chip" are checked when it is built` (or `would change it`) | Expected when a file of the run makes the set or changes what it offers; the real run checks the rest, and stops on a property the run removes: `component "Chip" has no property "Dot" (it has …)` |
| `warning: "y" of "Card/Dot": the token is written as its value in theme=dark density=compact; it will not follow the token until the next run` | A field, or part of one, that the target cannot bind: `x`, `y`, a dash pattern, a line height not in pixels, the parts of a gradient or a shadow that lead to no variable; in Figma a colour's alpha. The value is the one of the modes the file pins on the layer and around it. In no pinned mode it reads `in "<the default mode>"`. Informational. `…, since the modes of what holds it are not known here`: a dry run cannot see the pins of a component the run would make, or copy in |
| `pending: token {space.sm} (line N): would import "density/space/sm" from library "kit"` / `pending: component "Chip" (line N): would import the component set "Chip" from library "kit"` | A dry run with `--use`: it imports nothing |
| `left: member "<m>", layer "<address>": "paddingTop" was changed in Figma since Toghen wrote it, and was left as it is; pass --overwrite-drift to write the file's value` | Drift on a component or artboard field. The wording says Figma in FigCraft runs too. An artboard's line starts `left: artboard "<name>", layer "<layer>"`, and an instance's property is `"set <property>"`. In FigCraft an opacity set by hand beside a bound colour is `"fills"`. With `--overwrite-drift` it is a `warning:` line ending `; the file's value is written over it` |
| `warning: the description of "Panel" is not the file's; the file's is written over it` | A set's description changed by hand. The file's wins; not drift. FigCraft 0.20.0 reports none, so nothing is said there |
| `left: color.ink is bound to fills but is offered to EFFECT_COLOR only; declare figma.scopes to widen it.` | The binding is made and holds. Undeclared, the scopes come from what refers to the token, here a shadow. Declare them to have the variable offered for the field in the app |
| `left: member "<m>", layer "<address>": the file no longer declares "paddingTop", so its value was left as it is` | The file dropped a field. Said once. To change what stayed, write the value that is meant. A dropped `modes` stays on the layer too: bound fields still follow it, and values written in place go back to the defaults, so take it off by hand or write the mode that is meant |
| `left: … is a copy of Toghen's …, left alone` | A person's duplicate; never touched |
| `left: FRAME "Chip" tokens="{chip}": "color" has no field on this layer in Figma, skipped` | A key of a `tokens` group that this layer has no field for; every report note prints as `left:`. Informational: bind the key on the layer that holds the field. A padding or a gap on a layer with no layout says `"paddingInline" needs a layer whose layoutMode is HORIZONTAL, VERTICAL or GRID, skipped` |
| `removed "<x>" (<id>)`, `moved "Chip" to <x>, <y>`, `note: …` | The end of the run: strays removed, sets restacked |
| `note: page "<p>": a run would restack "<a>", "<b>"` / `note: page "<p>": "<h>" was moved by hand and would be left where it is` (several: `were moved … where they are`) | A dry run: the sets the restack would move at today's sizes, with no positions. With nothing to move, no line. A set the run makes larger can push others it does not name |
| `removed the set "<n>" (<id>) from page "<p>"` (or `the artboard`), `note: page "<p>" holds nothing now; it is left as it is` | The end of a `--prune --allow-breaking` run. The page is the person's to delete |

## FigCraft, live and headless

| Message | Meaning | Do |
|---|---|---|
| `Writing into "<file>" in FigCraft on port <port>.` | Live: the pinned target | Check it is the right file |
| `Nothing answered on 127.0.0.1:<port>: …. Start FigCraft with --control <port>.` **stops** | | Start FigCraft with the port; wait for it |
| `FigCraft closed the connection: this FigCraft control channel needs its token: …` **stops** | The run found no control token for the port, or an old one. It looks where FigCraft leaves it (`figma/reference.md`, *The control token*). Nothing is read or written | FigCraft keeps its settings elsewhere: give the run its `FIGCRAFT_CONFIG_DIR`, or the token folder as `FIGCRAFT_CONTROL_DIR`. The run cannot read the file, as in a sandbox: a person starts FigCraft with a `FIGCRAFT_CONTROL_TOKEN` of their own, 32 characters or more, and gives the run the same. Or run headless |
| `FigCraft shows no file: open the file to sync into, then run again.` **stops** | | Show the target file |
| `FigCraft no longer has "<file>" at the tab it was in (a tab before it closed?): nothing more is written, and the step before this may have gone to "<other>".` **stops** | | Undo that step in the other file |
| `Writing into <path> headless, with figcraft-cli <version>.` | Headless start | |
| `<cli> was not found: put figcraft-cli on the PATH, or name it with FIGCRAFT_CLI.` **stops** | | Install it, or set `FIGCRAFT_CLI` |
| `<cli> did not start: <reason>` **stops** | | Check the binary and its permissions |
| `<cli> is <version>: a headless run needs figcraft-cli 0.19.0 or later.`, or `<cli> takes no --headless: …` **stops** | | Upgrade to the app's version |
| `<cli> mcp ended (exit <n>): <its whole error>` **stops** | Headless: the CLI refused to start, or a signal ended it, `mcp ended (SIGKILL)`. `the argument '--headless' cannot be used multiple times` is a wrapper in `FIGCRAFT_CLI` that adds flags the run now passes itself | Read the error; remove the wrapper |
| `Saved <path>.` | Headless, completed | Commit the file, or keep it as an artifact |
| `<path> was not saved: the run did not complete.` (exit 1) | A headless run that stopped after `Writing into …`: what stopped it is in the lines above | The file is as it was; fix and rerun |
| `--figcraft-file <path>: the folder <folder> does not exist, so the run could not save the file there; nothing was written` (or `--library <path>: …` for a library the run builds) **stops** | Checked before the run reaches FigCraft. The same for `a link to a file that does not exist, and FigCraft saves nothing through one` | Create the folder; name the file the link is for |
| `--use <path>: there is no file <absolute path>; nothing was written` (or `lock <path>: …`) **stops** | Checked before the run reaches FigCraft, in a dry run too | Fix the path, or build the library with `--library` first |
| ``not a valid FigCraft file: unknown variant `easing`, expected one of …`` **stops** | `figcraft-cli` 0.20.0 or earlier, and a file that holds an easing | Move to 0.21.0. To go back: `SKILL.md`, *FigCraft, headless* |
| `not a valid FigCraft file: …`, or `step 0: <absolute path>: <reason>` for a `--use` or `lock` library **stops** | FigCraft could not open the file, or a library | Name the right file |
| `<cli> mcp did not answer <command> within <s> s, so the session was stopped` (exit 1) | Headless: `initialize` waits 60 s, every later request 10 minutes | Check that the binary runs; run again |
| `<cli> mcp wrote what is not MCP on its standard output: "<line>"` (exit 1) | Headless: something printed to standard output beside MCP | Check what `FIGCRAFT_CLI` or the PATH names |
| `FigCraft did not open <path>.` **stops** | With `--library`: FigCraft answered a tab's index for the library, and `doc.list` lists no tab there | Run again; report it if it repeats |
| `FigCraft no longer has "<name>" at the tab it was in: it was not saved at <path>.` (exit 1) | With `--library`: at its save, the library's tab was gone or held another file; the target is not saved | Leave the tabs alone during a run; run again |
| `FigCraft does not list <family> <style>` | A font FigCraft does not have | Install it, or change the typography |
| `FigCraft target: an effect of <type> is not translated.` / `FigCraft target: a paint style of <type> is not translated.` | Only shadows and gradients | |
| `The default mode "<m>" of collection "<c>" is never deleted.` | | |
| `The stamps were not written into FigCraft: …. The next run adopts what this one wrote by name.` | | Rerun |
| FigCraft's own message, then `; this batch pinned a library collection's mode at <what>` | FigCraft refused a `--use` library collection's mode. `… no such mode` is one the collection lacks, which a dry run does not find | Fix the `modes` line it names |

### What FigCraft refuses

`<file>: was not built: will not build "<component>": nothing was written` (`was not planned:` in a dry run), then one line for each fault. Those of the second table end with the line in the file. That component alone is left out: the run goes on to the next file and exits 1, and headless nothing is saved. `check` passes all of these.

| Line, after `"<component>" <address>: ` for a layer, `"<component>": ` for a property | Do |
|---|---|
| `a component named by a Figma key is not built in FigCraft, whose keys are <library id>:<asset id>; name the component, and declare its library with --use` | Name it, and `--use` its library |
| `the preferred values of "<p>" name Figma's published keys, which FigCraft does not hold; name the components with name=` | `preferred COMPONENT name="…"` |
| `textTruncation is not built in FigCraft, whose truncation is a text's sizing (textAutoResize "truncate"), not Figma's ending` | Leave the field out, or build the component in Figma only |
| `the line cap TRIANGLE_FILLED has no match in FigCraft, whose one triangle is ARROW_EQUILATERAL` | Use `ARROW_EQUILATERAL`, or build it in Figma only |
| `the text case SMALL_CAPS_FORCED has no match in FigCraft, whose one small caps is SMALL_CAPS` | Use `SMALL_CAPS`, or build it in Figma only |
| `the default of "<p>" is a token, which FigCraft does not bind to a property yet` | Write the default as text, or `#true` or `#false` |
| `the field <name> is not built in FigCraft yet` | Leave the field out, or build the component in Figma only |

What FigCraft never settles on, so that every run would write it again or find it changed. Figma holds all of these:

| Line | Do |
|---|---|
| `width is 10.125, and FigCraft keeps two decimals, so every run would write it again; write width=(literal)10.13` (or `height`, `x`, `y`, `rotation`, `lineHeight`, `letterSpacing`) | As it says |
| `lineHeight follows {lead}, written as 133.333%, and FigCraft keeps two decimals, so every run would write it again; give the token a value that needs no more` | Round the token: a line height of 1.3333 passes, 1.33333 does not. In pinned modes it reads `written as 2.125 in theme=dark`: round it in that context |
| `rotation is -180, which FigCraft keeps as 180, so every run would write it again; write rotation=180` | As it says |
| `it is turned, has layoutSizingHorizontal=FILL and gives its height, which FigCraft changes as the layer fills, so every run would write it again; give it a width in place of FILL, or drop the height or the rotation` | As it says |
| `it fills the height of "Fh", which hugs it, and FigCraft fixes one of the two, so every run would find it changed; give "Fh" a height in place of HUG, or "Two" in place of FILL` | As it says |
| `width is 3, under its minWidth {space.sm}, which is 8, and FigCraft keeps the limit, so every run would write it again; write a width of at least 8, or drop one of the two` (or `over its maxWidth …, at most`; `height` the same) | As it says. A `(literal)` size against a limit that is a token, read in the modes the layer stands in: its own, then those around it. Where a pin changes the value the line says so: `which is 40 in density=compact`. A size that is a token passes |
| `its minWidth is {space.lg}, which is 40, and its maxWidth is (literal)30, and FigCraft keeps no minimum over a maximum, so every run would find it changed; change one of the two` (`minHeight` and `maxHeight` the same) | As it says. One of the two is a token, read in the same modes. Two tokens pass |
| `it has maxLines and maxHeight, and FigCraft keeps one of the two, so every run would find it changed; drop one` | As it says |

## Libraries

| Message | Meaning |
|---|---|
| `Library "<n>": C components · S styles · V variables · …` | What the library file holds |
| `"<set>" is not published as it is now (UNPUBLISHED\|CHANGED): publish the library, then accept its update in the target file.` | Figma: a person's step |
| `The <text\|effect\|paint> style "<path>" is not published as it is now (…): …` / `<n> variables are not published as they are now: …` | The same, for styles and variables |
| `Dry run: the lock in the target file was not written.` | |
| `The lock in the target file was not written: the build in the library file did not complete.` (exit 1) | Fix the library build first |
| `The lock in the target file holds "<n>", written by the build.` | Done |
| `library "<n>" is declared, and the lock holds nothing for it: discover its variables, or pick its components, in the Build pane` | A `--use` library the lock does not hold. In Figma, run `--library` or `lock` first. In FigCraft a real run fills it; a dry run reads the lock as it is, and stops on the names it does not find, this line after them |
| `<what> is in this file (<where>) and in library "<n>": a name found in both stops the build; rename one, or name the one to use in the overrides map` | A name in the file and in a declared library |
| `<what> is in libraries "<a>" and "<b>": name the one to use in the overrides map, as (key)"…"` | A name in two declared libraries |
| `"<c>": the preferred values of "<p>" by name are not written in Figma until measured in the desktop app; name them by key (line <n>)`, under `will not build "<c>": nothing was written` | Figma takes preferred values by `key=` only, for now |

### Libraries in FigCraft

The run publishes, enables and accepts; nothing is a person's step but saving the target, live.

| Message | Meaning |
|---|---|
| `Building the library <path>, in "<tab>".` / `Building the library <path>, a new file.` | A `--library` run: the build goes into the library |
| `Published the library <path> as version <v>, and saved it.` | |
| `The library <path> is already published as version <v>: nothing to publish.` | Nothing changed in the library; the run goes on to the target |
| `Enabled <path> in "<tab>", and accepted <n> updates from it.` / `Enabled <path> in "<tab>", with no update to accept.` | The target's half |
| `The lock in "<tab>" holds "<name>" (<given>), written by the build: <c> components · <s> styles · <v> variables.` | Done; `written by the command line` after `lock` |
| `Using <path>: the lock in "<tab>" holds "<name>", <c> components · <s> styles · <v> variables.` | A `--use` run refreshed the entry |
| `<path> has <n> updates for "<tab>" not accepted: a run with --library accepts them, or lock does.` | `--use` enables, never accepts |
| `Dry run: "<tab>" has <n> updates from <path> waiting; a run would publish the library first, then accept them.` (from `lock`, which publishes nothing: `…; a run would accept them, then write the lock.`) / `Dry run: <path> is not enabled in "<tab>"; a run would enable it.` / `Dry run: "<tab>" cannot read <path>: <reason>` | What a dry run sees in the target. The last one exits 1 from `lock`, as `lock` itself would. The library is found by the id the target's lock holds, else by its path. |
| `Dry run: "<tab>" has the library at <listed>; a run would point it at <path>.` | The library moved: FigCraft lists it at `<listed>`, absolute. A real run points it at `<path>` by its id, and keeps every instance |
| `Dry run: the library was not published or saved, and the lock in the target was not written.` / from `lock`: `Dry run: the lock in the target was not written.` | |
| `The library was not published and the lock in the target was not written: the build in the library did not complete.` (exit 1) | Fix what the lines above name; nothing left the library. A run stopped while it opens the two files ends the line at `not written.` |
| `The target is the library <path> itself: show, or name, the file that uses it.` **stops** | Nothing is saved; a real run says so |
| `<what> with key "<key>" not found: a FigCraft key is <library id>:<asset id>, and a Figma key names nothing in FigCraft` | A Figma key reached FigCraft, through the overrides map: use FigCraft's form, or the name and `--use` |

## CSS (`@toghen/postcss`)

| Message | Do |
|---|---|
| `@toghen/postcss needs its options: it has no design system to read. …` | Call the plugin with `{ system }`; never list it bare |
| `Cannot resolve token "ds.x": Token 'x' not found in collection 'ds' for mode 'light/regular'.` | A typo or a mode not built; with `onUnresolved: 'throw'` it stops the build, as do the rows below |
| `Cannot resolve token "": the path is empty.` / `Cannot resolve token "ds.x": InvalidModeError: Mode '' not found in collection 'ds'. …` | `t()`, or `t(x,)`: write the path, or drop the comma |
| `Cannot write "@toghen mixins": it was added to the stylesheet after the plugin had written its mixins and spellings. …` | List the import plugin before Toghen |
| `Cannot read "@toghen Mixins": the word is read in lower case: write "mixins".` / `Cannot read "@toghen": a word must follow it: contexts, mixins, spellings or declare.` | As it says |
| `Cannot chain "ds.type.body" (fontSize): only a token's own property is chained, not a text style or a member of a composite. …` | A warning, never an error: with `bind: 'chain'`, two modifiers change that member, and one wins whole where both apply. Said too of a member of a token that refers to a whole composite, `"ds.card.border" (color)`. Give the member a token of its own and refer to it. Where the token is one reference to a whole composite, write it and each composite behind it out first, member by member |
| `--t changes under 'theme', and 'density' gives it back as by default, so the block of 'density' leaves it out: where both apply, the value of 'theme' stays. Use bind: 'chain', or declare the combination yourself.` | Two modifiers set one property. Under `'throw'` it stops the build. Only a warning, with the advice `Write out, member by member, …`, for a member that a block holds only because the text of the defaults is wrong there |
| `--t changes under 'theme' and 'density'. Written as resolved values, the later block wins where both apply, which is right only if its value does not depend on both. Use references: 'var', or declare the combination yourself.` | Both give a value, under `references: 'resolve'`. Always a warning; as it says |
| `--t changes under 'theme' and 'density', and the later block wins where both apply, with a value that is not the one of the two together. Use bind: 'chain', or declare the combination yourself.` | The same under `references: 'var'`, only where the result is wrong. Always a warning; as it says |
| `--t changes where 'theme' and 'density' both apply, and under neither alone, so the blocks of both leave it out: where both apply, the value without the two stays. Use references: 'var' with bind: 'chain', or declare the combination yourself.` | One modifier points the token at another that the second changes, so no block writes it. Always a warning. The advice fits the token and the settings: follow the one printed |
| `--t has no value in context 'dark' of 'theme' alone, so no block writes it there. Where a context of 'density' that gives it one applies too, another value stays. Use bind: 'chain', or declare the combination yourself.` | Always a warning. The simplest way out is to give the token a value in that context |
| `--card-border-color changes under 'theme', which takes it from a composite that has no property for it, and 'density' changes that composite: the block of 'theme' holds the value without 'density', and it stays where both apply. Write that composite out member by member, with a token for each value that changes, or declare the combination yourself.` | Always a warning, under `references: 'var'`. As it says: give `line.thick` the colour `{ink.thick}`, and let compact change `ink.thick` |
| `--card-border-width changes under 'density', and comes from a composite that has no property for it. 'theme' changes a composite on the way there, or points to another, and gives it the value by default, so the block of 'theme' leaves it out: where both apply, the value of 'density' stays. Write out, member by member, its token and each composite behind it, with a token for each value, and use bind: 'chain', or declare the combination yourself.` | Always a warning, under `references: 'var'`. As it says, both halves: the tokens alone, or the chain alone, do not repair it |
| `--card-border-width is wrong in context 'dark' of 'theme'. It comes from a composite that has no property for it, has the value by default there, and is written with a token that changes there. No line repairs it: where 'density' applies too, it would take a right value away. Write out, member by member, its token and each composite behind it, with a token for each value, and use bind: 'chain', or declare it yourself.` | Always a warning, under `references: 'var'`, with `bind: 'chain'` too. The CSS is wrong there until the tokens are written out. The reason can also be `light-dark() takes no member`, which needs no chain, or `where 'density' writes it too, its later line wins`. Where a modifier is written with `light-dark()`, the advice first says to spell the modifiers with a selector or an at-rule |
| `"ds.btn.border.width" does not follow a part: a part of "ds.btn" gives "ds.btn.border" whole, and this read keeps the member at rest. Read "ds.btn.border" whole, or give the member a token of its own, in the group and in the part.` | Always a warning. As it says; `t(btn.border.width as value)` reads the rest on purpose |
| `Cannot write context '<c>' of modifier '<m>': the resolver document gives it no CSS selector. …` | Add `$extensions["com.toghen"].css` to the modifier |
| `Cannot write the mixins of "ds" inside a layer: …` | Put `@toghen mixins;` at the top level |
| `"a.b" and "a-b" are both written as the mixin --a-b. …` | Rename one path |
| `The group "button.icon" gets no mixin, and the stylesheet applies --button-icon: "size" is no CSS property, and a mixin declares every key of its group. Rename it, move it to a group of its own, or keep it out of the mixin with $extensions["com.toghen"].css.write: false.` | Always a warning, though the `@apply` does nothing. As it says |
| An `@apply` with nothing expanded before it | List Toghen before the mixins polyfill. With `preserve: true` each `@apply` stays beside its expansion either way; without it, one left in the output names a mixin that Toghen did not write |
| `Cannot write token "<path>" (mode: <mode>): No CSS serialisation for a value of shape <keys>. …`, for a token a mixin cannot read, such as a gradient | The rest of the mixin is written, with `/* background-image is left out: "ds.card.backgroundImage" cannot be written in CSS. */` in its place |
| `Cannot write '<token>' with light-dark() for modifier '<modifier>': it has a value in context '<context>' only, …` | Give it a value in the other context too |
| `Cannot read "<call>" in "@<name> <params>": t() and toghen() are read in declaration values, not in an at-rule's parameters. …` | Write the value in the at-rule |
| `Cannot resolve token "<path>" …` for a path with a number cut short, such as `palette.orange.1` where the stylesheet says `palette.orange.100` | Lightning CSS ran before Toghen: list Toghen first (`commands.md`, *The CSS build*) |

## `toghen-query`

Each answer ends with `— <export>`; a refusal of the command's own has no such line. The lists `check` prints, the form of their entries, and every exit code are in [commands.md](commands.md), *What `check` lists* and *Exit codes of `toghen-query`*. Below, the exit code of each message of a one-shot query.

| Message | Meaning |
|---|---|
| `error: Token '<path>' not found in collection '<c>'.` after `css <path>` (exit 1) | The path names no token, or a group |
| `error: the entry document "<location>" could not be read. <reason>` / `… is not JSON. <reason>`, and `error: the entry's token file "<location>" …` (exit 2) | `--doc`, or one `--tokens`, names a file that is missing, or is not JSON. No usage follows it: the arguments were right |
| `error: Axis 'state' at 'chip' has no value 'nope'. Values: hover, pressed.` / `error: The parts vocabulary at 'chip' has no axis 'tone'. Axes: state.` (exit 1) | A pair of `applies` that names nothing. Two pairs joined by a comma are read as one value: `has no value 'hover,tone=quiet'` |
| `error: No token has the custom property 'surface.page'. Ask for a token's with css <path>.` / `error: The document has no modifier or axis 'dark'. Modifiers: theme, density. Axes: state.` (exit 1) | `css <--property> <modifier>` takes the property as `css <path>` prints it, then a modifier or a part axis, not a context |
| `error: Mode 'theme=sepia': modifier 'theme' has no context 'sepia'. Contexts: light, dark.` / `error: Mode 'theme=dark density=compact' was not built in collection 'mini'. …` (exit 1) | A mode the document does not have, or one the build did not make: `--build product` makes every combination |
| `error: The query has a double quote that is not closed.` (exit 1) | A name with a space goes between double quotes (`commands.md`, *toghen-query*) |
| `usage: value <path> …`, `usage: system` and the like (exit 1) | A word the query does not take, or one missing |
| `error: Give --doc or --tokens, not both: only one of them is read.` (exit 1) / `error: Give a resolver document with --doc, or token files with --tokens.` (exit 2) | |
| `error: The build (--build, or @build in a session) is sum, product or modifier=context,…, not "<x>".` (exit 2) | Fix `--build` |
| `error: the overrides map "<location>" could not be read. …` / `… is not JSON. …` / `… is not an object.` (exit 2) | Fix the map |
| `error: the token files "<a>", "<b>" share no folder to take a name from; put them under one folder, or name them in a resolver document.` (exit 2) | `toghen-figma` ends the same line with `give --name.` |

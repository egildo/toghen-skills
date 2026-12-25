# Libraries: `--library`, `--use` and `lock`

*Pinned to `@toghen/figma` 0.3.2 and FigCraft 0.21.0. Read this before any run that names a library.*

A library file holds the variables, styles and components; a target file uses them through its **lock**, a record in the target of the key of each set, style and variable the library holds. Two runs: `--library` builds the library and fills the target's lock, then `--use` runs the target's own files against it.

## In Figma

```sh
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --library "Mini Library" --dry-run
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --library "Mini Library"
# a person publishes the library, then accepts its update in the target file
pnpm toghen-figma lock "Mini Library"
pnpm toghen-figma components docs/chip.artboard.kdl --resolver tokens/mini.resolver.json --input docs/chip.data.json --use "Mini Library"
```

- Both files must be open, with the plugin running in each. Give the library's name exactly as Figma shows it.
- The run builds in the library file. The target file gets only the lock: the key of each set, style and variable.
- `lock` builds nothing. It copies the keys again and lists anything not yet published as it is.

## In FigCraft

Live or headless; a `.figcraft` file names the library:

```sh
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft-file design/app.figcraft --library design/kit.figcraft --dry-run
pnpm toghen-figma sync tokens/mini.resolver.json components/*.component.kdl --figcraft-file design/app.figcraft --library design/kit.figcraft
pnpm toghen-figma components docs/chip.artboard.kdl --resolver tokens/mini.resolver.json --input docs/chip.data.json --figcraft-file design/app.figcraft --use design/kit.figcraft
```

- The run builds in `kit.figcraft` (made if it does not exist), publishes and saves it, then in the target enables it, accepts its updates and writes the lock entry `kit`. Headless, both files are open in one session and the target is saved last. Live, the target is the file FigCraft shows, and the person saves it.
- A dry run builds, publishes and accepts nothing, and says what updates wait. It finds the library by the id the target's lock holds, so for a library that moved it says `a run would point it at <path>`. A failed build publishes nothing. `lock --dry-run` exits 1 where the target has the library enabled and FigCraft cannot read its file; for one not enabled yet it does not look.
- `pnpm toghen-figma lock design/kit.figcraft --figcraft-file design/app.figcraft` does the target's half alone, after a library published by hand.
- Keys are `<library id>:<asset id>`. A Figma key in a component file is refused by name. Name components by name and declare the library.
- `toghen:figcraft` has the details: copies, the relink, what is not built.
- **Do not sync the library's tokens into the file that uses it.** FigCraft keeps one collection of a name in a file, a library's included, so `variables` or `sync` without `--library` stops there before writing. Name the library with `--library`, or sync under another collection name. With the library only enabled in the file, and nothing taken from it yet, the sync stops too, a dry run included, and in Figma as well: `This file has enabled the library "kit", which already has "mini/palette/white", …`. One shared collection and variable name is enough. A dry run with `--use` does not see it where the file has not enabled the library yet; the real run enables it, then stops.

## `--use`, in both

- Repeatable, on `components` and `sync`. In Figma it takes the library's name as the lock holds it.
- In FigCraft it takes the library's `.figcraft` file, which a real run enables and whose lock entry it refreshes before the check. Live, that entry stays when the check then stops the run; headless, nothing is saved. A file that does not exist stops the run at its start, a dry run too.
- Names (components, tokens' variables, text and effect styles) resolve through the overrides map, then a declared library through the lock, then the file. A name in both a library and the file stops the build. Without `--use`, nothing changes.
- When a library makes a component again, the next `--use` run swaps Toghen's instances to it (`swap <layer>` in an artboard's plan). A person's instances are left.
- `--use` and `--library` together are refused.

## A library collection's mode

A component's or artboard's `modes` may name a collection of a `--use` library: one whose variables' ids in the lock begin with its name. Found in the file and in a library, or in two libraries, it stops the build naming each.

- FigCraft pins it with `library.setVariableMode`, which copies the collection in and checks the mode's name, and a second run compares it.
- A dry run resolves through the lock as it is, so lock the library before one. A mode the collection lacks passes the dry run, and stops the real run with FigCraft's `no such mode`. Measured headless on 0.20.0 and 0.21.0.
- **Figma does not do it yet.** It refuses the pin, in a dry run as in a real one, until the desktop app measures it: `modes <collection>=<mode> (line <n>): a library collection's mode ("<collection>" in library "<library>") is not measured in Figma yet; pin it on FigCraft, or use a local collection`.

## Preferred values by name

`preferred COMPONENT name="…"` and `preferred COMPONENT_SET name="…"`, beside `key=`, resolve like an instance swap's default (the file, or a declared library). FigCraft writes them as ids. Figma keeps `key=` and refuses `name=` by name until it is measured in the desktop app.

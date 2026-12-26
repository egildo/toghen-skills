# What a token's value may hold

*Pinned to `@toghen/lib` 0.4.3 and `@toghen/figma` 0.3.3. Read this when a value is refused or skipped, and before writing `calc()`, `color-mix()`, a duration or an easing. `<package>/<file>` is a file of Toghen's repositories, at the address the skill gives.*

Lib stores every value as CSS computes it without an element (`lib/reference.md`, *Token values*, *Reference grammar*):

- **Colours:** all of CSS Color 4 (hex, named colours, `transparent`, `rgb()`, `hsl()`, `oklch()`, `color()` and the rest, an alpha of `none` being transparent) and `color-mix()`, nested or over references. So a shadow whose colour is `color-mix(in srgb, {ink} 5%, transparent)` becomes an effect style in Figma and FigCraft.
- **Lengths:** `calc()`, `min()`, `max()`, `clamp()` and `round()` over `px`, `rem`, `pt` and `mm`; a mix of `rem` and absolute units is stored in `rem`. Composite members (shadow, typography, gradient, border) are stored computed too.
- **Refused with a sentence**, naming the token and the reason:
  - what needs the element: `currentColor` inside a mix, `var()`, relative colour syntax, `light-dark()`, `em` outside a letter spacing, `%` and viewport units;
  - `color-mix()` without `in <space>` or with more than two colours.
- **Where a refused value stops.** A token that holds one itself stops the load, in every command. Where another modifier covers the value at its default, the document loads: that token alone is not written, and the warning names the context, `(mode "density=compact")`. One that comes to it through a reference is one skip in a plan, under `cannot be written` or `cannot be built`, carrying lib's sentence, and `check` refuses a file that names it; in CSS, `onUnresolved` decides.
- **`currentColor` alone** is kept, and Figma cannot hold it.
- **A literal brace is written doubled:** `{{size.sm}}` is the text `{size.sm}`, never the token. The same in a token's value, a data file's JSON and a component file's KDL. Still open: a data value that arrives as exactly one reference and lands on `characters` is read as a token reference.
- **Computed over a token that one modifier changes:** the variable lives in that modifier's collection, with a value for each context, so it follows as the CSS does. In a file built by figma 0.2.1 or earlier it moves there, a breaking step ([SKILL.md](SKILL.md), *More on breaking steps*).
- **Computed over tokens that two modifiers or more change:** it keeps one value in Figma and FigCraft, and the plan warns ([SKILL.md](SKILL.md), *A value that two modifiers change*).
- **One type in every context.** A token that is a colour in one context and a gradient in another loads, and becomes no variable: `Token has different types across contexts (color, gradient); a Figma variable has one type, so it cannot be synced.` `toghen-query … check` lists it under `changing-types:`.
- **Motion:** a `duration` is a variable, in seconds in Figma (`TIMING`), a number of milliseconds in FigCraft. A `cubicBezier` is an easing variable (`EASING`), in FigCraft from 0.21.0. A `transition` is skipped, and so is an easing whose first or third number is outside 0 to 1. No field of a component file takes one.
- **Not computed yet:** `number`, `duration`, `cubicBezier` and `transition` tokens, stored as written.
- **A context replaces a `$value` whole.** A context that changes the blur of a shadow gives the shadow with all its members; a part of one stops the load. Only `$extensions` merge.
- **In CSS, a text style with no letter spacing,** in a context or a part, writes `letter-spacing: normal` over the one at rest: state it to keep it.
- **Also read:**
  - `$extends` on a group (`{group}` or `#/group`). The group takes the other's type too, over one at the root of its own file, unless it states its own. Where the two then differ, `toghen-query … check` lists the group under `mismatched-types:`;
  - `$root`, a group's own token (`{color.brand.$root}`, `--color-brand` in CSS). `{color.brand}` still names a group, and is refused;
  - `$ref` in place of a token or a group, to a place in the same tokens.
- **Names:** no dot in a token's or a group's name: `1.5` stops the load, which says to write `1_5`. A dot in the document's `name` is a hyphen in paths and messages (`Kit 2.0` is `Kit 2-0.space.sm`); the collection in Figma and FigCraft keeps the name as written.

# Illustrations Copyright Plan

## Top-Level Overview

Add a copyright notice to each section (project) of the Illustrations page. The wording differs per project, so it is stored once per section in the data file and rendered once per section, under the blurb in the always-visible `<summary>` header. There is no per-image repetition.

Scope is limited to the data file and the page template. No new components, no per-image fields, and no linking of licence names (the wording is plain text exactly as supplied).

Agreed wording per section:

| Section id | Copyright text |
|---|---|
| `well-grounded` | © Anna Evans / Ben Evans. Originally published by Manning Publications. |
| `optimizing` | © Anna Evans / Ben Evans. Originally published by O'Reilly Media. |
| `evolution` | © Anna Evans / Ben Evans. Based on the Duke mascot, used under the BSD licence. |
| `bytecodes` | © Anna Evans / Ben Evans. Licensed under CC BY-NC-SA 4.0. |

## Sub-Tasks

### 1. Add a `copyright` field to each section in the data file

- **Intent** — Store the per-project copyright text alongside the other section metadata so the page stays data-driven, as the file header comment describes.
- **Expected Outcomes** — Each of the four sections in `data/illustrations.yml` has a `copyright` string with the agreed wording. The header comment documents the new field.
- **Todo List**
  1. Add `copyright: "..."` to each of the four sections, placed after `blurb`/`link` and before `dir`, using the wording in the table above.
  2. Update the comment at the top of the file so authors adding a new section know to supply `copyright`.
- **Relevant Context** — [`data/illustrations.yml`](data/illustrations.yml); sections `well-grounded`, `optimizing`, `evolution`, `bytecodes`. Optional fields already use trailing `# optional` comments (e.g. `link`).
- **Status** — `[x] done`

### 2. Render the copyright in the section header

- **Intent** — Show the notice under the blurb inside `<summary>` so it is visible when the section is collapsed.
- **Expected Outcomes** — Each section header shows its copyright line beneath the blurb. It is visible when collapsed and not repeated per image. The styling matches the existing muted text, including dark mode.
- **Todo List**
  1. In the `<summary>` block's text column (the `flex-1 min-w-0` div), add a new element after the blurb `<p>`.
  2. Output `{s.copyright}` using the same muted text classes as the blurb (`text-gray-500 dark:text-gray-300`, small size).
  3. Guard it with `{#if s.copyright??}` so a section without the field still renders, consistent with how `s.link??` is handled.
  4. Build or serve the site and check all four sections visually, collapsed and expanded, in light and dark mode.
- **Relevant Context** — [`content/illustrations.html`](content/illustrations.html) lines 41-49 (summary header and blurb). Qute template syntax uses `{#if x??}` for optional values.
- **Status** — `[x] done`

## Open Notes

- The CC BY-NC-SA 4.0 and BSD references are plain text as supplied. They can be linked to licence pages later if wanted.

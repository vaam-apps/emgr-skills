---
status: proposed
date: 2026-11-29
decision-makers: stephane-segning
---

# Split the README by Diataxis mode into docs/

Decided 2026-11-29: `README.md` keeps the intro, the install command, the skills table, the versioning warning and the licence. The upgrade steps, the case for a separate repository and the parity rule move, text unchanged, to `docs/`. `skills/**` is not touched.

## Considered Options

| Option                  | Result                                                           |
| ----------------------- | ---------------------------------------------------------------- |
| Keep one README         | 1,084 words mixing how-to and explanation                        |
| Split by mode (chosen)  | README drops to about 550 words; three pages by mode             |
| Also restructure skills | Breaks the paths consumers install and pin in `skills-lock.json` |

## Deferred pages

| Page              | Words | Reason                                                  |
| ----------------- | ----- | ------------------------------------------------------- |
| `VERSIONING.md`   | 1,362 | Overlaps the README's versioning section; cited by path |
| `CONTRIBUTING.md` | 772   | Cited by path from the README                           |
| `CHANGELOG.md`    | 669   | Generated history                                       |

## Confirmation

`tools/check-docs.sh` runs the context budget and the prose check on changed pages (workflow `docs`, `.github/workflows/docs.yml`). `npx skills add . --list` still lists the nine `emgr*` skills.

# Upgrade the skills

```bash
npx skills update                    # every installed skill, from every source
npx skills update emgr emgr-config   # just these
npx skills ls                        # what is installed, and from where
```

`update` (alias `upgrade`) re-fetches from the default branch and rewrites the
`computedHash` in `skills-lock.json`. **Commit that lockfile** — it, not the
install command, is what pins you: a project keeps the exact content it
installed until someone runs `update`. `npx skills experimental_install`
restores a checkout from the lockfile, which is what a fresh clone or a CI job
wants.

**Before you upgrade, read [CHANGELOG.md](../../CHANGELOG.md)** — specifically the
entries naming a claim that **stopped being true**, which is the thing that
will break an integration written against the old page.

**Do not upgrade blindly if you are pinned to an older emgr.** These skills
track `main`. Pulling the latest ones onto a six-week-old checkout is exactly
the case where a skill will confidently describe an option code or an
environment variable your tree does not accept.
[VERSIONING.md](../../VERSIONING.md) has the full policy.

**Do not hand-edit an installed skill.** The lockfile hashes it, so a local
edit reads as drift rather than as an intended change — and the next `update`
silently overwrites it. Send a PR here instead.

---
name: wp-plugin-release
description: "Use when bumping a WordPress plugin version or cutting a release — syncing version across all sources: plugin header (Version: X.Y.Z), version constant (define MY_PLUGIN_VERSION), readme.txt (Stable tag + Changelog + Upgrade Notice), CHANGELOG.md, and .pot Project-Id-Version; following semver (major/minor/patch) rules; running pre-release checks (composer lint / analyze / test, grep for stale version strings); checking every file name that ships to WP.org (.distignore); creating a git tag; and deciding what NOT to bump (DB schema version, historical changelog entries). Triggers: \"release version 1.2.3\", \"bump the version\", \"update the changelog\", \"sync version numbers\", \"prepare the release\", \"tag this version\", \"version is out of sync\", \"update Stable tag\", \"what needs to change for a release\", \"changelog entry\", \"update readme.txt version\", \"bump to 2.0.0\", \"Version header in plugin file\", \"define MY_PLUGIN_VERSION\", \"semver patch vs minor vs major\", \"Project-Id-Version in POT\", \"grep for old version strings\", \"git tag for release\", \"Upgrade Notice section\", \"what to bump vs not bump\", \"what ships to WP.org\", \"check release files\". Not for: WP.org SVN deploy or first-time submission — use `wp-org-submission`."
---

# WordPress Plugin Release / Version Sync

> **Model note:** The version edits are mechanical and work well on `haiku`. Reading the commits and writing the changelog is not; use a stronger model for that.

Bump a WP plugin version coherently. Prevents the classic drift where the plugin header says one version, the `readme.txt` `Stable tag` another, and the `.pot` a third.

## When to use

- "Release X.Y.Z", "bump the version", "update the changelog / readme.txt".
- After substantial work has landed under an unreleased version.

**Not for:** WP.org SVN deploy (trunk/tags/assets push) — use `wp-org-submission`. First-time plugin submission to the WP.org directory — use `wp-org-submission`.

## First: determine the real current state

```bash
git tag                       # any release tags?
gh release list               # any published releases?
grep -n "Version:" *.php       # plugin header
grep -n "_VERSION'" *.php       # version constant
grep -n "Stable tag" readme.txt
```

If header/constant/Stable-tag disagree, that drift IS the problem — pick the target version and sync all of them. Choose the bump by semver: new backward-compatible features → minor; fixes only → patch; breaking → major. Internal-only refactors (dir rename) don't force a major.

## Read every commit since the last release (required)

Do this whenever a release is prepared, before picking the version or writing the changelog. Read the **full message of every commit**, not only the subject lines or PR titles, and do not filter out `docs`, `test`, `chore` or merge commits. For free + pro releases, do it in each repo.

```bash
base=$(git describe --tags --abbrev=0)      # no tags? use the last release's version-bump commit
git rev-list --count "$base"..HEAD          # how many must be read
git log --reverse --format='=== %h %an %ad%n%B' --date=short "$base"..HEAD > "$(mktemp -d)/commits.txt"
```

- Read that file to the end, in parts when it is long. Never cut it with `head`, `cut`, `grep` or `--oneline`; the messages read must equal the count.
- When a message is vague or a changelog line depends on it, read its diff (`git show <sha>`) and its PR.
- Every user-facing change goes in the changelog or is listed in the reply as left out, with the reason.
- State the result in the reply: "Read N of N commits since <base>". If any were not read, say so; never imply a full read.

## Sources to update (all, in lockstep)

1. **Plugin header** `* Version: X.Y.Z` (main plugin file).
2. **Version constant** `define( 'PLUGIN_VERSION', 'X.Y.Z' )`.
3. **`readme.txt` `Stable tag: X.Y.Z`** — and `Tested up to` / `Requires PHP` if they changed.
4. **`readme.txt` Changelog** — add a `= X.Y.Z =` block listing what shipped (security, features, fixes), grouped.
5. **`readme.txt` Upgrade Notice** — add `= X.Y.Z =` one-liner (why upgrade).
6. **`.pot`** — regenerate so `Project-Id-Version` matches and new strings are captured:
   ```bash
   composer makepot           # or: wp i18n make-pot . languages/<slug>.pot --exclude=...
   ```

## Do NOT bump

- **Schema / DB version** (e.g. `LicenseModel::$db_version`) — independent of plugin version. Only bump when the table actually changed, since it gates data migrations.
- Historical changelog entries or point-in-time docs.

## Check every file name that ships (every WP.org release)

The deploy (e.g. `10up/action-wordpress-plugin-deploy`) copies everything `.distignore` does not exclude, and WP.org SVN is public. Before every release, build the exact package and read **every file name** in it:

```bash
tmp=$(mktemp -d); mkdir -p "$tmp/src" "$tmp/pkg"
git archive HEAD | tar -x -C "$tmp/src"
rsync -rc --exclude-from=.distignore "$tmp/src/" "$tmp/pkg/"
ls -A "$tmp/pkg"                                                     # top level, read each name
find "$tmp/pkg" -type f -not -path '*/vendor/*' -not -path '*/build/*' | sed "s#$tmp/pkg/##" | sort   # every file
find "$tmp/pkg" -iname '*.md' -o -iname 'AUDIT*' -o -iname '*.env*' -o -iname '*.sql' -o -iname '*.log'  # must be empty
```

- Flag any dev/internal file: audits, `*.md` (FEATURES, HOOKS, AGENTS, CLAUDE, plans), `.claude/`, tests, configs, dumps, secrets. An audit doc is a public vulnerability list.
- Fix by adding the path to `.distignore` (anchored, e.g. `/AUDIT-develop.md`), re-run, confirm the list is clean.
- Also compare against the live trunk: `curl -s https://plugins.svn.wordpress.org/<slug>/trunk/ | grep -oE 'href="[^"]+"'`.
- Report the shipped top-level list in the release reply, even when clean.

## Verify

```bash
composer lint && composer analyze && composer test
grep -rn "X\.Y\.Z\|<old version>" --include=*.php --include=readme.txt .   # confirm sync, spot stragglers
```

Then commit (`docs:`/`chore:` for a pure version+readme bump), and ship via the repo's contribution flow (branch → PR → merge; never squash if the repo says so).

## References

- `references/readme-txt-skeleton.txt` — full WP.org `readme.txt` skeleton (all sections) with the release-sync checklist of every version source baked in as a trailing comment.
- `references/release-checklist.md` — pre-release checklist: code, version sync, changelog, zip hygiene, and post-release verification steps
- `references/svn-deploy.md` — SVN deploy workflow: initial checkout, trunk update, assets directory, tagging a release, and Stable tag mechanics

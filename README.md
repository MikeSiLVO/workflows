# workflows

Reusable GitHub Actions workflows and issue templates shared across a set of Kodi add-ons and skins. The CI is written here once. Each add-on or skin repo carries only small stub workflows that call these. It is set up for one specific group of repos, but the layout is a general pattern.

- **Add-ons** and **skins** (`skin.*`) each use their own set, see **Which stubs by kind**.
- **kdk and KodiDevKit**, which are not add-ons, take only the issue templates and the two issue stubs.

---

## Reusable workflows

Called from a repo with `uses: MikeSiLVO/workflows/.github/workflows/<name>.yml@vX.Y.Z`, see **Versioning**.

| Workflow | What it does | Inputs and secrets |
|---|---|---|
| `checks.yml` | `ruff check` and `pyright`, at the versions pinned in `.github/requirements-lint.txt` here. With `tests`, also `pytest tests` on Python 3.12 in its own job, pytest pinned in `.github/requirements-test.txt` | `deps`, extra pip packages for both jobs; `kodistubs` version (default `21.0.0`); `tests` (default `false`) |
| `addon-checker.yml` | Checks an add-on against the Kodi repo's rules with kdk, the version vendored in `vendor/kdk/` here, on a copy without dev files. Imports are checked against the Kodi repo's current add-on list. Errors fail the job; warnings and hints show as annotations, and the log has the full list. The add-on's version is not compared with the one in the Kodi repo | `kodi_branch`, the Kodi repo branch to check against (default `piers`) |
| `issue-triage.yml` | Checks new issues against the repo's own issue forms, see **Issues that skip the form**. Also labels a bug report `needs-info` until a log link is posted in the body or a human comment, then clears it | `issue_number`; `require_log`, ask for that log link (default `true`). Job needs `issues: write`, and `contents: read` in a private repo |
| `needs-info.yml` | Comments a nudge when the `needs-info` label is added | `message` (required), `label` (default `needs-info`). Job needs `issues: write` |
| `stale-issues.yml` | Marks `needs-info` issues stale after 14 quiet days and closes them 7 days later. Pull requests are left alone | `only_labels`, `days_before_stale`, `days_before_close`, `stale_message`, `close_message`. Job needs `issues: write` |
| `make-release.yml` | Zips the add-on with dev files removed and makes a GitHub release from the `addon.xml` version and `<news>`. A `~alpha` or `~beta` version is marked a prerelease | Job needs `contents: write` |
| `deploy-to-repo.yml` | Packages the add-on into `<repo_target>/<channel>/<id>/` with its `addon.xml` and `<assets>` files, and rebuilds `addons.xml`. Deploys that run at the same time all land. A pushed tag older than the channel's version is not deployed; a manual run deploys any version. For skins it packs `media/` into a bundle first, see **Skin texture packing** | `channel` (default `piers`), `repo_target` (default `repository.silvo`). Secret `DEPLOY_TOKEN`. The target repo must contain `_repo_generator.py` |
| `close-translation-prs.yml` | Closes a PR from anyone but Weblate that changes a `strings.po`, with a comment pointing to Weblate. A PR that also changes `en_gb`, or carries the `keep-open` label, stays open. To reopen a closed one, add `keep-open` first | `pr_number`. Job needs `issues: write` and `pull-requests: write`, and the repo an Actions policy, see **Allowing `pull_request_target`** |
| `sync-addon-metadata-translations.yml` | Runs xbmc's `sync_addon_metadata_translations` and commits any change straight to `main` | Job needs `contents: write` |
| `kdk.yml` | Validates a skin with kdk, the version vendored in `vendor/kdk/` here, on Linux so file paths are checked case-sensitively. Errors fail the job; warnings show as annotations. The skin's `.kdk.json` applies | `strict`, fail on warnings too (default `false`) |

Also in this repo:

- `sync-templates.yml` renders the issue templates and pushes them to every repo in `targets.json`. It runs when `templates/**` or `targets.json` change, or on manual dispatch with an optional `only=<repo>`. See **Issue templates**.
- `.github/requirements-lint.txt` holds the ruff and pyright pins, `.github/requirements-test.txt` the pytest pin. `checks.yml` fetches each from here at the tag the stub pins, so a repo lints and tests against the versions that belong to its release and not whatever its own tree holds. kodistubs stays a `checks.yml` input, so a consumer can override that one.
- `.github/dependabot.yml` does grouped updates on the 1st of each month, one group for the actions and one for the Python pins.
- `vendor/kdk/` holds the kdk wheel `kdk.yml` and `addon-checker.yml` install, with its dependencies (lxml for cp312, rich and its pure-Python dependencies) and `SHA256SUMS`. Dependabot does not see it. To move to a newer kdk, build its wheel from a pushed kdk commit, replace the lxml and rich wheels too if it needs newer ones, keep exactly one kdk wheel in the folder and regenerate the checksums:

  ```
  git -C <kdk> archive <sha> | tar -x -C <tmp>
  sed -i 's/^__version__ = "X.Y.Z"$/__version__ = "X.Y.Z+<sha7>"/' <tmp>/src/kdk/__init__.py
  rm vendor/kdk/kdk-*.whl
  pip wheel --no-deps -w vendor/kdk <tmp>
  cd vendor/kdk && sha256sum *.whl > SHA256SUMS
  ```

  For a released kdk, `pip download --no-deps -d vendor/kdk kdk==X.Y.Z` replaces the first two lines and the build.

---

## Using it (stubs)

Each repo has small stub workflows in `.github/workflows/` that set the triggers, guard on the repo, and call the reusable at an exact tag.

Simplest:

```yaml
name: Code checks
on:
  push: { branches: [main] }
  pull_request: { branches: [main] }
jobs:
  checks:
    if: github.repository == 'MikeSiLVO/<repo>'
    uses: MikeSiLVO/workflows/.github/workflows/checks.yml@vX.Y.Z
```

With inputs and secrets:

```yaml
name: Deploy
on:
  push: { tags: ['v*'] }
  workflow_dispatch:
jobs:
  deploy:
    if: github.repository == 'MikeSiLVO/<repo>'
    uses: MikeSiLVO/workflows/.github/workflows/deploy-to-repo.yml@vX.Y.Z
    with:
      channel: piers
    secrets: inherit
```

- Pin an exact `x.y.z` tag, never `@main` or a moving major. The stub line stays as it is while the commit behind such a ref changes, so the next run is different code and no PR in the repo says so. See **Versioning**.
- The `github.repository` guard stops forks from running it.
- `secrets: inherit` passes the repo's own secrets, like `DEPLOY_TOKEN`, through.
- Any needed permissions are set on the calling job in the stub.
- The `checks`, `addon-checker` and `kdk` stubs add `paths-ignore: ['**/*.po']` so translation-only changes (Weblate updates, metadata sync) do not trigger them.
- A reusable cannot declare its own `on:` triggers. They belong to the stub.
- `workflow_dispatch` inputs do not reach the reusable on their own. Forward them with `with:`.
- `GITHUB_TOKEN` cannot write to another repo, which is why `deploy-to-repo` takes a PAT.
- `checks` runs without the repo's local environment. An add-on importing pip packages must list them in `deps`, or pyright and the tests report missing imports that pass locally.

Ready-to-copy sets live in `examples/addon/`, `examples/skin/` and `examples/validator/`. Copy one into a repo's `.github/workflows/` and replace `OWNER/REPO`.

### Which stubs by kind

- **Add-on (8):** `checks`, `addon-checker`, `issue-triage`, `stale-issues`, `make-release`, `deploy-to-repo`, `close-translation-prs`, `sync-addon-metadata-translations`.
- **Skin (8):** `kdk`, `issue-triage`, `needs-info`, `stale-issues`, `make-release`, `deploy-to-repo`, `close-translation-prs`, `sync-addon-metadata-translations`.
- **Validator (2):** `issue-triage`, `stale-issues`.

A skin has no Python, so it drops `checks` and gets `kdk` instead. Its bugs are visual rather than log-based, so its `issue-triage` stub sets `require_log: false` and it adds `needs-info` to ask for more detail by hand. The validator stub sets `require_log: false` too, since those bugs come with no Kodi log.

### Allowing `pull_request_target`

GitHub blocks `pull_request_target` on public repos by default. `close-translation-prs` then ends in `startup_failure`, with the reason shown only on the run's web page. Allow the trigger for that one file:

```
gh api -X POST repos/OWNER/REPO/actions/policies --input - <<'EOF'
{
  "name": "Allow pull_request_target for close-translation-prs",
  "enforcement": "active",
  "conditions": {"workflow_path": {"include": [".github/workflows/close-translation-prs.yml"], "exclude": []}},
  "rules": [{"type": "restrict_action_events", "parameters": {"allowed_events": ["pull_request_target", "workflow_dispatch"]}}]
}
EOF
```

An event missing from `allowed_events` is blocked for that file, which is why `workflow_dispatch` is listed. A blocked run cannot be re-run; the next event on the PR starts a new one.

---

## Skin texture packing

`deploy-to-repo.yml` packs a skin's `media/` into `media/Textures.xbt` and deletes the loose image files, so the zip ships the bundle and nothing else. A `themes/<name>/` folder becomes `media/<name>.xbt`. Add-ons are untouched; skins are detected from `addon.xml`.

This is what `xbmc/repository-generator` does when it builds the official Kodi repo, so a zip from here matches a released one. Kodi reads the bundle before loose files, so there is no reason to ship both.

The packer is built from xbmc's `Omega` branch and cached between runs. Keep it there. Newer branches write a format Kodi before v22 cannot open, and the skin then has no textures at all.

Two things to expect:

- The zip does not get smaller. PNGs are already compressed and the bundle is not. The gain is at runtime, where Kodi unpacks one bundle instead of decoding every file.
- `background="true"` no longer defers a bundled texture, since the bundle is checked before the background loader.

---

## Issue templates

GitHub issue forms cannot be shared across repos, so each repo needs its own copy. The source is here. `sync-templates.yml` renders it and pushes a copy to each repo's `.github/ISSUE_TEMPLATE/`.

```
templates/
  common/        used by every repo
    config.yml   contact link, blank issues off
    feature.yml  feature request
  bug/
    addon.yml      bug report for add-ons, log required
    skin.yml       bug report for skins, visual, "where in the skin", log optional
    validator.yml  bug report for kdk and KodiDevKit: crash, hang, CLI or GUI problem
  extra/
    validator/
      report.yml   a check that reports what isn't a problem, or misses one that is
```

For each repo the sync checks it out and takes the row's `kind`, or without one picks add-on or skin by looking for `point="xbmc.gui.skin"` in `addon.xml`. It renders `common/*`, the matching `bug/<kind>.yml` as `bug.yml` and any `extra/<kind>/*.yml`, and pushes only if something changed. Each placeholder is filled from the `targets.json` row.

- `{{ADDON_NAME}}` from `name`
- `{{FORUM_TID}}` from `tid`
- `{{VERSION_EG}}` from `version_eg`

`{{ADDON_NAME}}` is quoted everywhere it is used, because skin names can contain a colon, like `Aeon Nox: SiLVO`, that would break the YAML.

### Issues that skip the form

An issue opened through the API or `gh` never sees the form and gets no label. `issue-triage.yml` handles those:

- **When it is opened**, the bot adds `needs-info` and asks the reporter to edit in the sections, with the headings of each form ready to copy.
- **When it is edited** and has a heading for every required field of one form, the bot adds that form's labels and clears `needs-info`. A bug report without a log link keeps `needs-info` and gets the log request, unless `require_log` is `false`.
- **An issue with any label** other than `needs-info` or `stale` skips the form check, so labeling one by hand is enough. `bug` still brings the log request, unless `require_log` is `false`. Remove `needs-info` by hand as well, or `stale-issues` still closes it.
- **An older issue** is never asked on its own. Run the stub by hand with its number to ask.

---

## Adding a repo

1. Add the stub set for its kind to `.github/workflows/`, guarded to that repo.
2. Add a row to `targets.json`:
   ```json
   { "repo": "script.example", "name": "Example", "tid": "123456", "version_eg": "1.0.0" }
   ```
3. Include the repo in the `SYNC_TOKEN` PAT with Contents write.
4. Add a `DEPLOY_TOKEN` secret to the repo for deploy.
5. Copy `examples/dependabot.yml` to `.github/dependabot.yml` and replace `OWNER`.
6. With the `close-translation-prs` stub, add the policy from **Allowing `pull_request_target`**.

Add-ons and skins are detected from `addon.xml`. A repo without one, like kdk and KodiDevKit, sets `"kind": "validator"` in its row and needs only steps 1 to 3.

---

## Secrets

Two personal access tokens, plus the automatic one.

| Secret | Lives in | Grants | Used by |
|---|---|---|---|
| `SYNC_TOKEN` | this repo | Contents write on every repo in `targets.json` | `sync-templates` to push rendered templates |
| `DEPLOY_TOKEN` | each add-on and skin repo | Contents write on the deploy target repo | `deploy-to-repo` to commit the packaged zip |
| `GITHUB_TOKEN` | automatic | whatever the stub's `permissions:` block grants | everything else |

Secrets live in GitHub Actions settings, never in the repo.

### Creating one

Both are fine-grained tokens. Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token.

| Field | `SYNC_TOKEN` | `DEPLOY_TOKEN` |
|---|---|---|
| Resource owner | the account owning the repos | the same account |
| Repository access | Only select repositories | Only select repositories |
| Select | every repo in `targets.json` | the deploy target repo only |
| Permissions > Contents | Read and write | Read and write |

Contents is the only permission either needs. Metadata read is added automatically and cannot be removed. Do not grant Actions or Workflows. Nothing here writes to `.github/workflows`, and withholding it means a leaked token cannot rewrite CI.

The token's own name is a label and is referenced nowhere. The secret name is the one that has to be exact.

A token that lapses breaks the deploy that day, and the failure reads `fatal: Authentication failed`, which does not look like an expiry. Either set no expiration or record the renewal date somewhere visible.

### Storing one

Repo > Settings > Secrets and variables > Actions > New repository secret.

Stubs pass secrets down with `secrets: inherit`, so a reusable sees whatever the calling repo holds. A missing or expired token in one repo does not affect the others.

Values cannot be read back, but names and dates can:

```
gh api repos/OWNER/REPO/actions/secrets --jq '.secrets[] | "\(.name)  \(.updated_at[:10])"'
```

---

## Versioning

Tags are immutable and annotated. A release is a new `x.y.z`, and no tag is ever moved onto a later commit.

```
git tag -a vX.Y.Z -m vX.Y.Z
git push origin vX.Y.Z
```

### When to tag

Once a month, between the 1st and the 8th, and only when something a stub runs has changed since the last tag. This prints nothing when no tag is needed:

```
git diff --stat $(git describe --tags --abbrev=0) -- .github/workflows '.github/requirements-*.txt' vendor ':!.github/workflows/sync-templates.yml'
```

Templates, `targets.json`, `sync-templates.yml` and docs work from `main` and never need a tag. A fix that a repo is waiting for is tagged right away.

### How a repo moves to a tag

Nothing picks a tag up until a consumer changes its `uses:` line, and Dependabot does that part. Its `github-actions` ecosystem reads reusable `uses:` refs, so each repo gets a PR for the new tag and its own CI is the gate. With `examples/dependabot.yml` that PR comes on the 8th of the month and moves all of the repo's stubs at once. Dependabot holds a new tag back for 3 days, and the `cooldown` exclude in that file lifts this for the tags here. A repo that needs a tag sooner takes it by editing its stubs by hand.

A moving `v1` would do the opposite: force-pushing it fires an untested change into every consumer at once, including adopters whose repos cannot be tested from here. Raise the major for a change consumers have to adapt to. Either way the tag a repo is on keeps working, so a repo whose deploy a release breaks just stays where it is.

`uses:` takes no expressions, so each stub carries the tag literally. Grouping the Dependabot updates is what keeps that one review instead of eight.

A stub on an older tag is out of date only when its reusable, or a path that reusable fetches from here with `sparse-checkout`, has changed since that tag.

`v1` is frozen at its last release, `v1.3.0`, for anything still pinned to it.

This repo has to be public, because the consumers are.

A private repo's reusables reach only the owner's **private** repos. Setting access to "Accessible from repositories owned by the user" does not extend them to the owner's *public* repos. A public consumer calling a private reusable fails at zero seconds with a startup failure and no error naming the cause, so it reads like a broken workflow rather than a permissions rule.

Being public is safe here. The repo holds only CI configuration; secrets are Actions secrets and never live in files.

---

## Adapting it

This is set up for one specific account. To run the same pattern on another:

1. Fork this repo and keep it public, or copy it privately and accept that only repos under the same account will be able to call it.
2. Create the deploy target repo with a `main` branch, one directory per channel, containing `_repo_generator.py`. `deploy-to-repo` runs that script inside the target to rebuild `addons.xml`, and fails at the last step without it. Pass the repo's name to `deploy-to-repo` as `repo_target`.
3. Create `SYNC_TOKEN` here, scoped to the repos listed in `targets.json`.
4. For each add-on or skin repo, copy a stub set from `examples/`, add a `targets.json` row, and add `DEPLOY_TOKEN`.
5. Tag `v1.0.0` and pin the stubs to it.

The reusables take the account from `github.repository_owner`, so nothing here needs renaming. The account appears only in each stub's `if: github.repository ==` guard, which is what stops a fork from running against the original repos. Set it before enabling Actions.

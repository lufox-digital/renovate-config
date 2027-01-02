# renovate-config

Org-wide Renovate shared configuration preset for Lufox.

## What this provides

- **Stability delay**: New releases must be published for at least 3 days before Renovate will create update PRs (`minimumReleaseAge: "3 days"`). This reduces exposure to compromised versions that are typically detected and yanked within hours.
- **Vulnerability alerts**: Renovate will create PRs for known vulnerabilities and label them with `security` for easy triage.
- **Deny-listed versions**: Known compromised package versions are blocked via `allowedVersions` rules, preventing Renovate from ever proposing an update to those versions.
- **TYPO3 majors are left to the maintainer**: Renovate proposes no major update to a `typo3/cms-*` package or to `typo3/testing-framework`, also not on the dependency dashboard, because widening the supported core range is a framework-support decision rather than a dependency update. The maintainer raises the range by hand together with the CI matrix and the version sweep. Patches and minors inside the supported majors, and vulnerability alerts, are unaffected.
- **Go modules are tidied**: Renovate runs `go mod tidy` after each Go module update (`gomod.postUpdateOptions: ["gomodTidy"]`), so an update pull request no longer leaves the previous version's checksums in `go.sum` for a `go mod tidy` pre-commit check to refuse. `postUpdateOptions` merges, so a repository that sets its own list keeps this entry.
- **Go and `golang.org/x` move together**: Renovate raises the Go version and the `golang.org/x` modules in one pull request, also when a module is only an indirect line of `go.mod`. Both hold a copy of the HTTP/2 code, so `govulncheck` stays red when only one is updated. Modules without a released version (`v0.0.0-<date>-<commit>`) and all other indirect modules are not raised.
- **Python lock files are refreshed weekly**: For the pep621 manager (`uv.lock` and `pdm.lock` next to a `pyproject.toml`) lock-file maintenance is on (`pep621.lockFileMaintenance.enabled: true`). Renovate tracks only the dependencies `pyproject.toml` declares, so without it a transitive pin stays where it was locked until someone re-locks by hand, also when an advisory lists that version. The pull request runs from Monday to Wednesday (`lockFileMaintenance.schedule: ["* * * * 1-3"]`, in UTC unless the repository sets `timezone`), and automerges once its checks pass. A repository can set its own `lockFileMaintenance.schedule`. Renovate's default window, Monday before 04:00, is too short: Renovate visits a repository at changing times and can miss it for weeks. Until Wednesday a second refresh can follow when newer versions appear after the first one. It skips the stability delay: the re-locked versions carry no release timestamp, and without the exception (`minimumReleaseAge: null` for pep621 `lockFileMaintenance`) the `renovate/stability-days` status stays pending and the pull request never merges.
- **JavaScript lock files are refreshed weekly**: Lock-file maintenance is also on for the npm and bun managers (`package-lock.json`, `bun.lock`), for the same reason and on the same schedule, and it automerges once its checks pass. It runs in its own branch (`renovate/js-lock-file-maintenance`), apart from the pep621 refresh: Renovate takes the settings of a shared branch from its first update, so the pep621 exception could otherwise remove the npm age. For npm the three days stay in force: Renovate passes `--before=<date>`, so npm locks no younger version. The exception is a range in `package.json` that only a younger version can meet: Renovate then repeats the whole run without the date, and that refresh can hold other young versions too. For bun they do not: Renovate passes no age to bun, so a refreshed `bun.lock` can hold a version published the same day. A repository closes that gap with `minimumReleaseAge = 259200` (seconds) under `[install]` in its `bunfig.toml`. The npm manager also refreshes `pnpm-lock.yaml` and `yarn.lock`; Renovate passes no age to pnpm or Yarn here, so they hold back only what their own configuration (`minimumReleaseAge` in `pnpm-workspace.yaml`, `npmMinimalAgeGate` in `.yarnrc.yml`) sets; Yarn 1 has no such setting. Composer and other lock files are unaffected.
- **Framework-pinned tooling majors**: Renovate proposes no major update to `saschaegerer/phpstan-typo3`, because each of its majors targets one TYPO3 major and so belongs to the same support decision as the core range. A `phpunit/phpunit` major opens no pull request either; it is listed on the dependency dashboard and starts only when someone ticks it there, because in a TYPO3 extension `typo3/testing-framework` decides which PHPUnit can run, while packages without a framework still need to learn that a new major exists. The ticked pull request carries `deps-no-automerge`.
- **The PHP constraint is left to the maintainer**: Renovate proposes no change to the `php` entry of a `composer.json`, also not on the dependency dashboard, because the PHP range a package supports is a release decision made together with the CI matrix. Renovate rewrote such a range: it replaced `~8.3.0||~8.4.0||~8.5.0` with an exact `8.6.0`, and the org auto-merge workflow merged that pull request because it carried no `deps-no-automerge` label. Other pull requests replaced a range such as `>=8.1.0 <8.4.0` with `<8.7.0`, which drops the lower bound and so declares PHP 5 supported. Any range Renovate writes promises PHP versions the CI matrix never ran.
- **Other runtimes get no hold rule**: The preset holds only the `php` entry of `composer.json`. Docker base images, the `go` and `toolchain` directives of `go.mod`, `requires-python`, `engines.node` and the runtime versions in workflows get no hold beyond the rules above, so Renovate proposes whatever its manager computes for them, and a range with an upper bound can have that bound raised. An application or an image ships the runtime it was built and tested with, and a Node.js or Python constraint in a PHP package belongs to its build tooling.
- **Automerge waits for every check**: Renovate does not use GitHub's native auto-merge (`platformAutomerge: false`). Native auto-merge waits only for required checks: a repository that requires none merges at once, while its checks still run, and a merge queue takes the pull request while an optional check is red. Renovate merges the pull request itself once all checks are green, or adds it to the merge queue when the branch has one. An optional check that is always red or stays cancelled therefore holds the update. Renovate needs at least one check that passes; a repository without any check sets `"ignoreTests": true` in its own `renovate.json`, never in this preset, because it would skip the real checks of every other repository. A repository that sets `platformAutomerge: true` in its own `renovate.json` keeps native auto-merge.
- **Majors and replacements wait for a person**: Such a pull request carries the label `deps-no-automerge` and Renovate does not arm auto-merge on it (`automerge: false`), also when the repository sets `automerge: true` at the top level of its own `renovate.json`. A `packageRules` entry of the repository still overrides the preset. There is one exception, for some updates of tests, development tools and workflows. Who may release them, under which conditions and in which order, is in [AGENTS.md of `lufox-digital/.github`](https://github.com/lufox-digital/.github/blob/main/AGENTS.md#held-dependency-pull-requests); without reading it, treat every held pull request as waiting for a person.
- **Guzzle majors are grouped**: Major updates of `guzzlehttp/*` packages arrive in one pull request, because the packages require each other's majors — `guzzlehttp/oauth-subscriber` 1.x needs Guzzle 8, 0.9.x needs Guzzle 7 — and an update of one alone cannot resolve `composer.lock`.
- **The skill-repo-skill hooks are raised once, to 5.1.0**: From that version on, the hooks of `lufox-digital/skill-repo-skill` (former name `netresearch/skill-repo-skill`) fetch their check script from `main` at run time, so a newer `rev` in a `.pre-commit-config.yaml` changes nothing. Renovate raises an older `rev` to 5.1.0, merges that pull request by itself once its checks pass, and proposes no later release. CI validates every public skill repository with the validator on `main` in any case. The rule reaches a repository that uses this preset and pins a version tag. In any other repository, such as a private one without a Renovate configuration or one that pins a commit hash, set `rev` to `v5.1.0` by hand. When the hook definitions or the launcher change, raise the version in this rule. The other pre-commit hooks keep their updates.
- **Updates ready in the same run** can share a pull request. Renovate groups pre-commit hooks and Playwright development dependencies separately for minor and patch updates. Digest and pinDigest updates keep their own group. None of these groups requires a second update or a weekly window. Existing release age checks still apply. Removing the Monday window can increase pull request volume for frequently rebuilt images.

## Usage

In each repository's `renovate.json`, replace the default preset:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>lufox-digital/renovate-config"
  ]
}
```

This replaces `"config:recommended"` (which is already included in this preset).

## GitHub Actions pinning

Org policy (see the [SHA-Pinning Policy ADR](https://github.com/lufox-digital/.github/blob/main/docs/design/sha-pinning-policy.md)):

- **Third-party actions** are pinned to a full commit SHA.
- **Org-owned resources** (`lufox-digital/**` actions and reusable workflows) are referenced by branch (`@main`), never SHA-pinned, so first-party fixes reach every consumer without a digest-bump PR per repo.

The default preset does not pin. A repo that wants Renovate to maintain third-party SHA pins extends the `:pinning` sub-preset, which bundles `helpers:pinGitHubActionDigests` with the `lufox-digital/**` exemption already applied last (so the exemption always wins):

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>lufox-digital/renovate-config:pinning"]
}
```

Do **not** add `helpers:pinGitHubActionDigests` directly — it pins org-owned resources too. Use the `:pinning` sub-preset so the exemption cannot be omitted.

## Adding a deny-listed version

When a supply chain attack is discovered in a package version:

1. Edit `default.json` in this repository.
2. Add a new entry to `packageRules`, or extend an existing entry's `allowedVersions` string. For example, to block `example-pkg@2.0.0`:

   ```json
   {
     "description": "Deny-list compromised package versions (supply chain attacks)",
     "matchPackageNames": ["example-pkg"],
     "allowedVersions": "!=2.0.0"
   }
   ```

   If the package already has an entry, append the new version constraint:

   ```json
   "allowedVersions": "!=1.14.1, !=0.30.4, !=1.15.0"
   ```

3. Commit and push to `main`. All repositories extending this preset will pick up the change on their next Renovate run.

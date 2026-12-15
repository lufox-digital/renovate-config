# renovate-config

Org-wide Renovate shared configuration preset for Lufox.

## What this provides

- **Stability delay**: New releases must be published for at least 3 days before Renovate will create update PRs (`minimumReleaseAge: "3 days"`). This reduces exposure to compromised versions that are typically detected and yanked within hours.
- **Vulnerability alerts**: Renovate will create PRs for known vulnerabilities and label them with `security` for easy triage.
- **Deny-listed versions**: Known compromised package versions are blocked via `allowedVersions` rules, preventing Renovate from ever proposing an update to those versions.
- **TYPO3 majors are left to the maintainer**: Renovate proposes no major update to a `typo3/cms-*` package or to `typo3/testing-framework`, also not on the dependency dashboard, because widening the supported core range is a framework-support decision rather than a dependency update. The maintainer raises the range by hand together with the CI matrix and the version sweep. Patches and minors inside the supported majors, and vulnerability alerts, are unaffected.
- **Go modules are tidied**: Renovate runs `go mod tidy` after each Go module update (`gomod.postUpdateOptions: ["gomodTidy"]`), so an update pull request no longer leaves the previous version's checksums in `go.sum` for a `go mod tidy` pre-commit check to refuse. `postUpdateOptions` merges, so a repository that sets its own list keeps this entry.
- **Python lock files are refreshed weekly**: For the pep621 manager (`uv.lock` and `pdm.lock` next to a `pyproject.toml`) lock-file maintenance is on (`pep621.lockFileMaintenance.enabled: true`). Renovate tracks only the dependencies `pyproject.toml` declares, so without it a transitive pin stays where it was locked until someone re-locks by hand, also when an advisory lists that version. The pull request runs on Renovate's default schedule ("before 4am on monday") and automerges once its checks pass. It skips the stability delay: the re-locked versions carry no release timestamp, and without the exception (`minimumReleaseAge: null` for pep621 `lockFileMaintenance`) the `renovate/stability-days` status stays pending and the pull request never merges. npm, Composer and other lock files are unaffected.
- **Framework-pinned tooling majors**: Renovate proposes no major update to `saschaegerer/phpstan-typo3`, because each of its majors targets one TYPO3 major and so belongs to the same support decision as the core range. A `phpunit/phpunit` major opens no pull request either; it is listed on the dependency dashboard and starts only when someone ticks it there, because in a TYPO3 extension `typo3/testing-framework` decides which PHPUnit can run, while packages without a framework still need to learn that a new major exists. The ticked pull request carries `deps-no-automerge`.
- **The PHP constraint is left to the maintainer**: Renovate proposes no change to the `php` entry of a `composer.json`, also not on the dependency dashboard, because the PHP range a package supports is a release decision made together with the CI matrix. With its default range strategy Renovate widens the range of a TYPO3 extension, or a range written with spaces such as `"~8.3.0 || ~8.4.0"`, and replaces any other range that the new version falls outside of: it replaced `~8.3.0||~8.4.0||~8.5.0` with an exact `8.6.0`, and the org auto-merge workflow merged that pull request because it carried no `deps-no-automerge` label. A widened range would promise a PHP version the CI matrix never ran.
- **Other runtimes get no hold rule**: The preset holds only the `php` entry of `composer.json`. Docker base images, the `go` directive, `requires-python`, `engines.node` and the runtime versions in workflows get the same rules as every other dependency, so whether Renovate proposes an update depends on its manager: an open range such as `>=3.10` or `>=20` is never rewritten, an exact one such as `==3.14.*` is replaced, and the `go` directive is raised only under `rangeStrategy: "bump"`. An application or an image ships the runtime it was built and tested with, whereas a library's `php` entry promises an environment the library does not ship.
- **Guzzle majors are grouped**: Major updates of `guzzlehttp/*` packages arrive in one pull request, because the packages require each other's majors — `guzzlehttp/oauth-subscriber` 1.x needs Guzzle 8, 0.9.x needs Guzzle 7 — and an update of one alone cannot resolve `composer.lock`.
- **Digest updates are batched weekly**: All `digest` and `pinDigest` updates of a repository (container base images such as `php:8.5-cli`, SHA-pinned third-party actions whose major tag was re-pointed) arrive in one pull request, `digest updates`, opened Monday before 05:00 UTC (Renovate's default timezone; a repository that sets `timezone` gets it in its own). Renovate creates the pull request only in that window; one that is still open afterwards keeps receiving newer digests on other days. A digest moves on every upstream rebuild of the same tag, and one automerged pull request per rebuild per repository added noise without a review. Vulnerability alerts ignore this schedule.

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

# Versions Renovate does not order or filter as expected

Read from and run through Renovate 45.44.5 (`filterVersions`,
`applyVersionCompatibility`, `applyExtractVersion`). Re-verify per pin.

## Which option does what

The steps run in this order for every release of the registry:

1. `extractVersion` runs on the raw version. The part it extracts becomes the
   version. A release it does not match is dropped.
2. `versionCompatibility` splits the rest into `version` and `compatibility`.
   Only releases with the same `compatibility` as the current value stay, and
   from here on only `version` is compared. Renovate puts the suffix back when
   it writes the file.
3. `versioning` decides what is a valid version. Invalid ones are dropped.
4. `maxMajorIncrement` (default 500), `allowedVersions`, then `ignoreUnstable`
   filter what is left.

`allowedVersions`, `extractVersion` and `versioning` cannot share a rule with
`matchUpdateTypes`: Renovate refuses the config.

## Recipes

| the versions look like | write | why not the obvious choice |
| --- | --- | --- |
| `2.14.0-1`, `2.17.0-1` (packaging revision) | `versioning: "regex:^(?<major>\\d+)\\.(?<minor>\\d+)\\.(?<patch>\\d+)-(?<build>\\d+)$"` | semver reads `-1` as a pre-release, so `ignoreUnstable` drops every update |
| `trixie-20261020` (codename and date) | `versioning: "regex:^(?<compatibility>[a-z]+)-(?<major>\\d{4})(?<minor>\\d{2})(?<patch>\\d{2})$"` with `matchDatasources: ["docker"]` | 8 digits in `major`: from December to January the difference exceeds `maxMajorIncrement` |
| `33.2.0-jre` next to `33.2.0-android` | `versionCompatibility: "^(?<version>.+)-(?<compatibility>jre\|android)$"` (without the backslash, which only escapes the table) | `allowedVersions: "/-jre$/"` runs after the suffix is stripped and rejects every release |
| `@scope/name@2.6.11` as release tag, `2.6.11` in the file | `extractVersion: "^(?:@scope/name@)?(?<version>.+)$"` | a mandatory prefix drops releases without it |

- Docker tags such as `3.12-slim` need no recipe: `docker` versioning already
  keeps the suffix.
- A `compatibility` group in a `regex:` versioning also keeps the variant:
  `bookworm-…` is never offered for `trixie-…`.
- Match the name exactly as `extract_deps` reports it.
  `docker.io/library/debian` and `debian` are two different names.
- Add `matchCurrentValue` when only some tags of the image have the format.
  Otherwise the rule breaks the plain ones.
- A preset may already set `versioning` or `versionCompatibility`:
  `workarounds:nodeDockerVersioning` does for `node` images. Read the current
  value with `simulate` before you add your own.

## How `allowedVersions` is read

It is a single value, so a later matching rule replaces the earlier one. The
new value must repeat any limit that should stay. `workarounds:javaLTSVersions`
(part of `config:recommended`) limits java images to LTS this way; your own
regex removes that limit unless it repeats it.

The value is tried in this order:

1. `/regex/` or `!/regex/`, against the version after `extractVersion` and
   `versionCompatibility`.
2. A range in the versioning of the dependency.
3. An npm semver range (debug line `Falling back to npm semver syntax for
   allowedVersions`).
4. Otherwise the run fails with ``Invalid `allowedVersions` ``.

With `regex:` versioning a range works only when its operand matches the regex.
With the packaging-revision regex above, `<2.17.0-0` keeps `2.15.0-1`. `<2.17`
does not match the regex, falls through to npm semver, and drops every release
because `-1` is a pre-release there. Prefer `/^2\\.15\\./`.

## rangeStrategy

The default is `auto`, and each manager resolves it (45.44.5,
`modules/manager/*/range.js`):

| `auto` becomes | managers |
| --- | --- |
| `update-lockfile` | npm, bun, deno, composer, mix, cargo, paket, bundler, gemspec, poetry, mise, terraform |
| `widen` | gleam, julia, haskell-cabal, puppet module dependencies; also npm, bun and deno `peerDependencies` and complex ranges (`a \|\| b`), mix complex ranges, composer ranges with ` \|\| ` and TYPO3 extensions, cargo ranges with `<` |
| `replace` | pep621 and every manager not listed here |
| `bump` | swift, conan |
| `pin` | circleci |

- nuget sets `rangeStrategy: "bump"` in its own manager block. That beats a
  top-level `rangeStrategy`; use a rule or the `nuget` block.
- nix ignores the option: `replace` if the input has a value, otherwise
  `update-lockfile`.
- `replace` gives no PR for a release inside the range. Set `update-lockfile` or
  `bump`, or enable `lockFileMaintenance`.
- With `bump` or `widen` for all managers, exact versions, errors or missing lock
  file updates appear in some ecosystem. Always scope with `matchManagers`.
- `rangeStrategy` cannot share a rule with `matchUpdateTypes`.

What is written:

| versioning | from | strategy | to |
| --- | --- | --- | --- |
| composer | `7.4.*`, release 7.4.23 | `bump` | `7.4.23` (exact) |
| nuget | `17.*`, release 17.14.1 | `bump` | `17.1*` (looks wrong, but this is what 45.44.5 writes) |
| terraform | `~> 4.69`, release 5.3.0 | `replace` | `~> 5.0` |
| terraform | `~> 4.69`, release 5.3.0 | `widen` | fails |
| terraform | `>= 4.69, < 5.0.0`, release 5.3.0 | `widen` | `>= 4.69, < 6.0.0` (keeps both majors) |

## Prove it

`simulate` shows that the rule sets the option, not which releases remain. Call
`check_versions` with real versions from the registry: the current one, the
expected update, and one that must be dropped. It runs Renovate's own filter and
shows the value Renovate would write. What the registry returns stays unproven.

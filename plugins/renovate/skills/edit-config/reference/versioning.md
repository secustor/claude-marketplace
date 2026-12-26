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

## Prove it

`simulate` shows that the rule sets the option, not which releases remain. Run
the regex in node against real versions from the registry: the current one, the
expected update, and one that must be dropped. Call the lookup itself unproven.

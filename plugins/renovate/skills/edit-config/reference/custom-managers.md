# Custom managers

Reach for a custom manager only when no built-in manager and no
`customManagers:*` preset covers the file **in the Renovate version the
consumer's runner pins** — not in `latest`. Order of preference:

1. **A built-in manager that exists in the pinned version.** Renovate has ~129;
   `extract_deps` with the file name and contents lists the managers that claim
   it (`matchedManagers`) and what they extract — on the debugger's version,
   which the answer names. Several claim the same name (`pyproject.toml`:
   pep621, pixi, poetry); ~11 have no file pattern and must be enabled
   explicitly (`kubernetes`, `argocd`, `tekton`, …) via `managerFilePatterns`
   in their manager block.

   Confirm on the pin before relying on a manager or deleting a regex manager:

   - The runner's pin is in its `package.json` (or the CI validator's
     `RENOVATE_VERSION`). In that install:
     `ls node_modules/renovate/dist/modules/manager/ | grep <name>`, or
     `renovate-config-validator --strict --no-global` on
     `{"<manager>":{"enabled":true}}` (an unknown manager is an error).
   - To date a fix: `sha=$(gh api repos/renovatebot/renovate/pulls/<N> --jq .merge_commit_sha)`,
     then `gh api "repos/renovatebot/renovate/compare/$sha...<tag>" --jq .status`
     per release tag — `ahead` = the tag contains it, `behind` = not. Renovate
     cuts several releases a day (`44.20.0: behind`, `44.20.1: ahead`).
   - Thresholds that retired hand-written managers: `rust-toolchain` and
     `smithy` since 43.288.0; `cargo` git-sourced dependencies
     (`git = …, tag = …` → `github-tags` / `gitlab-tags` / `git-tags`,
     `rev =` → a `git-refs` digest, `branch =` → `skipReason: git-dependency`)
     since 41.108.0, with `package =` renames only from 44.20.1
     (renovatebot/renovate#45142); `depType: workflow` for reusable-workflow
     calls since 44.43.0.

   Between deleting the regex manager and the runner reaching the floor the
   dependencies are simply undiscovered — bump the runner first, delete second,
   and say in the PR what the built-in now also raises (digest PRs for `rev`
   pins). If the built-in has a gap for the repo's real pattern, fix Renovate
   and gate the deletion on the fix reaching the pin; do not keep the regex
   manager as a permanent workaround.

   `rust-toolchain.toml` is the standing example: the built-in manager reads
   `[toolchain] channel = "…"` (and the legacy one-line file) as
   `depName: rust`, `depType: toolchain`, datasource `rust-version`; delete
   any bespoke marker above `channel`, nothing replaces it. `stable` / `beta` /
   `nightly` never produce a PR unless pinned:
   `{ matchManagers: ["rust-toolchain"], matchDepTypes: ["toolchain"], rangeStrategy: "pin" }`
   (`nightly` → `nightly-2025-10-11`). `registryUrls` and `hostRules` aimed at
   `rust-version` are inert (fixed registry).

2. **`customManagers:dockerfileVersions` / `customManagers:githubActionsVersions`
   / `customManagers:biomeVersions` …** — check the preset list of the pinned
   version. Most (`azurePipelinesVersions`, `bitbucketPipelinesVersions`,
   `dockerfileVersions`, `githubActionsVersions`, `gitlabPipelineVersions`,
   `makefileVersions`, `tfvarsVersions`) read one marker comment on the line
   **above** a variable whose name ends in `_VERSION` (`_version` in tfvars).
   `biomeVersions`, `tsconfigNodeVersions` and `valeVersions` need no marker:
   they read a URL or package name in the file itself. `mavenPropertyVersions`
   uses `<!-- renovate: depName=… -->` above a property,
   `helmChartYamlAppVersions` uses `# renovate: image=…` above `appVersion`.
   The common form:

   ```dockerfile
   # renovate: datasource=github-releases depName=nodejs/node versioning=node
   ARG NODE_VERSION=22.4.1
   ```

   ```yaml
   env:
     # renovate: datasource=crate depName=cargo-index
     CARGO_INDEX_VERSION: "0.2.7"
   ```

   Keys: `datasource=`, `depName=`, optional `packageName=`, `versioning=`,
   `extractVersion=` (`^v(?<version>.+)$` when tags are v-prefixed and the
   value is bare), `registryUrl=`. Any datasource works (`crate`, `npm`,
   `github-releases`). `githubActionsVersions` also covers `.github/actions/**`
   and `action.yml`, so a composite action's `env:` block is read. Never invent
   a marker (`# renovate-automation: rustc version` is recognised by nothing);
   a hard-coded tool version in CI without a marker is a review finding. Prefer
   this over a hand-written regex — the preset tracks Renovate's escaping rules
   and other tooling recognises the convention. None of them covers shell
   scripts (see 4). `githubActionsVersions` does nothing for `uses:` lines; the
   SHA + `# vX.Y.Z` pair there is the `github-actions` manager's own.

3. **Move the version to a file a built-in manager owns.** One place per
   version. Nuances:

   - `mise.toml` is managed only for tools the **pinned** `mise` manager maps
     (`dist/modules/manager/mise/upgradeable-tooling.js`); `extract_deps` on
     the real file must return a row, otherwise add a regex manager for that
     line. Backend-prefixed entries (`"core:rust"`, `asdf:`, `vfox:`) yield a
     prefixed `packageName` for tools that declare none; `cargo:` tools come out
     as `depName: cargo:cargo-dylint`, `packageName: cargo-dylint`, datasource
     `crate`.
   - Rust **channels** belong in `rust-toolchain.toml`, not `mise.toml`. Older
     mise / asdf / proto tables mapped `rust` to `github-tags` /
     `rust-lang/rust`, so `stable` and `nightly-<date>` were
     `skipReason: invalid-value` and only a plain `1.89.1` moved; main now maps
     them to the `rust-version` datasource with `packageName: rust` (rules on
     `matchPackageNames: ["rust-lang/rust"]` stop matching there — use
     `matchDatasources: ["rust-version"]`). Check the pinned
     `upgradeable-tooling.js`.
   - The argument for `mise.toml` over `with:` inputs of `actions/setup-node`,
     `pnpm/action-setup`, `dtolnay/rust-toolchain`, `astral-sh/setup-uv`,
     `jdx/mise-action` is **single-sourcing, not visibility**: those inputs are
     extracted as `depType: uses-with` for actions listed in the manager's
     `community.ts` (an unmapped action yields nothing). Two copies mean two
     PRs, and a major-only `node-version: "24"` moves only on majors.
   - A version deliberately mirrored in two files must be extracted from both
     and grouped under one `groupName` (`reference/matchers-and-rules.md`,
     Grouping); otherwise the copy drifts and a CI equality check turns the
     next automerged bump red.

   Locations no manager reads at all: `run: npx --yes tool@1.2.3` in a workflow
   step, a download URL plus SHA-256 in a shell script, a `with:` input of an
   unmapped action, a same-repo `uses: ./.github/workflows/x.yml` (parsed as
   `kind: local`, by design — usable when a self-call must keep an OIDC
   `job_workflow_ref` on a ref), a `[workspace.metadata.dylint] libraries = […]`
   table in `Cargo.toml`. Make the tool a lockfile-pinned devDependency, or
   hoist the version into a `_VERSION` variable with a marker.

   A download pinned by version **and** checksum needs both to move in one
   update: capture the SHA-256 as `currentDigest` and use a datasource that
   computes the new one. `github-release-attachments` does (it finds the asset
   whose hash is `currentDigest` in the `currentValue` release, from a
   `SHASUMS`-style file or by hashing the asset, and returns the matching
   hash for `newValue`; sha256/sha512). Tracking only the version breaks the
   install at the checksum step; removing the verification is not the fix.

4. **A `customType: regex` manager** when none of the above fits. When the
   value lives in a table no manager owns, a regex manager on a datasource
   that already lists the versions (`datasourceTemplate: "github-releases"`,
   `depNameTemplate: "Org/repo"`) beats publishing to a private registry only
   to give the `crate` datasource something to read.

   Run `extract_deps` on the real file first. If a built-in manager already
   returns the dependency, a regex manager on the same file updates the same
   version a second time: under a different `depName` that is a second branch
   for the same change, which conflicts once either merges. Use the built-in
   row (or disable that manager for the file) instead.

   State the limit when you offer a custom manager: it edits only the matched
   file. A lock file stays stale in that PR, and a frozen install fails.

## Structured files: jsonata

For JSON, YAML and TOML files a `jsonata` manager is easier to read than a
regex:

```json5
{
  customManagers: [
    {
      customType: "jsonata",
      fileFormat: "yaml", // json, yaml or toml
      managerFilePatterns: ["tools.yaml"],
      matchStrings: ['tools.{ "depName": repo, "currentValue": version }'],
      datasourceTemplate: "github-releases",
    },
  ],
}
```

Against `tools: [{ repo: cli/cli, version: v2.0.0 }]` this gives
`{ depName: cli/cli, currentValue: v2.0.0, datasource: github-releases }`. The
result must contain, or a template must add, `depName`, `currentValue` and
`datasource`.

A jsonata manager knows the value but not its position. Renovate searches the
file for the current value and checks the result by extracting again. When the
version and the digest change together, it also needs `depName` as text in the
file; without it the log says `Cannot find replaceString in current file
content`. Use a regex manager in that case.

## Writing a regex manager

Start from the upstream marker regex and change only the assignment tail. The
example tracks a shell variable; the marker sits on the line above, exactly as
the presets expect:

```bash
# renovate: datasource=github-releases depName=jqlang/jq extractVersion=^jq-(?<version>.+)$
JQ_VERSION="1.7.1"
```

```json5
{
  customManagers: [
    {
      customType: "regex",
      description: "Track *_VERSION variables in scripts/ via # renovate: markers",
      managerFilePatterns: ["/^scripts/.+\\.sh$/"],
      matchStrings: [
        // customManagers:githubActionsVersions' regex with its YAML tail
        // `_VERSION\s*:\s*` replaced by the shell tail `_VERSION=`
        "# renovate: datasource=(?<datasource>[a-zA-Z0-9-._]+?) depName=(?<depName>[^\\s]+?)(?: (?:lookupName|packageName)=(?<packageName>[^\\s]+?))?(?: versioning=(?<versioning>[^\\s]+?))?(?: extractVersion=(?<extractVersion>[^\\s]+?))?(?: registryUrl=(?<registryUrl>[^\\s]+?))?\\s+[A-Za-z0-9_]+?_VERSION=[\"']?(?<currentValue>.+?)[\"']?\\s",
      ],
    },
  ],
}
```

Against the file above this extracts `{ datasource: github-releases, depName:
jqlang/jq, extractVersion: ^jq-(?<version>.+)$, currentValue: 1.7.1 }` (RE2
1.26.1, node `RegExp` and Python agree). The upstream regexes live in
`lib/config/presets/internal/custom-managers.preset.ts` (source) or
`node_modules/renovate/dist/config/presets/internal/custom-managers.preset.js`
(an install). Tails per file type: `\s(?:ENV|ARG)\s+[A-Za-z0-9_]+?_VERSION[ =]`
(Dockerfile), `_VERSION\s*:\s*` (YAML), `_VERSION\s*:*\??=\s*` (Makefile).

- `managerFilePatterns` (not `fileMatch`, which no longer exists): globs, or
  regexes written `/…/`. `run_config` migrates the old key and shows the new
  spelling.
- Required capture groups or templates: `depName` (or `packageName`),
  `currentValue`, `datasource`. Optional: `versioning`, `extractVersion`,
  `registryUrl`, `currentDigest`, `depType`, `indentation`. Fixed values can be
  templates instead of groups (`datasourceTemplate`, `depNameTemplate`,
  `versioningTemplate`). A **misspelled group name (`datasoure`) is not an
  error — the manager extracts nothing and logs at trace level.** Re-typing the
  marker regex by hand is where those typos come from.
- `matchStringsStrategy`: `any` (default, each string independent), `recursive`
  (the next regex searches the FULL match of the previous one, not a capture
  group; the groups of all levels are merged), `combination` (all matches in the
  file contribute groups to ONE dependency).
- The default registries of the datasource apply. `maven` means Maven Central
  only: androidx also needs `https://maven.google.com`. `rpm` has no default and
  needs the URL of the repository with its `repodata`.
- A commit SHA with a version comment: capture both in one match and use
  `github-tags`:
  `ref: (?<currentDigest>[a-f0-9]{40}) # (?<currentValue>v\\S+)`.
- A Maven property that overrides the version of a remote parent is not
  extracted. Import the BOM, or extend `customManagers:mavenPropertyVersions` and
  put `<!-- renovate: depName=group:artifact -->` on the line above. The property
  name must end in `.version`, and the file must be a `pom.xml`.
- Several keys in any order inside one match need lookahead, which RE2 refuses
  (`invalid perl operator: (?=`). The only workaround is one `matchStrings`
  entry per key ordering — a Cargo `package` / `git` / `tag` inline table takes
  six. Record the reason in `description` so nobody retries collapsing them;
  that maintenance cost is the argument for a built-in manager whenever one
  exists.
- Private registry, in this order: declare it where the built-in manager reads
  it (`maven.repositories` in `smithy-build.json`, `.npmrc` scope mapping); in
  a regex manager `registryUrlTemplate` (templates may use `{{repository}}` and
  other fields) or `registryUrl=` in the marker; a `packageRules` entry with
  `registryUrls` last — built-in managers have no `registryUrlTemplate`, and a
  registry set in a rule is invisible to anyone reading the manifest. Custom
  crate registries additionally need the **global** `allowCustomCrateRegistries:
  true` (`crate datasource: allowCustomCrateRegistries=true is required for
  registries other than crates.io, bailing out`); a repo config cannot set it,
  so the repo must run on a self-hosted runner that does.
- `autoReplaceStringTemplate` when the value to rewrite is not just the
  version (`{{{depName}}}:{{{newValue}}}{{#if newDigest}}@{{{newDigest}}}{{/if}}`).
  Without a template Renovate replaces every occurrence of `currentValue`
  inside the match, and nothing outside it. A text that is not found logs
  `Cannot find replaceString in current file content` at INFO and leaves the
  file unchanged, so no PR appears unless the branch has other changes. A
  template that does not produce what the regex reads ends in `Value is not
  updated` and `update-failure` (`debugging.md`, "Failed or empty updates").
- Rules targeting these deps use `matchManagers: ["custom.regex"]`.
- `customManagers` is `mergeable: true`: a repo's array is appended to the
  preset's, not swapped in.

## RE2, not JavaScript

All `matchStrings`, `extractVersion`, `versionCompatibility`, `/…/` matchers
and `managerFilePatterns` regexes compile with RE2. RE2 has **no lookahead,
no lookbehind, no backreferences**; when RE2 loads, an unsupported construct is
a config validation error (`invalid perl operator: (?=`), the config is
refused, nothing degrades. Named groups, `\d`, `\s`, `\xHH`, non-greedy
quantifiers are fine.

The exception is the environment, not the engine: when the `re2` native module
does not match the Node ABI (an npx cache built under another Node major; Node
26 against renovate's `engines ^24.11.0`), `renovate-config-validator` prints
`WARN: RE2 not usable, falling back to RegExp: regex validation may be
inaccurate` and passes lookaheads that fail at run time. Treat that WARN as
"this run proved nothing about regexes": fix the environment (Node 24, a fresh
install) or test with `re2` directly.

Two constructs diverge *silently* between RE2 and a JS regex tester:
`[[:alpha:]]` (POSIX class in RE2, a bracket expression in JS) and `\p{L}`
without the `u` flag. regex101's "Golang" flavour is the closest tester.

A capture group used as a split delimiter is load-bearing; making it
non-capturing drops the separators.

## Proving a custom manager

The same steps prove a `regex` and a `jsonata` manager:

1. `run_config` the edited config.
2. `extract_deps` with that `runId`, the real file's path from the repository
   root as `fileName` and its text as `content`. The `runId` applies the
   config's `enabled`, `enabledManagers`, `managerFilePatterns`, `ignorePaths`,
   `includePaths` and `customManagers`, also from presets. Without MCP:
   `rcd extract <file> --config renovate.json`, run from the repository root.
3. Read your block's section: the rows, `notes`, and `explanation` (what each
   `matchStrings` entry did and why a match was discarded). No section: `claims`
   says why the block did not run, `fileSelection` what the path options did.
4. `simulate` on the same `runId` with the row's `dep` object, not the whole
   row. It shows which rules apply (`matchManagers: ["custom.regex"]`,
   grouping, automerge).

To try a block that is not in a config yet, pass it as `customManager` (MCP
only).

Check `depName`, `currentValue`, `datasource` and the `versioning` you expect.
No row means the pattern, a group name or the file pattern is wrong; do not
adjust the file to fit the regex.

What this does not prove:

- **The lookup and the write-back.** A manager can extract correctly and still
  fail to write the update (`autoReplaceStringTemplate` above).
- **RE2.** rcd runs patterns as JavaScript `RegExp`. It flags lookaheads,
  lookbehinds and backreferences: Renovate refuses them, whatever rcd
  extracted. RE2-only syntax such as `(?i)` or `(?P<name>…)` fails in rcd and
  works in Renovate.

For those, run Renovate itself. In a throwaway clone, overwrite the repo config
with the manager under test and commit it (do not `rm` a tracked
`renovate.json`; Renovate reads the git file list and aborts with `Repository
has changed during renovation`), then
`RENOVATE_PLATFORM=local RENOVATE_REQUIRE_CONFIG=optional GITHUB_COM_TOKEN=$(gh auth token) LOG_LEVEL=debug npx -y renovate@<pinned> --dry-run=extract 2>&1 | grep -iE 'depName|skipReason'`.
`--dry-run=lookup` also prints the branch names it would create.

If a lookup step is involved (`extractVersion`,
`versionCompatibility`), remember `extractVersion` rewrites the version
Renovate *writes back*; it cannot strip a suffix the registry needs. A regex
manager can extract correctly and still fail to write the update — see
`autoReplaceStringTemplate` above.

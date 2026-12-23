# packageRules: how they merge, match and fail

Everything here was verified against Renovate 44.x through the debugger's
`run_config` / `get_provenance` / `simulate`, or read from Renovate's source at
the stated version. Re-verify on the pinned version the tools report before
quoting a number; items marked "reported" were not exercised live.

## Merge order

1. `extends` resolves depth-first. Each preset's children are merged first, in
   `extends` order, then the preset's own body. The extending file's own body is
   applied last, so **the file wins over what it extends** for scalar keys.
2. Options flagged `mergeable: true` **concatenate** across every layer
   (provenance action `concat`): `packageRules`, `customManagers`, `hostRules`,
   `addLabels`, `description`, `onboardingConfig`. Nothing is replaced; a repo's
   `customManagers` array is appended to the preset's, not swapped in.
   `schedule` is **not** mergeable: the last layer wins, so extending two
   `schedule:*` presets at the top level keeps only the second. Check any option
   with `get_option_docs <name>` (`mergeable`). Under `config:recommended` the
   repo's own `packageRules[0]` sits at merged index ~713 of ~714. Renovate's
   own messages cite the merged, 0-based index; the validator cites the file's
   index. Say which one you mean.
3. Preset dedupe compares the exact string per ancestor chain: `github>o/r`,
   `o/r`, `github>o/r#v1` and `github>o/r//default#v1` are four presets, and a
   file reached under two spellings is merged twice — doubling its
   `packageRules`, `addLabels` and every other mergeable array. One spelling per
   preset; read `treeSummary.duplicates` in the digest.
4. At apply time every rule is evaluated in merged order against one
   dependency; each matching rule merges its options over the previous ones.
   **Later rules win per key.** Your rules are last, so they win — but only for
   the keys they set. A rule that matches and sets nothing you care about
   changes nothing.
5. Order per update: packageRules, then the update-type block for this update
   (`major`, `minor`, `patch`, `pin`, `digest`, `replacement`), then
   packageRules again, matched anew (`flatten.ts`). For `lockFileMaintenance`:
   block, rules, block, rules.
   - A matching rule that sets a key directly beats the block for that key,
     whether the block is top-level, from a preset, or nested in the same rule.
     A rule's `automerge: true` therefore automerges majors despite a preset's
     `major: { automerge: false }`. To keep majors out, use
     `matchUpdateTypes: ["!major"]` on the rule.
   - The block wins only over top-level values and when no matching rule sets
     the key: top-level `automerge: false` with `minor: { automerge: true }`
     **does** automerge minors.
   - Each rule is matched against the config as changed by the rules before it,
     so `matchJsonata: ["groupName = 'x'"]` sees a `groupName` that an earlier
     rule set.
   - rcd at 45.44 does neither: it applies the rules once and matches each rule
     against the initial input. It reports the block value (`flattened.merged`)
     where Renovate keeps the rule's value, and `no-match` where an earlier
     rule supplies the value.
6. A manager block (`npm: {…}`, `nuget: {…}`, `dockerfile: {…}`) is merged over
   the top level for that manager only, and for array options it **replaces**.
   `:ignoreModulesAndTests` uses this: its `nuget.ignorePaths` drops the
   `**/test/**` globs so .NET test projects stay managed.
7. Renovate runs config migration **twice**: on the raw file, and again on the
   resolved config after presets. The second pass flattens `packageRules`
   nested inside a rule (the result of `extends: ["group:x"]` in a rule) and
   normalises `groupName: ["X"]` to `"X"`. Configs that only work because of
   that second pass are working by side effect.

## Matchers

All `match*` keys in one rule are ANDed. "A or B" is two rules that set the
same option: a first-party release-age exemption is one rule per identity
(`matchSourceUrls`, `matchRegistryUrls`, a namespace in `matchPackageNames`,
and `owner/repo` names for the `github-actions` manager), each with
`minimumReleaseAge: null`. The string syntax inside every list
(`matchPackageNames`, `matchDepNames`, `matchFileNames`, `matchSourceUrls`,
`matchRepositories`, `matchBaseBranches`, `matchUpdateTypes`,
`managerFilePatterns`, …: exact, glob, regex, negation, the `*` / `**`
validation error) is in `reference/string-patterns.md`.

- Choosing the entries: write the allowlist when the rule itself defines
  membership (the exact package set of a group or a lockstep pair, explicit
  names derived from real data), otherwise follow the ladder in
  `string-patterns.md`; write the plain string when a regex cannot
  distinguish anything the manager emits: `["/^Org/action-x(/|$)/"]` and
  `["Org/action-x"]` are identical for `github-actions`
  (`compare_simulations` verdict `identical`).
- `matchPackageNames` reads `packageName`, which Renovate defaults from
  `depName` before rules run. `matchDepNames` reads the name as written in the
  manifest. Managers where the two diverge: `github-actions` (`packageName` is
  `owner/repo`; `depName` carries a registry-URL prefix on GHE), `mise`
  (`"core:rust" = "1.82"` yields `packageName: core:rust` for tools that
  declare no `packageName`), `dockerfile` with `registryAliases` (`depName`
  stays the alias, `packageName` is the resolved path). `extract_deps` on the
  real file shows both. The singular `matchPackageName` does not exist.
- `matchCurrentValue` reads the raw declared value (`^1.2.0`);
  `matchCurrentVersion` reads the resolved version through the dependency's
  versioning module. Pick by what you are actually comparing.
- `matchSourceUrls` reads the dependency's `sourceUrl` from the datasource.
  Every `monorepo:*` preset is a `matchSourceUrls` list, so a monorepo group
  breaks silently when upstream moves the repo (and is fixed only by a
  Renovate release that updates the bundled data).
- `matchCategories` reads the **manager's** declared categories, never
  anything about the package (`pre-commit` declared `python`, so a Rust hook
  matched a python group). Prefer `matchManagers`.
- `matchFileNames` is valid only inside `packageRules` and matches when
  `packageFile` **or any `lockFiles` entry** passes. A negation such as
  `["!.github/workflows/release.yml"]` fails for every dependency whose manager
  reports that path as a lock file (upstream's github-actions manager declares
  no `lockFiles` for exactly this reason). There is no `ignoreFileName`.
- `matchManagers` for custom managers is `custom.regex` / `custom.jsonata`.
  `"regex"` is migrated to `custom.regex` silently on every run — an old rule
  keeps matching; write the current spelling.
- `matchUpdateTypes` values: `major`, `minor`, `patch`, `pin`, `pinDigest`,
  `digest`, `lockFileMaintenance`, `rollback`, `bump`, `replacement`. It is a
  pattern list: `["!major"]` is every non-major type and beats the seven-item
  list that forgets `replacement` and `lockFileMaintenance`. A misspelled
  value passes the validator and never matches (only `$schema` catches it).
  Built-in `group:*` presets set `matchUpdateTypes` to everything except
  `pin`; a hand-copied group without it starts gating pins too.
- `matchUpdateTypes` cannot share a rule with a pre-lookup option:
  `packageRules[0]: packageRules cannot combine both matchUpdateTypes and
  rangeStrategy. Rule: {...}` is a validation error (`accepted: false`). The
  same holds for `allowedVersions`, `extractVersion`, `versioning`,
  `registryUrls`, `ignoreUnstable`, `respectLatest`, `followTag` and the
  `separate*` options. Put
  `rangeStrategy` in its own rule. The check sees only what the rule states
  directly; the same pair assembled through a preset passes and the option is
  ignored at runtime.
- `matchJsonata` evaluates a JSONata expression over the update.
  `["isBreaking = true"]` is "major, or any change to a `0.x` version" for
  versionings that define `isBreaking` (cargo, composer, github-actions, npm,
  python, semver, semver-coerced, semver-partial; the rest degrade to
  `updateType == "major"`); `isBreaking = false` is the exact inverse, so two
  rules on the pair partition every update with no gap. `isLockfileUpdate =
  true` is what Renovate's own default preset uses. Bad syntax is a validation
  error (`Invalid JSONata expression for packageRules[0].matchJsonata`); a
  runtime evaluation error logs a warning and the rule does not match. `simulate`
  evaluates it with Renovate's own matcher over the config plus the dep fields
  you pass. `readFields` is always `[]`, so a field you left out gives a plain
  `no-match`, not `no-input`. Set every field the expression reads and run one
  control dependency that must match. A field that the dep schema refuses
  (`registryUrl`, `isLockfileUpdate`) cannot be proven this way — say so.
- `matchJsonata` is mergeable and its entries are ORed. A rule that extends a
  selector preset carrying `matchJsonata` and adds its own expression matches
  **either** expression, not both. Use a separate `match*` field for the extra
  condition (fields are ANDed).
- `matchIsBreaking: true | false` (44.115.0, renovatebot/renovate#46449) is
  the native form of `isBreaking = true | false`: same versioning-based
  classification, never matches without an update (`lockFileMaintenance`),
  and, like `matchUpdateTypes`, cannot share a rule with a pre-lookup option.
  Prefer it over `matchJsonata` on pins that have it: it ANDs with an extended
  selector, and `simulate` evaluates it (pass `isBreaking` in the dep).
- `matchRegistryUrls` matches when **any** of the dependency's declared
  `registryUrls` matches (`registryurls.ts`). Maven declares every repository
  in the build for every artifact, so a first-party-registry exemption
  (`minimumReleaseAge: null`) also exempts packages served from Maven
  Central. Match the registry that served the release instead:
  `matchJsonata: ["$matchRegexOrGlob(registryUrl, 'https://maven.example.com/**')"]`
  (`$matchRegexOrGlob` from 44.115.0). `registryUrl` is set by the lookup
  (per release when several Maven registries return the package), so the
  rule works for post-lookup options such as `minimumReleaseAge` and never
  matches pre-lookup. The dep schema of `simulate` has no `registryUrl`, so
  rcd cannot prove it; test with an external artifact that has both registries
  declared.
- `matchDepTypes` values worth knowing: language versions are first-class
  dependencies, enabled by default — pep621 `requires-python`, gomod `golang`
  and `toolchain`, npm `engines`, `rust-toolchain` `toolchain`.
  `{ matchDepTypes: ["requires-python"], enabled: false }` is how to stop one.
  For `github-actions`: `action`, `docker`, `container`, `service`,
  `github-runner`, `uses-with`, and `workflow` from 44.43.0. For pnpm
  workspace files: catalog entries are `pnpm.catalog.<name>`
  (`pnpm.catalog.default` for the unnamed one), overrides are
  `pnpm-workspace.overrides` with the literal key as `depName`.

### GitHub Actions: the repository is the finest grain

The `github-actions` manager names every `uses:` reference `owner/repo`; the
sub-path (`/.github/workflows/x.yml`, `/init`) survives only in
`replaceString`. Consequences:

- A URL in `matchPackageNames` (`"!https://github.com/actions{/,}**"`, the
  migrated form of `excludePackagePrefixes`) never matches anything, so the
  negation is vacuous and the rule fires for official actions too. Write
  `["actions/**"]`, or `matchSourceUrls: ["https://github.com/actions{/,}**"]`
  for trust decisions. Migration repairs syntax, not intent.
- `matchPackageNames: ["Org/*/.github/workflows/*"]` matches nothing. A
  reusable-workflow call and the same repo's root action are one identity up
  to 44.42.x. From 44.43.0 (renovatebot/renovate#45443) a call whose sub-path
  is exactly `.github/workflows/<file>.ya?ml` is `depType: workflow`, so
  `{ matchDepTypes: ["workflow"], pinDigests: false }` exempts reusable
  workflows; on older versions that matcher does nothing.
- `helpers:pinGitHubActionDigests` and `...ToSemver` are
  `{ matchDepTypes: ["action", "workflow"], pinDigests: true }` from 44.43.0
  (`["action"]` before, which pinned workflow calls anyway because they were
  `action`). No `matchManagers`; only this manager emits those depTypes. A
  copied body with `["action"]` stops covering workflows on >= 44.43.0.
  Re-resolve with `get_preset_node` on the pinned version before quoting.
- `currentValue` comes from the comment after a SHA (`# v4.1.2`); a bare SHA or
  a prose comment is `skipReason: unversioned-reference`, and no rule rescues
  it. `# main` selects `github-digest` (tracks the branch head).
- Prove a `pinDigests: false` exemption with `simulate`
  `{ manager: "github-actions", datasource: "github-tags", packageName:
  "Owner/repo", depType: "action", currentValue: "v1", newValue: "v1",
  updateType: "pinDigest" }` and `keys: ["pinDigests"]`.

### First-party packages and workflows

| you want | write | not |
| --- | --- | --- |
| first-party exemption from `minimumReleaseAge` | one rule per identity (`matchSourceUrls`, a namespace, the serving registry via `matchJsonata: ["$matchRegexOrGlob(registryUrl, '<url>/**')"]` on >= 44.115.0), each `minimumReleaseAge: null` | one rule with every matcher (ANDed); `matchRegistryUrls` (matches any declared registry: Maven lists them all, so Maven Central packages are exempted too) |
| exempt first-party GitHub Actions | `matchManagers: ["github-actions"]` + `matchPackageNames: ["Org/**"]` | a URL in `matchPackageNames` (never matches) |
| keep a reusable workflow on a tag ref (OIDC) | `{ matchDepTypes: ["workflow"], pinDigests: false }` on >= 44.43.0 | `matchPackageNames: ["Org/*/.github/workflows/*"]` (names are `owner/repo`) |
| same on < 44.43.0, or for one repo | `matchManagers: ["github-actions"]`, `matchPackageNames: ["Org/repo"]`, `pinDigests: false` | reverting SHAs before the rule merges (stops future pins only) |

### Fail-closed inputs

A matcher whose field the dependency does not carry is a **non-match**, not a
skip. `sourceUrl` is missing for many datasources and for any hand-written
simulation; 446 of the ~714 recommended rules read only `sourceUrl`. A clause
that throws (a `matchCurrentVersion` on an exotic versioning) is also a
non-match. So before concluding "the rule did not fire", look at the clause
evidence: `no-input` on the deciding clause means "no evidence", not "no".

Where `sourceUrl` comes from is per datasource. For crates the index carries no
repository field; the `crate` datasource reads the registry's `config.json` and
only when it has an `api` key fetches `{api}/api/v1/crates/{name}` and sets
`sourceUrl` from `crate.repository`. A private registry without `api` makes
every `matchSourceUrls` rule (monorepo groups, first-party exemptions) miss its
crates. Non-crates.io registries also need the **global** option
`allowCustomCrateRegistries: true`, which a repo config cannot set.

When `sourceUrl` is missing because the package's own metadata lacks it (no
`repository` in `package.json` or `Cargo.toml`, no `<scm>` in the POM), fix
the metadata at the publisher for packages you own. A name-based exception
instead has to be added to every consumer and drifts as packages are added; the
existing `matchSourceUrls` rule works once a release carries the field. For
packages of others, set `sourceUrl` in a packageRule.

**A `monorepo:*` group does not form and the dependency has no `sourceUrl`.**
Two fixes:

1. Your own rule with `matchDatasources`, `matchPackageNames` and `groupName`.
2. A rule that matches the package by name and sets `sourceUrl` to the exact URL
   in the preset (read it with `get_preset_node`). This works although the
   preset rules come earlier, because Renovate applies the rules twice (Merge
   order 5). rcd at 45.44 applies them once and reports no match.

For Go modules from a module proxy, Renovate takes the source URL from the
proxy's `Origin` field first, and only then from `?go-get=1`.

## Rule-scoped versus update-type-scoped

Presets like `:automergeMinor`, `:automergePatch`, `:automergeDigest` set
`automerge` **only inside** `minor` / `patch` / `pin` / `lockFileMaintenance`
blocks. A rule that extends one of them still applies its *other* keys
(`labels`, `assignees`, `autoApprove`, `reviewers`) to every matched update,
majors included. Scope the whole rule with `matchUpdateTypes` instead.

A block does not protect an update type from rules (Merge order 5): a team
preset's `major: { automerge: false }` loses against a matching rule that sets
`automerge: true`.

Keys that only make sense in update-type blocks are also invisible to a
per-key provenance query; `get_provenance` for `automerge` reports "defaults"
while a rule sets it for minors. `simulate` the dependency to see it.

The `pin` and `pinDigest` blocks both default to `groupName: "Pin
Dependencies"`, so version pins and digest pins across all managers land in one
branch `renovate/pin-dependencies` when `config:best-practices` turns pinning
on. To get one PR per digest pin override **both**:
`pinDigest: { groupName: null, branchTopic: "{{{depNameSanitized}}}-pin-digest" }`
— `groupName: null` alone degenerates to `renovate/<dep>-.x` because the
default `branchTopic` is version-based. Ongoing `digest` refreshes are already
one branch per dependency.

## `group:` presets inside a rule

A `group:x` preset's body **is** a `packageRules` array
(`{ packageRules: [{ extends: ["monorepo:x"], groupName: "x monorepo",
matchUpdateTypes: [...] }] }`). `extends: ["group:x"]` inside a rule therefore
nests rules in a rule. Renovate accepts it with the warning
`packageRules[N].extends: you should not extend "group:" presets`, and it only
works because the second migration pass flattens the nesting. If the config
also extends `config:recommended`, the same group rule is now resolved twice.

Fix: extend the underlying `monorepo:x` (a bare `matchSourceUrls` list) or
`packages:x` in your rule and restate `groupName`, `matchUpdateTypes` and
whatever else the group set. Read the group's body with `get_preset_node`
first; a resolved `group:jacksonMonorepo` is 20 source URLs plus two keys.

`minimumGroupSize` is valid inside a rule and belongs there; at the root it
gates every branch in the config, single updates included.

## Grouping

- The last matching rule's `groupName` wins; `config:recommended` groups
  `react` and `@types/react` as "react monorepo", and an org preset's later
  "linters" rule can silently take a package out of that group.
- To split a package out of an inherited group, a later rule with
  `groupName: null` for that package removes the grouping (verified: the
  merged `groupName` returns to `null`).
- A group rule scoped `matchUpdateTypes: ["minor","patch"]` leaves majors as
  separate PRs. Two members that happen to have different update types in one
  run split as well.
- **The same `groupName` is not the same branch.** Group `all` gives
  `renovate/all`, `renovate/major-all` (unless `separateMajorMinor` is false)
  and, with `separateMinorPatch`, `renovate/patch-all`. A replacement ignores
  the group and gets `renovate/<dep>-replacement`. Lock file maintenance is
  `renovate/lock-file-maintenance`, plus `-<slug>` if its block or a matching
  rule sets a group. For as few PRs as possible: `separateMajorMinor: false`
  and no `lockFileMaintenance`; replacements stay separate.
- **`minimumGroupSize: N` makes a group wait.** It counts the updates in the
  branch, and each file occurrence counts. With `internalChecksFilter: strict`
  (default), updates inside the release-age window are removed before the
  count, unless all are pending. The highest value in the branch applies. Limits:
  - It gates only the creation of the branch. An existing branch keeps being
    updated, and ticking the branch in the dashboard bypasses it.
  - It cannot require specific packages or equal versions.
  - If N is larger than what can occur together, the PR never opens. A lone
    major is its own branch and is held too, so scope the rule with
    `matchUpdateTypes`.
- To add a setting to an inherited group, write a later rule that sets only the
  new key: `extends: ["monorepo:x"]`, or
  `matchJsonata: ["groupName = 'x monorepo'"]` (rcd at 45.44 shows `no-match`
  for it, see Merge order 5). `matchGroupName` does not exist.
- Whether a group actually forms depends on the repository's pending updates;
  `simulate_group` answers it for the updates you supply and says so.
- Which `executionMode: "branch"` tasks a grouped branch runs depends on the
  pinned version (`execute-post-upgrade-commands.ts`). Upgrades are ordered by
  `fileReplacePosition` then `depName` (`@smithy/types` sorts before
  `software.amazon.smithy:*`). `"update"` tasks (the default) run per member
  on every version.
  - **< 44.244.3**: only `upgrades[0]`'s tasks (`generate.ts` copies the first
    upgrade's config onto the branch); nothing branch-mode runs when that
    member has none. A group whose members match different `postUpgradeTasks`
    rules runs one command set — the same one every time. Give one rule
    covering exactly the group's package set the superset command, or ungroup.
  - **44.244.3 – 44.249.0** (renovatebot/renovate#48090): the first
    branch-mode set found on any member runs; the others are skipped with the
    WARN `Skipping postUpgradeTasks with executionMode=branch that differ from
    the first one found`. Same remedy.
  - **>= 44.249.1** (renovatebot/renovate#48091): every distinct branch-mode
    set runs once, in upgrade order. "Distinct" is deep equality of the whole
    `postUpgradeTasks` object: two rules with the same command but different
    `fileFilters` both run it. A superset rule now runs **in addition** to the
    narrower ones; give each rule only its own commands, and make them safe to
    run in sequence. Ungroup only when the recipes are incompatible.
  - Check: `simulate` each member and compare `postUpgradeTasks`; `simulate` shows
    the per-member value, not which sets the branch runs.
- One upstream version declared in two managers (a CLI in `mise.toml` and its
  Maven coordinates in `smithy-build.json`; `cargo:` tools in `mise.toml` and
  crates in `Cargo.toml`) needs a rule whose matcher reaches both spellings
  under one `groupName`, plus a CI check that they agree; otherwise one copy
  drifts and the next automerged bump goes red. `simulate_group` with one
  update per manager must report `wouldForm: true`.
- A grouping preset may be `extends: ["group:aws-cdkMonorepo", …]` at its
  **top level** — the "you should not extend group: presets" warning is about
  `group:` inside a rule. Do not carve `@types/*` into its own group; the
  library's group already carries them.
- A preset that flips an upstream rule (`pinDigests: false` against
  `helpers:pinGitHubActionDigests`) must come **after** the preset it overrides
  in `extends`; rules concatenate in that order and later rules win.

## Disabling and ignoring

- `enabled: false` in a rule yields the runtime `skipReason: disabled`
  (`fetch.ts`, confirmed on 44.48.3); the debugger labels the same outcome
  `package-rules` and its verdict reads "WOULD NOT be raised at all". Quote
  `disabled` when reading Renovate logs. A skipped dependency is also filtered
  out of the dashboard's "Detected dependencies" — absence there is not
  evidence that extraction failed.
- Choose the knob by what should happen. When a required check catches the
  break, add **nothing**: the PR opens, stays red, and merges the day upstream
  unblocks. `allowedVersions: "<7"` with a `description` only when CI cannot
  catch the break (the PR would merge green or carry no information); scope it
  with `matchFileNames` for one workspace package. `enabled: false` with the
  constraints and a revisit condition in `description` when no newer version
  can be adopted until something changes (generated manifests, a runtime the
  artifact cannot load). Never `ignoreDeps` for "cannot upgrade yet".
- A lockstep pair Renovate can bump only half of (a `rust-toolchain.toml`
  nightly that must match a `rev =` in `Cargo.toml`): disable the manageable
  half by file (`matchFileNames: ["rust/dylint/rust-toolchain.toml"]`) and name
  the coupled file in `description`. `matchFileNames` is a literal path; a move
  silently un-disables it unless the rule moves too.
- `ignoreDeps` is a top-level exact-name list; `ignorePaths` is top-level and
  glob-based; `config:recommended` fills
  `ignorePaths` through `:ignoreModulesAndTests` (dependency folders, examples,
  tests, fixtures; read the list with `get_provenance ignorePaths`, it grows
  between releases). "Renovate ignores my example project" is usually this.
  `ignorePaths` is not mergeable: a repo's `ignorePaths: ["legacy/**"]`
  replaces those globs (`get_provenance ignorePaths` shows `overwrite`),
  so `node_modules` and test fixtures are extracted again. Restate the
  inherited globs next to the new one, or skip the directory with a
  `matchFileNames` + `enabled: false` rule, which still extracts the file
  (its dependencies get `skipReason: disabled`) and leaves `ignorePaths`
  alone.
- `ignoreDeps: []` inside internal presets is an upstream hack for onboarding
  descriptions, not something to copy (removed in 44.41 in favour of
  `overrideDescription`).

## Replacements

```json
{
  "packageRules": [
    {
      "matchDatasources": ["docker"],
      "matchPackageNames": ["old/image"],
      "replacementName": "new/image",
      "replacementVersion": "2.0.0"
    }
  ]
}
```

- `replacementName` and `replacementVersion` are literal and win over
  `replacementNameTemplate` and `replacementVersionTemplate`. A template in the
  literal field is accepted without a warning and written as text.
- Renovate does not look up versions of the new package. "Replace with the
  latest version" is not possible in one PR: replace with a known version, and
  the next run updates it.
- The version must be valid for the versioning of the dependency. A major-only
  template gives `17` for docker but fails with `Invalid Version: 17` for cargo.
  Render `x.y.z`.
- `matchCurrentVersion` uses the same versioning. maven needs `(,2.0.0)`;
  `<2.0.0` never matches there.
- gradle, gomod and bun catalogs do not support replacements.
- A replacement always gets its own branch.
- `Skipping replacement of X with Y: replacement already exists in <file>`: the
  new name is already in the same file. No option changes this.
- To stop a wrong replacement that comes from a preset or the registry, disable
  it with `matchUpdateTypes: ["replacement"]` and `enabled: false`.

## Limits and schedules

- **There is no quota per rule.** `prConcurrentLimit`, `branchConcurrentLimit`
  and `prHourlyLimit` in a rule change only the threshold. Renovate compares it
  with the count for the whole repository. Security updates have their own
  count.
- `prPriority` decides which PRs are created first.
- In a grouped branch the lowest limit applies, but 0 or null on any member
  makes the branch unlimited.
- Independent quotas need separate Renovate runs with different `branchPrefix`,
  `includePaths` and `dependencyDashboardTitle`.
- There is no cooldown per dependency. Use a `schedule` in a rule, or
  `matchCurrentAge`. That counts from the release date of the installed version,
  not from the last update.
- Cron: the minutes must be `*`, otherwise `has cron syntax, but doesn't have *
  as minutes`. Day of month and day of week are ANDed: `* * 1-7,15-21 * 1` is
  the first and third Monday.

## Which registry is queried

- A non-empty `registryUrls` replaces everything: the default registry, the
  registries that the manager found in the file, and extra ones such as pip's
  `--extra-index-url`. In a rule, list every registry still needed.
- Otherwise Renovate uses `defaultRegistryUrls`, or the default of the
  datasource, plus the extra ones from the file.
- The `npm` datasource without `registryUrls` uses `npmrc`.
- `registryStrategy`: `first` uses one URL (WARN `Excess registryUrls found for
  datasource lookup - using first configured only`), `hunt` the first that has
  the package, `merge` all of them.
- Some datasources accept no custom registry (WARN `Custom registries are not
  allowed for this datasource and will be ignored`).
- The registry that was really used is `registryUrl` in the debug record
  `packageFiles with updates`. rcd runs no lookup, so it cannot show it.

**Mirror for Maven Central.** `registryUrls` in a rule would remove each
project's own repositories, and `registryAliases` changes only image references
in maven files. Use the global option instead:

```json
{
  "urlReplacements": [
    {
      "matchUrlPrefix": "https://repo.maven.apache.org/maven2/",
      "replaceUrlPrefix": "https://mirror.example.com/maven/"
    }
  ]
}
```

Limits: 45.43.0 or later, experimental, global self-hosted config only, Maven
datasource only. Both prefixes end in `/`. An https to http rewrite is refused.
The rewrite is skipped when a hostRule has credentials for the original host or
for the mirror. On an older runner say that an upgrade is needed.

**Wrong package looked up.** `overridePackageName` (accepts templates) in a rule
scoped by `matchManagers` and `matchDatasources`. A custom manager for the same
file would only add a second update.

## Security updates

For each alert Renovate appends a rule AFTER yours with
`force: {...vulnerabilityAlerts}`. `force` beats every rule. The defaults count
too: `groupName: null`, `schedule: []`, `minimumReleaseAge: null`,
`dependencyDashboardApproval: false`, `rangeStrategy: "update-lockfile"`,
`vulnerabilityFixStrategy: "lowest"`. Change these keys inside
`vulnerabilityAlerts`.

1. Arrays are replaced, not appended: `vulnerabilityAlerts.addLabels` drops a
   rule's `addLabels`. `vulnerabilityAlerts.labels` leaves them.
2. An OSV alert also sets `allowedVersions` and `versioning`, which replaces
   yours. A GitHub alert sets neither, so your `allowedVersions` can block the
   fix.
3. To keep a variant such as `-jre`, use `versionCompatibility` and remove an
   `allowedVersions` that matches the suffix (`versioning.md`). Known gap: if
   the fixed version of the advisory itself has a suffix, the range may exclude
   the stripped version and no PR appears.
4. With a locked version, an npm caret range that does not include the fix is
   written as `^X.0.0`, which can still admit vulnerable versions. Set
   `vulnerabilityAlerts.rangeStrategy: "bump"`. Without a locked version
   Renovate already uses `bump`.
5. Only the affected package is updated, not its group (`groupName: null`).
6. `osvVulnerabilityAlerts` works on every platform, for datasources with an OSV
   ecosystem. Platform alerts are read only on GitHub.

## Branch update order and `bumpVersions`

Order in a branch: package file edits (including `bumpVersion`, per upgrade),
lock files and artifacts, `postUpgradeTasks`, `bumpVersions`, commit.

`bumpVersions` bumps the project's own version with any manager:

```json
{
  "bumpVersions": [
    {
      "filePatterns": ["package.json"],
      "matchStrings": ["\"version\":\\s*\"(?<version>[^\"]+)\""],
      "bumpType": "patch"
    }
  ]
}
```

- The capture group must be named `version`. Only the first match per
  `matchStrings` entry and file is replaced.
- It runs last, so no command sees the new version. A version copied into a lock
  file (the root package in `uv.lock`) needs its own entry with the same
  `bumpType`, anchored on the root package.
- It runs only when the branch changes a package file or an artifact.
- Identical entries from several upgrades run once; different entries each bump
  the file. In a grouped PR use one identical entry, with a templated `bumpType`
  if needed.
- `bumpVersion` (singular) is implemented for cargo, helmv3, julia, maven, npm,
  nuget, ocb, pep621, poetry and sbt (45.44.5), more than its
  `supportedManagers` lists. bun does not implement it.

## postUpgradeTasks

- Split by what the update needs: a lockfile-only recipe for the `npm` manager
  (`matchManagers: ["npm"]`, `fileFilters: ["pnpm-lock.yaml"]`) and full codegen
  only for the group that needs it. `executionMode: "branch"` runs once per
  branch; `fileFilters` limits what Renovate commits; the runner allow-lists
  each recipe as an anchored regex in the global `allowedCommands`
  (`^just renovate_lockfiles$`). Recipes must run without a TTY (`pnpm dedupe`
  needs `CI=true`).
- Try `postUpdateOptions` before a shell recipe: `gomodTidy` (and
  `gomodTidyAll`, `gomodUpdateImportPaths`), `npmDedupe`, `pnpmDedupe`,
  `yarnDedupeHighest` run inside the manager's own artifact update and need
  no `allowedCommands` entry.
- **A changed file is missing in the PR.** Renovate commits the package file and
  the artifacts its manager knows. For any other file use `postUpgradeTasks`
  with at least one command. Afterwards Renovate commits every changed file that
  matches `fileFilters`, including files that the manager's own install changed
  earlier.
  - If the install already makes the change, a command that does nothing is
    enough. Otherwise run the generator and name its tools in `installTools`.
  - The tasks run only when the branch already changes a package file or an
    artifact.
  - Self-hosted only: each command must match the global `allowedCommands`. The
    patterns are plain regexes without `/` around them. On the
    Mend-hosted app the user cannot set this in the repo: free plans run no
    arbitrary commands, paid plans allow them in the Mend settings.

  Example for `.yarnrc.yml` after a Yarn update, with
  `allowedCommands: ["^echo commit yarnrc$"]` in the global config:

  ```json
  {
    "matchDepTypes": ["packageManager"],
    "matchDepNames": ["yarn"],
    "postUpgradeTasks": {
      "commands": ["echo commit yarnrc"],
      "fileFilters": ["**/.yarnrc.yml"]
    }
  }
  ```
- Tools: `installTools: { node: {} }` names Containerbase tools (an unknown
  name is skipped with a WARN); the version comes from `constraints` on the
  same rule (`constraints: { node: "^22" }`), never from the `installTools`
  value. Branch-mode tasks take `constraints` from the branch config (the
  first upgrade's). `installTools` does nothing under the global
  `binarySource: "global"`; there the runner image must already carry the
  tool. A tool CI installs is not proof the runner has it.
- `fileFilters` decide what is committed: a changed file that matches none is
  dropped with only a DEBUG line (`Post-upgrade file did not match any file
  filters`). When a generated file or lockfile moves, move the filter with it,
  or the codegen succeeds and its output is discarded.
- `workingDirTemplate` sets the command's directory, relative to the repo
  root (`"{{{packageFileDir}}}"` for a sub-package); unset, commands run at
  the root.
- A command that exits non-zero makes Renovate commit nothing and report the
  commit status `renovate/artifacts` = failure plus an `Artifact update
  problem` block in the PR body (a PR comment when the body is truncated). The
  branch is retried only when a package file changes, the branch conflicts,
  the rebase checkbox is ticked, or the title gets a `rebase!` prefix.
- Grouped branches run one member's branch-mode tasks before 44.244.3 and
  every distinct set from 44.249.1 — see Grouping.
- Prove: `simulate` a dependency of each manager and read `postUpgradeTasks`
  in the result; run the recipe locally with `CI=true`.

## Options that mislead

- `description` is a mergeable array; presets append theirs. A wrapper preset
  (`{description, extends}` only) loses its own description. Use
  `overrideDescription` (44.41+) to replace the inherited ones. A description
  says what the rule is **for**; whether the justifying link lives there or in
  README / PR body is an org style — shared preset repos may cap length (150
  characters, purpose only, CI-enforced).
- `force` is documented as global-only and warned about in a repo config, yet
  the merge applies it. Do not rely on either direction.
- `hostRules` and `env` are honoured only at the top level; nested copies are
  inert. `matchHost` matches the host or a dotted subdomain of it; the longest
  match wins, and a rule with `hostType` beats an equally specific one without.
  A rule with `hostType` and **no `matchHost`** matches every host of that type
  and ships its credentials to whatever registry a lookup is steered to —
  including via `replacementName` or `registryAliases`, both ordinary
  repo-level options. Always pair credentials with `matchHost`. More than one
  host-matching field is refused (`hostRules cannot contain more than one
  host-matching field - use "matchHost" only.`); legacy `hostName` /
  `domainName` / `baseUrl` migrate to `matchHost`. On a GitHub runner the
  platform token already authenticates `github.com` datasources; extra rules
  for them are noise (`ghcr.io` coverage reported, not verified). npm private
  registries: scope mapping in `npmrc`
  (`@scope:registry=https://npm.pkg.github.com/Org`, `npmrcMerge: true`) and
  the token in one host-level rule (`hostType: "npm"`,
  `matchHost: "https://npm.pkg.github.com/"`).
- Never set `branchName`. It defaults to
  `{{{branchPrefix}}}{{{additionalBranchPrefix}}}{{{branchTopic}}}`; setting it
  is accepted with `Direct editing of branchName is now deprecated. Please edit
  branchPrefix, additionalBranchPrefix, or branchTopic instead`.
  `managerBranchPrefix` migrates to `additionalBranchPrefix`.
- The label template variable is `updateType`
  (`addLabels: ["dependencies", "{{{updateType}}}"]` once at the root; one of
  digest, pin, rollback, patch, minor, major, replacement, pinDigest).
  `{{{upgradeType}}}` is not a field: it renders as an empty string with no
  warning, and every PR gets an empty label. Handlebars in Renovate fails
  silent on unknown fields.
- `semanticCommits` defaults to `auto` under `config:recommended` (provenance
  winner `defaults`): prefixes appear only when Renovate detects conventional
  commits in recent history (per the docs). Where a PR-title lint is required,
  set `semanticCommits: "enabled"` (or `:semanticCommits`) explicitly.
  `semanticCommitType` per rule is the reliable way to make a bot bump cut a
  release under semantic-release; the default is only incidentally `fix`.
- `abandonments:recommended` (inside `config:best-practices`) is four rules,
  the first `{ matchPackageNames: ["*"], abandonmentThreshold: "1 year" }`. It
  shadows any top-level `abandonmentThreshold` because rule output wins over
  top-level values. Override with a **trailing** wildcard rule, and restate the
  community overrides (`@types/*` -> `null`, `eslint-plugin-no-only-tests` ->
  5 years, `lodash` -> 6 years) if wanted. Same mechanism: a runner's global
  top-level options cannot beat repo/preset `packageRules`.
- `schedule` is not mergeable (last layer wins) and evaluates in UTC without a
  top-level `timezone`. Prefer `schedule:*` presets to raw cron (windows move:
  `schedule:quarterly` fires on the 1st). To give one class of updates its own
  cadence, put `schedule` inside that `packageRules` entry, not in a second
  top-level preset that would replace the repo-wide window.
- `prBodyNotes` on a repo-local rule attaches a cleanup reminder to one
  dependency's next bump PR ("Check whether upstream #3572 is in this release;
  if so, remove the `ignore_changes` workaround"). Per-rule, templatable,
  repo-specific — not for the shared preset.
- `versioning` set in a rule to the datasource's default (`rust-version` ->
  `rust-release-channel`, `node-version` -> `node`) is dead config; the default
  is applied before rules run. A different value is an override and should
  say why.
- `registryAliases` and `replacementName` are ordinary repo-level options that
  steer lookups; a self-hosted admin cannot forbid them. There is no
  `replacementDatasource`.
- `ignorePresets` compares the resolved absolute string, tag included
  (`github>org/repo//system/security#v2.0.0`); a relative spelling in a
  consumer changes nothing and raises no error. Once a consumer sets any
  `ignorePresets`, a preset's own `ignorePresets` is inert. The exact string is
  in `get_preset_tree` or the debug line `Ignoring preset <x>`.
- `rangeStrategy: "pin"` is a silent no-op when the current value is already a
  single version under the effective versioning (`regex:` versionings never
  support ranges); Renovate resets it to `replace`. For `cargo`, `auto` means
  `update-lockfile` (or `widen` when the value contains `<`): in-range updates
  touch only `Cargo.lock`, and a dependency without a `Cargo.lock` entry ends as
  `skipReason: invalid-value` (`No currentVersion or lockedVersion found`).
- `constraints: { rust: "1.85" }` in a repo beats what a manager extracted, and
  under `binarySource: install|docker` a single-version constraint is installed
  verbatim (`cargo update` on a `Cargo.lock` `version = 4` needs Rust >= 1.78).
  `constraintsFiltering: strict` keeps a release when the config value matches
  in either direction, so a minimum must be written `<=1.70`;
  `constraintsVersioning` works only for `%`-prefixed constraints, never for
  `rust` / `python` / `node` / `go`. The cargo versioning lacked a `subset`
  override until a fix landed on main (2026-08); on an older pin `strict`
  drops every crate release whose `rust_version` is not `1.70.x` — check
  `dist/modules/versioning/cargo/index.js` for `subset` before enabling it.
- `constraintsFiltering: strict` filters only releases whose datasource returns
  constraints (45.44.5): npm, pypi, packagist, crate, rubygems, dart,
  jenkins-plugins, and go through a module proxy. For nuget, maven, docker and
  the rest it does nothing, whatever the option docs list; use
  `allowedVersions`.
  - Python: a range such as `>=3.10` keeps only releases that declare exactly
    the same range. Set `constraints: { "python": "3.10" }`.
  - Go: Renovate reads the `go` directive itself. Modules with an older
    directive stay, modules with a newer one are dropped.
  - It also filters security updates, so it can block a fix.
- `extractVersion` rewrites the release version *and* the value Renovate writes
  back. Using it to strip a suffix that the registry needs writes a
  non-existent version into the manifest; `versionCompatibility` is the option
  for "registry version carries a suffix the tag does not".
- `minimumReleaseAge` is enforced by Renovate at lookup time (commit status
  `renovate/stability-days`: pending inside the window, pass afterwards; never
  make it a required check) and independently by the package manager at
  install time with **its own** configured age (pnpm: minutes,
  `minimumReleaseAgeExclude`), which can disagree with Renovate's; the failure
  is `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION`. A companion package published
  minutes after the main one can still fail the lockfile step;
  `minimumReleaseAgeBuffer` (default `30 minutes`) exists for that.
  `vulnerabilityAlerts` defaults to `minimumReleaseAge: null`, so security PRs
  bypass the floor unless you set one there.
- `minimumReleaseAgeBehaviour` defaults to `timestamp-required`: a release
  without a timestamp stays pending forever. Debug line: `Marking N release(s)
  as pending, as they do not have a releaseTimestamp and we're running with
  minimumReleaseAgeBehaviour=timestamp-required`. No timestamp: docker outside
  Docker Hub, `java-version`, `rpm`, `deb`, `repology`, `git-tags`, `git-refs`,
  terraform modules and providers outside registry.terraform.io and
  registry.opentofu.org.
  - `timestamp-optional`, scoped to those packages, lets them through with NO
    wait. Say so in the reply.
  - To keep a real wait, define a `customDatasources` entry whose
    `releaseTimestamp` comes from a registry you control, and point the rule at
    it with `overrideDatasource` and `registryUrls`.
  - A digest update carries no timestamp on its branch, so
    `renovate/stability-days` can stay pending. Use `timestamp-optional` on
    `matchUpdateTypes: ["digest"]`.
- Newer versions still waiting appear in the `Pending` column of the PR.
  `config:recommended` removes the column for major, minor and patch updates of
  go, maven, npm, nuget, packagist, pypi and rubygems through
  `mergeConfidence:age-confidence-badges`. A later rule with `prBodyColumns`
  restores it. `commitMessageSuffix` with `{{{displayPending}}}` also shows it
  in the PR title and the dashboard entry.
- `extends: ["global:x"]` in a repo config is the hard error `you cannot extend
  from "global:" presets in a repository config's "extends"`. Inside a rule
  write `extends` as an array; a bare string is flagged `Config migration
  necessary`.
- Renovate's own warning "Config migration necessary" is logged at debug level
  in a run; the CLI validator prints it at WARN with a `Config migration
  diff:` (exit 1 only under `--strict`). `accepted: true` with no warnings says
  nothing about deprecated syntax; the debugger's digest does ("rewrote N
  deprecated options").

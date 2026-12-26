---
name: edit-config
description: Edit, write or migrate a Renovate config (renovate.json/.json5, .renovaterc, package.json's `renovate` key, a shared preset repo, customManagers) and prove the edit with the renovate-config-debugger tools and the pinned renovate-config-validator before handing it over. Use for any request to add, change or remove a packageRule, grouping, automerge, schedule, minimumReleaseAge, a first-party exemption, a pinDigests carve-out, an ignore or version hold, a custom regex manager or `# renovate:` marker, to migrate deprecated options, or to restructure a preset repo, even when the user only pastes a config and says "make it do X". To diagnose an existing config without changing it, use renovate-config-debugger's debug-renovate-config skill instead.
---

# Editing a Renovate config

## Rules

- Edit against the resolved config, not the file: `extends` adds ~1,100
  presets and ~700 `packageRules` before the repo's own rules, which land
  last; update-type blocks (`major: {…}`) are merged between two passes over
  the rules; deprecated syntax is rewritten silently before validation.
- Prove every edit with a simulation before and after; a diff proves nothing.
- Take option semantics from `get_option_docs` for the pinned version. They
  change between releases, and a shallow read of `renovate-schema.json` misses
  the options its top-level `properties` hides behind `$ref`.

## Tools

- MCP server `rcd` from the `renovate-config-debugger` plugin (a dependency of
  this plugin); the tools are registered as
  `mcp__plugin_renovate-config-debugger_rcd__<tool>`; this skill uses the short
  names. Call `run_config` first; every other tool takes its `runId`.
- Without MCP:
  `npx -y @renovate-config-debugger/cli <validate|digest|provenance|simulate|compare|group|docs> --format json`
  gives the same answers.
- CLI validator (Node 24):
  `npx -y -p renovate@<pinned> renovate-config-validator --strict --no-global <file>`.
  It is a second, narrower check; `reference/validation.md` lists what it
  cannot see.
- `get_option_docs <name>`: the answer names the Renovate version it describes.

## The loop

Classify the question and find the files (1) -> `run_config` + `get_provenance` on the current text (2)
-> decide where the change lives (3) -> write it (4) -> `run_config` +
`compare_simulations` + validator on the edited text (5) -> hand over with
evidence (6). Write nothing before step 2 has returned `accepted: true` with a
clean `stageStatus.preset`, unless fixing that is the edit.

### 1. Classify the question, then find every file in play

- **Which rule, preset or value applies**: `run_config`, `get_provenance`,
  `simulate`.
- **A dependency never gets a PR**: run `extract_deps` on the real file before
  looking at rules, then name the stage that fails (`reference/debugging.md`,
  "A dependency never gets a PR"). packageRules, `rangeStrategy`,
  `constraints` and `ignoreDeps` act after extraction and cannot create a
  dependency. rcd at 45.44 answers `no-deps` for every `pnpm-workspace.yaml` and
  `.yarnrc.yml` although Renovate reads their catalogs: that proves nothing.
- **Lookup results, `lockedVersion`, release notes, lock file or artifact
  errors, branch or PR creation, platform behaviour**: rcd runs none of these.
  Use `run_config` once to rule out config causes, then reason from the user's
  log, lock file and the option docs. A changed option value does not prove
  that the symptom is fixed.

Valid answers include: no option does this; this looks like a Renovate or
platform defect; a newer version fixes it; only the operator of the runner can
change it (`globalOnly`). Say it in the first sentence, then look for a config
workaround and label it as one, with its side effect. Never invent an option.
Give the most specific cause the user's files support, marked as an inference.
Do not search the disk for Renovate's source; it is there only when the
workspace has `node_modules/renovate`.

Renovate reads the first hit from `renovate.json`, `renovate.json5`,
`.github/renovate.json[5]`, `.gitlab/renovate.json[5]`, `.renovaterc`,
`.renovaterc.json[5]`, and the `renovate` key of `package.json`. Then:

- Is the file generated? If `.projen/files.json` lists it, the source is
  `.projenrc.ts` and an edit to the rendered file is overwritten on the next
  `projen` run; a `.projen/` directory that does not list it means hand edits
  stick. Look for the same in other generators before editing.
- Read its `extends`. A repo usually extends a team or product overlay that in
  turn extends the org preset (`local>org/renovate-config`, `github>org/repo`);
  most of the effective config lives *there*, and the change may belong in the
  overlay, in the org preset, or in the repo. A rule every repo of the org
  needs goes into the shared preset, not into one consumer; a consumer's own
  file should end up as `$schema` + `extends`, with local `packageRules` only
  for a repo-specific reason.
- Find the runner's Renovate version (its `package.json`, the CI validator's
  pin, or the user's log). It decides which options, presets and managers
  exist.

Stop and ask before editing when:

- the file is generated (`.projen/files.json` lists it): edit the source or ask.
- the change belongs in the shared preset or overlay and that repo is not in
  the session.
- `run_config` reports `presetErrors` for a preset you cannot fetch and no
  token is available.
- the pinned Renovate is older than the option needs (`reference/debugging.md`,
  "Gating on the consumer's pinned version").

### 2. Resolve before you edit

`run_config` the current text. Read `accepted`, `stageStatus`, `presetErrors`,
the warnings and the digest. `accepted: true` means nothing while
`stageStatus.preset` is `error` or `presetErrors` is non-empty: the failed
preset expanded into 0 presets and everything downstream describes an empty
config. Supply `RCD_GITHUB_TOKEN` / `GITHUB_TOKEN` for private presets. Fetch
failures and duplicate presets: `reference/debugging.md`, "rcd pitfalls".

Then `get_provenance` with the key you are about to change: it tells you who
sets it today (a preset, the repo, a default) and whether it concatenates
(`packageRules`, `customManagers`, `hostRules`, `description`, `addLabels`) or
overrides (scalars, `schedule`). A value that is "not set" may be set inside an
update-type block or a manager block — `get_provenance` cannot see those;
`simulate` a dependency to find out.

Compare the user's version with `renovateVersion` in the answer:

- The user's version is older and rcd does not reproduce a validation error,
  warning or extraction result: it was probably fixed later. Say so first,
  recommend the upgrade, keep the config, and label it an inference. This does
  not apply to what rcd never runs (lookups, lock files, release notes,
  branches).
- It worked for the user before the upgrade: call it a likely regression.
  Pinning the last working version is the temporary alternative.
- Do not extend a preset or use an option that the user's version may lack.
  Copy the preset's rule body (`get_preset_node`) into `packageRules`, name the
  preset that replaces it after an upgrade, and state the risk first. Never say
  when something was added without evidence.

Fix `accepted: false` and preset errors first. A rejected config runs nothing
(Renovate raises the "Action Required: Fix Renovate Configuration" issue and
opens no branches); any reasoning about behaviour on top of it is void.
`reference/debugging.md` maps the error texts to their causes.

### 3. Put the change where it composes

| you want | write | not |
| --- | --- | --- |
| a per-dependency setting | a `packageRules` entry with a `description` | a top-level option that hits everything |
| lock file maintenance settings | the top-level `lockFileMaintenance` block (merges with `:maintainLockFilesWeekly`) | a rule on `matchUpdateTypes: ["lockFileMaintenance"]` (overrides instead) |
| matchers of a built-in group | `extends: ["monorepo:x"]` (or `packages:x`) in your rule, restating `groupName` and `matchUpdateTypes` | `extends: ["group:x"]` in a rule (nested rules; warns) |
| skip a directory of manifests | `matchFileNames` + `enabled: false` in a rule | fighting a preset's `ignorePaths`; `ignoreFileName` does not exist |
| automerge only non-majors | `matchUpdateTypes: ["!major"]` on the rule | `extends: [":automergeMinor"]` on a rule (scopes only `automerge`); a seven-item list that forgets `replacement` |
| automerge everything non-breaking (0.x included) | `matchIsBreaking: false` (>= 44.115.0); `true` for the review lane; `matchJsonata: ["isBreaking = false"]` only on older pins | `matchUpdateTypes: ["!major"]` plus a hand-written 0.x guard; an `isBreaking` entry in `matchJsonata` on a rule that extends a `matchJsonata` selector (the arrays merge and entries are ORed: it matches either) |
| a major that breaks the build | nothing when a required check catches it: the PR stays red until upstream unblocks | `allowedVersions` (only when CI cannot catch it); never `ignoreDeps` |
| all packages except X | `matchPackageNames: ["!X"]` | `["*", "!X"]` (rejected by the validator) |
| a rationale | `description` saying what the rule is **for**; where the link lives and any length cap are the org's style | `comment` (invalid key, config refused) |
| first-party exemption from `minimumReleaseAge` | one rule per identity (`matchSourceUrls`, a namespace, the serving registry via `matchJsonata: ["$matchRegexOrGlob(registryUrl, '<url>/**')"]` on >= 44.115.0), each `minimumReleaseAge: null` | one rule with every matcher (ANDed); `matchRegistryUrls` (matches any declared registry: Maven lists them all, so Maven Central packages are exempted too) |
| exempt first-party GitHub Actions | `matchManagers: ["github-actions"]` + `matchPackageNames: ["Org/**"]` | a URL in `matchPackageNames` (never matches) |
| keep a reusable workflow on a tag ref (OIDC) | `{ matchDepTypes: ["workflow"], pinDigests: false }` on >= 44.43.0 | `matchPackageNames: ["Org/*/.github/workflows/*"]` (names are `owner/repo`) |
| same on < 44.43.0, or for one repo | `matchManagers: ["github-actions"]`, `matchPackageNames: ["Org/repo"]`, `pinDigests: false` | reverting SHAs before the rule merges (stops future pins only) |
| a reminder tied to one dependency's next bump | `prBodyNotes` on a repo-local rule | a README bullet nobody reads at merge time |
| a different cadence for one class of updates | `schedule` inside that rule | a second top-level `schedule:*` preset (`schedule` is not mergeable, it replaces the repo-wide window) |
| a rule for regex-manager deps | `matchManagers: ["custom.regex"]` | `"regex"` (migrated silently; write the current spelling) |
| a version in a Dockerfile, workflow or script | `customManagers:dockerfileVersions` or `:githubActionsVersions`; `# renovate:` marker above the variable | a hand-written regex manager or marker |
| tidy or dedupe after an update | `postUpdateOptions` (`gomodTidy`, `npmDedupe`, `pnpmDedupe`) | a `postUpgradeTasks` shell recipe running the same command |
| a tool for a `postUpgradeTasks` recipe | `installTools: { node: {} }` plus the version in the rule's `constraints` | a version inside the `installTools` value; relying on what CI installs |
| release notes for one package that shows none | `sourceUrl` in a rule, plus `extractVersion` with an OPTIONAL prefix if the release tags have one (`^(?:name/)?(?<version>.+)$`) | a mandatory prefix (it removes all updates); `sourceDirectory`, `fetchChangeLogs` or a token alone |
| grouped updates that wait for each other | `minimumGroupSize: N` on the group rule, N = number of expected updates (each file occurrence counts) | changing the datasource or versioning |
| one more setting on an inherited group | a later rule with `extends: ["monorepo:x"]` or `matchJsonata: ["groupName = 'x monorepo'"]` that sets only the new key | `matchGroupName` (does not exist) |
| bump the project's own version with each dependency PR | `bumpVersions` with `filePatterns`, `matchStrings` (group named `version`) and `bumpType` | `bumpVersion` for a manager that does not implement it (bun); `postUpgradeTasks` |
| Maven Central through a mirror, keeping each project's own repositories | global `urlReplacements` (>= 45.43.0, self-hosted, Maven datasource only), and remove the rule that sets `registryUrls` | `registryUrls` in a rule (replaces the whole list); `registryAliases` (for maven only image references) |
| query a private feed | a rule with `matchDatasources` and `registryUrls`, listing every registry still needed | assuming that the default registry is still queried |
| look up another package name | a rule with `overridePackageName`, scoped by `matchManagers` and `matchDatasources` | a custom manager |
| versions with a suffix, date or name prefix | see "Versioning recipes" below | `allowedVersions` to select a variant |
| an org-wide setting | the shared preset every repo extends | the same lines copied into each repo |

Before writing any `match*` list with more than one entry, a `*`, a `/…/`
regex or a `!`, read `reference/string-patterns.md` (recognition and
combination rules, a negation over an enumeration, a glob over a regex).
`reference/matchers-and-rules.md` has the semantics of each matcher; read it
before combining matchers or touching an update-type block.

#### Versioning recipes

Match the name exactly as `extract_deps` reports it, and add
`matchCurrentValue` when only some versions have the format. Details and
limits: `reference/versioning.md`.

- Numeric packaging suffix (`2.14.0-1`):
  `"versioning": "regex:^(?<major>\\d+)\\.(?<minor>\\d+)\\.(?<patch>\\d+)-(?<build>\\d+)$"`.
  Not semver: there the suffix is a pre-release and `ignoreUnstable` drops it.
- Dated codename tag (`trixie-20261020`):
  `"versioning": "regex:^(?<compatibility>[a-z]+)-(?<major>\\d{4})(?<minor>\\d{2})(?<patch>\\d{2})$"`.
  Never all 8 digits in `major`: across New Year the difference exceeds
  `maxMajorIncrement` (500).
- Variant suffix outside Docker (`-jre`, `-android`):
  `"versionCompatibility": "^(?<version>.+)-(?<compatibility>jre|android)$"`.
  Not `allowedVersions`: the suffix is stripped first, so `/-jre$/` rejects
  every release.
- Release tag with a name prefix (`@scope/name@2.6.11`, the file holds
  `2.6.11`): `"extractVersion": "^(?:@scope/name@)?(?<version>.+)$"`.

### 4. Write the edit

- Keep the file's format, comments and key order. JSON5 comments are fine in a
  `.json5` file; a `.json` file gets `description` instead.
- Write current syntax. If the file still carries deprecated options, the
  `run_config` digest says so ("rewrote N deprecated options"); rewrite them
  with `reference/migrations.md` while you are there, or leave them alone and say
  so — do not half-migrate.
- One rule per intent, each with a `description` that states its purpose.
  Where the justification and link live is the org's style; follow the preset
  repo's convention and length cap.
- Prefer `["!X"]` to listing everything that is not X, a glob to a regex that
  says the same thing, and an exact name to a scope glob when the scope also
  holds packages that must not join (`@oxlint/**` sweeps in platform
  binaries).
- When inlining a built-in group, copy its whole body: `matchUpdateTypes`
  included, or the rule widens to `pin` updates.
- Delete what is already there: an `extends` entry the chain reaches anyway, a
  repo rule the overlay already sets (`get_provenance` names the writer).
- In a shared preset repo write sibling refs root-anchored, with the extension
  when it is not `.json`: `/presets/x`, `/app.json5`. No `#tag`, `source>` or
  `:subpreset` on a relative ref; the tag is inherited. A repo's own
  `renovate.json`, inherited config and `globalExtends` take only the absolute
  form. Full rules: `reference/preset-repos.md`.

### Facts that change the edit (verified 44.x to 45.44; `reference/gotchas.md` has the rest)

- Repo `packageRules[0]` lands at merged index ~713 under `config:recommended`;
  later rules win per key.
- Order per update: packageRules, then the update-type block, then
  packageRules again. A matching rule that sets a key directly beats the block
  for that key, also when the block comes from a preset or sits in the same
  rule. The block wins only over top-level values. So a rule's
  `automerge: true` DOES automerge majors despite `major: { automerge: false }`;
  to keep majors out, put `matchUpdateTypes: ["!major"]` on the rule. rcd at
  45.44 reports the block value here, which is wrong.
- The same `groupName` is not the same branch. Majors get `major-<slug>` unless
  `separateMajorMinor` is false. A replacement always gets its own branch. Lock
  file maintenance never joins the group branch.
- Order in a branch: package file edits (including `bumpVersion`), lock files
  and artifacts, `postUpgradeTasks`, `bumpVersions`, commit. No command sees the
  version that `bumpVersions` writes, so a copy of it in a lock file needs its
  own `bumpVersions` entry.
- Security updates override your rules. For each alert Renovate appends a rule
  after yours with `force: {...vulnerabilityAlerts}`, defaults included
  (`groupName: null`, `schedule: []`, `minimumReleaseAge: null`,
  `rangeStrategy: "update-lockfile"`, lowest fixed version). Change these keys
  inside `vulnerabilityAlerts`, not in a rule. An OSV alert also replaces your
  `allowedVersions` and `versioning`; a GitHub alert does not, so your
  `allowedVersions` can block the fix.
- `allowedVersions` is one value: a later rule replaces the earlier one,
  including a limit from a preset (`workarounds:javaLTSVersions`). Read the
  current value with `simulate` first. Prefer `/regex/`: with `regex:`
  versioning a range such as `<2.17` can silently drop every release.
- Pending forever usually means that the release has no timestamp:
  `minimumReleaseAgeBehaviour` defaults to `timestamp-required`. Docker outside
  Docker Hub, `java-version`, `rpm`, `deb`, `repology`, `git-tags`, `git-refs`
  and private terraform registries give none. Scope `"timestamp-optional"` to
  those packages. They then get NO wait, and the reply must say so.
- Newer versions still waiting appear in the PR's Pending column.
  `config:recommended` removes that column for go, maven, npm, nuget, packagist,
  pypi and rubygems; a later rule with `prBodyColumns` restores it.
- `github-actions` names are always `owner/repo`; a URL or workflow path in
  `matchPackageNames` matches nothing.
- `pinDigests: false` stops future pins only; merge the exemption before
  reverting SHAs.
- Regexes are RE2: no lookahead, lookbehind or backreferences; a validator
  that warns `RE2 not usable` proves nothing about regexes.
- Relative preset refs (`/x`, `./x`) resolve only inside a preset fetched from
  a repo-hosted source (runner and validator >= 44.29.0); anywhere else the
  run fails and the validator stays silent.
- Features are gated by the consumer's pinned Renovate, not latest;
  `reference/gotchas.md` lists the thresholds.

### 5. Resolve after, then prove

`run_config` the edited text. Proceed only when `accepted` is true with
`stageStatus.preset` clean and every new warning intended; otherwise return to
step 4.

`compare_simulations` shows that a value is set, not that Renovate uses it.
Check that before you rely on an option:

1. `supportedManagers` does not list the manager from `extract_deps`: do not
   assume that the option works. The list can be incomplete, so read the option
   docs and look for a sibling option (`search: true` matches names only; also
   try the plural and related words).
2. The manager is listed: read what the option does for that manager. Being
   listed does not prove this use.
3. The config already uses an option for this purpose: extend it. Do not replace
   it with `postUpgradeTasks`, or anything else that needs the self-hosted
   config, unless nothing else works.
4. No option is known to work: say so and write no speculative edit.

Then:

- **`compare_simulations`** (`runId` before, `runIdB` after) with a dependency
  that *should* change, and a second one that *must not*. Set the fields the
  matchers read (`depName`, `packageName`, `datasource`, `manager`, `depType`,
  `currentValue`/`newValue` or `updateType`, `sourceUrl` for `matchSourceUrls`,
  `packageFile` for `matchFileNames`). A field left unset makes that clause
  `no-input`, which counts as no match — a "rule did not fire" answer built on
  a missing field is not an answer.
- Read the two axes separately: `verdict: identical | differs | documentation-only`
  is behaviour; `identity` is selector text. Selector churn is not a
  behaviour change, and `noChange` on a cleanup is the point.
- **`simulate_group`** when the edit is a grouping: it tallies whether the
  group forms for the deps you give it. Its `wouldForm: false` means "not with
  these updates alone".
- **A custom manager** is proven by extraction against the real file.
  `extract_deps` cannot run a `customType: regex` manager (it answers `regex is
  not supported in the browser engine`; use it to see which built-in managers
  claim the file). Run the `matchStrings` in node or Python, or
  `LOG_LEVEL=debug renovate --dry-run=extract` in a clone; recipes in
  `reference/custom-managers.md`. A typo in a group name (`datasoure=`)
  extracts nothing and reports nothing.
- **`matchJsonata`**: `simulate` evaluates it with Renovate's own matcher over
  the config plus the dep fields you pass. `readFields` is always `[]`, so a
  field you left out gives a plain `no-match`, not `no-input`. Set every field
  the expression reads and run one control dependency that must match. A field
  that the dep schema refuses (`registryUrl`) cannot be proven this way; say so.
  Values set by an earlier rule (`groupName`, overridden names) are not visible
  in rcd at 45.44; Renovate does see them.
- A `pinDigests: false` exemption is proven with `updateType: "pinDigest"`
  (`manager: "github-actions"`, `packageName: "Owner/repo"`), reading
  `pinDigests` in the result.
- A migration or cleanup must compare `identical`; anything else means the
  edit changed behaviour, so return to step 4.
- With a shell, finish with the CLI validator on the pinned version (Tools,
  above). Without one, skip it: `run_config` has already run Renovate's
  validation for its own version. Do not list it as missing; mention only a
  version difference. It is not sufficient on its own: it never fetches top-level `extends`, accepts
  relative refs anywhere, and checks no enum values (`reference/validation.md`).

### 6. Apply it and hand it over

If the user wants a behaviour changed and the config file is in the workspace,
write the edit once `run_config` accepts it and `simulate` shows that it
applies. "Is there anything I can change" and "how do I stop X" count. Give only
a snippet when the user asks purely for an explanation, when the edit loosens a
safety control, or when the file is not present.

Reply in this order:

1. The direct answer or what changed: "Minor and patch updates of `@types/*`
   now automerge; `@types/node` and every major still open a PR."
2. The root cause in one sentence, and whether this is a workaround for a
   Renovate limitation.
3. The version risk, if the user's version differs from the one rcd used.
4. The diff. Quote `matchStrings` exactly or point to the file. Never print a
   shortened config with placeholders.
5. At most three lines on what was proven (Renovate version, dependency used),
   what was not, and what to watch. A regex manager that was not run against the
   real file and a preset that could not be fetched belong here.

State what is true for this config. Put counts in context ("734 rules: 1 yours,
733 from `local>org/renovate-config`"). Claim only checks you ran.

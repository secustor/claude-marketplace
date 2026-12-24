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
  `npx -y @renovate-config-debugger/cli <validate|digest|provenance|simulate|compare|group|extract|docs> --format json`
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
- **A dependency never gets a PR**: run `extract_deps` on the real file, with
  the `runId` so that the config's managers and paths apply, before looking at
  rules. Then name the stage that fails (`reference/debugging.md`,
  "A dependency never gets a PR"). packageRules, `rangeStrategy`,
  `constraints` and `ignoreDeps` act after extraction and cannot create a
  dependency.
- **Lookup results, `lockedVersion`, release notes, lock file or artifact
  errors, branch or PR creation, platform behaviour**: rcd runs none of these.
  Use `run_config` once to rule out config causes, then reason from the user's
  log, lock file and the option docs. A changed option value does not prove
  that the symptom is fixed.

#### Symptoms

Find the user's symptom first. The row is the answer; the named section in
`reference/` has the detail and the limits.

| symptom | usual cause and first check | what to do |
| --- | --- | --- |
| a version in some file never gets a PR | no manager extracts it: `extract_deps` on the real file | a `customManagers:*` marker or a custom manager; no packageRule can create a dependency (`debugging.md`, "A dependency never gets a PR") |
| a release inside the range gives no PR, or the lock file stays old | `rangeStrategy: auto` is `replace` for that manager (for example pep621, helmv3) | `update-lockfile` or `bump` in a rule with `matchManagers`, or `lockFileMaintenance` (`versioning.md`, "rangeStrategy") |
| the PR has no release notes | no `sourceUrl`, or the release tags do not match the version | `sourceUrl` in a rule, plus `extractVersion` with an OPTIONAL prefix (`^(?:name/)?(?<version>.+)$`); a mandatory prefix removes all updates. Not: `sourceDirectory`, `fetchChangeLogs` or a token alone |
| packages that belong together come as separate PRs | no group rule matched; `monorepo:*` presets match only on `sourceUrl`, which the package may lack | a rule with `matchPackageNames` and `groupName`, or one that sets `sourceUrl` to the exact URL in the preset |
| a grouped PR opens before all members are ready | the group does not wait by default | `minimumGroupSize: N` on the group rule, N = number of expected updates (each file occurrence counts). Not: another datasource or versioning |
| wrong or no update for a version with a suffix, date or prefix | the versioning reads it as a pre-release or as another variant | "Versioning recipes" below. Not: `allowedVersions` |
| a release stays pending forever | it has no timestamp, and `minimumReleaseAgeBehaviour` is `timestamp-required`. None from: Docker outside Docker Hub, `java-version`, `rpm`, `deb`, `repology`, `git-tags`, `git-refs`, private terraform registries | `"timestamp-optional"` for those packages only. They then get NO wait; say so |
| a security PR ignores the group, the schedule or the variant | each alert adds a rule after yours with `force` | set the key inside `vulnerabilityAlerts`; keep a variant with `versionCompatibility` |
| lookups bypass the mirror or proxy | a manager or the default registry supplies the URL | Maven Central: global `urlReplacements` (>= 45.43.0, self-hosted). Other registries: `registryUrls` in a rule, which replaces the whole list. Not: `registryAliases` for maven (only image references) |
| `no-result`, or "External host error causing abort" | registry answer, not a config error; rcd does no lookups | read the debug line before it: 404, unauthorized or connection. `hostRules` for credentials; an abort is a 429 or 5xx (`debugging.md`, "Lookup failures") |
| "Value is not updated" or "Digest is not updated", then "update-failure" | after the edit, the manager still reads the old value: it reads a lock file, or it does not write a digest for that kind of reference | digest: `pinDigests: false` for that manager or depType. Value from a lock file (nix): no option; disable that dependency and use a regex manager |
| "Cannot find replaceString" | the text to replace is not in the file; often a jsonata manager with version and digest | a regex manager whose match spans the name, version and digest |
| `lockedVersion` is null in an npm workspace | a hoisted dependency: Renovate looks only for `<workspace>/node_modules/<dep>` in the lock file | Renovate defect; no option fixes it. Say so |
| a changed or generated file is missing in the PR, or a lock file keeps the project's old version | Renovate commits only the files its manager knows, and `bumpVersions` runs last | extra file: `postUpgradeTasks` with one command and `fileFilters` (self-hosted). Own version in a lock file: a second `bumpVersions` entry |
| a GitLab MR merges before its pipeline exists | platform automerge while "Pipelines must succeed" is off | turn that project setting on, or `platformAutomerge: false` |

Valid answers include: no option does this; this looks like a Renovate or
platform defect; a newer version fixes it; only the operator of the runner can
change it (`globalOnly`). Say it in the first sentence, then look for a config
workaround and label it as one, with its side effect. Never invent an option.
Give the most specific cause the user's files support, marked as an inference.
Do not search the disk for Renovate's source: `search_renovate_source` searches
the version rcd uses. Cite version and file.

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

Pass the user's Renovate version as `targetVersion`: `versionGaps` names options
and presets of the config that it lacks. Compare it with `renovateVersion`:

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
| a reminder tied to one dependency's next bump | `prBodyNotes` on a repo-local rule | a README bullet nobody reads at merge time |
| a different cadence for one class of updates | `schedule` inside that rule | a second top-level `schedule:*` preset (`schedule` is not mergeable, it replaces the repo-wide window) |
| a rule for regex-manager deps | `matchManagers: ["custom.regex"]` | `"regex"` (migrated silently; write the current spelling) |
| a version in a Dockerfile, workflow or script | `customManagers:dockerfileVersions` or `:githubActionsVersions`; `# renovate:` marker above the variable | a hand-written regex manager or marker |
| tidy or dedupe after an update | `postUpdateOptions` (`gomodTidy`, `npmDedupe`, `pnpmDedupe`) | a `postUpgradeTasks` shell recipe running the same command |
| a tool for a `postUpgradeTasks` recipe | `installTools: { node: {} }` plus the version in the rule's `constraints` | a version inside the `installTools` value; relying on what CI installs |
| one more setting on an inherited group | a later rule with `extends: ["monorepo:x"]` or `matchJsonata: ["groupName = 'x monorepo'"]` that sets only the new key | `matchGroupName` (does not exist) |
| bump the project's own version with each dependency PR | `bumpVersions` with `filePatterns`, `matchStrings` (group named `version`) and `bumpType` | `bumpVersion` for a manager that does not implement it (bun); `postUpgradeTasks` |
| query a private feed | a rule with `matchDatasources` and `registryUrls`, listing every registry still needed | assuming that the default registry is still queried |
| replace a package with another one | `replacementName` and `replacementVersion` in a rule; the version must be a complete one | "latest" (Renovate does not look up the new package); a template in the literal field (use `replacementNameTemplate`); gradle, gomod and bun catalogs (not supported) |
| fewer PRs for one team or manager | `prPriority` decides who gets the free slots; no quota per rule exists | `prConcurrentLimit` in a rule (it only changes the threshold for the repo-wide count) |
| other wording in the PR title or commit | `commitMessageTopic`, `commitMessageExtra`, `semanticCommitScope` in a rule; in the PR table `prBodyDefinitions.<Column>`; fields in `reference/templates.md` | `overrideDepName` (it changes matching and can break the file update); a guessed variable (it passes validation and renders empty) |
| look up another package name | a rule with `overridePackageName`, scoped by `matchManagers` and `matchDatasources` | a custom manager |
| an org-wide setting | the shared preset every repo extends | the same lines copied into each repo |

Before writing any `customManagers` entry, read `reference/custom-managers.md`.
For first-party exemptions, GitHub Actions and reusable workflows that must stay
on a tag (OIDC), read "First-party packages and workflows" in
`reference/matchers-and-rules.md`: write one rule per identity, and `github-actions`
names are always `owner/repo`, never a URL or a workflow path.
For relative preset references, read `reference/preset-repos.md`: they work only
inside a preset file, never in a repo's own config.

Before writing any `match*` list with more than one entry, a `*`, a `/…/`
regex or a `!`, read `reference/string-patterns.md` (recognition and
combination rules, a negation over an enumeration, a glob over a regex).
`reference/matchers-and-rules.md` has the semantics of each matcher; read it
before combining matchers or touching an update-type block.

#### Versioning recipes

Match the name exactly as `extract_deps` reports it, and add
`matchCurrentValue` when only some versions have the format. Prove the result with
`check_versions`. Details and limits: `reference/versioning.md`.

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

### Facts that change the edit (verified 44.x to 45.44; `reference/gotchas.md` has the rest)

- Repo `packageRules[0]` lands at merged index ~713 under `config:recommended`;
  later rules win per key.
- Order per update: packageRules, then the update-type block, then
  packageRules again. A matching rule that sets a key directly beats the block
  for that key, also when the block comes from a preset or sits in the same
  rule. The block wins only over top-level values. So a rule's
  `automerge: true` DOES automerge majors despite `major: { automerge: false }`;
  to keep majors out, put `matchUpdateTypes: ["!major"]` on the rule.
- The same `groupName` is not the same branch. Majors get `major-<slug>` unless
  `separateMajorMinor` is false. A replacement always gets its own branch. Lock
  file maintenance never joins the group branch.
- Order in a branch: package file edits (including `bumpVersion`), lock files
  and artifacts, `postUpgradeTasks`, `bumpVersions`, commit. No command sees the
  version that `bumpVersions` writes.
- Custom managers edit only the matched file. A lock file stays stale in that PR
  and a frozen install fails; say so when you offer one.
- `rangeStrategy: auto` depends on the manager. For pep621 it is `replace`: a
  release inside the range gives no PR and does not touch `uv.lock`. nuget sets
  `bump` in its own manager block, which beats a top-level value. Scope an
  override with `matchManagers`.
- `pinDigests` needs a manager that writes a digest for that kind of reference.
  pre-commit cannot convert a plain tag, and github-actions cannot pin a `with:`
  input.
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
- Newer versions still waiting appear in the PR's Pending column.
  `config:recommended` removes that column for go, maven, npm, nuget, packagist,
  pypi and rubygems; a later rule with `prBodyColumns` restores it.
- `pinDigests: false` stops future pins only; merge the exemption before
  reverting SHAs.
- Regexes are RE2: no lookahead, lookbehind or backreferences; a validator
  that warns `RE2 not usable` proves nothing about regexes.
- Features are gated by the consumer's pinned Renovate, not latest;
  `reference/gotchas.md` lists the thresholds.

#### Self-hosted runner

| topic | fact |
| --- | --- |
| a default that repos may override | non-`force` global config, `inheritConfig` or a shared preset |
| a value that repos must not change | `force` with single leaf keys. Never `enabled: true`: `force` is applied again at every merge, so it re-enables what a rule disabled |
| exit code | 1 when anything was logged at ERROR. A WARN such as "Error updating branch" exits 0 |
| tools | under `binarySource: "global"`, `constraints` and `installTools` are ignored; the image must have the tool |

More: `reference/debugging.md`, "Self-hosted runner notes".

### 5. Resolve after, then prove

Read the saved file back and `run_config` exactly that text, again after every
later edit: a lost space in a template or regex is still valid config, so
nothing else reports it. Proceed only when `accepted` is true with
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
- **A custom manager** is proven by extraction against the real file. The same
  goes for `managerFilePatterns`, `ignorePaths`, `includePaths` and
  `enabledManagers`.
  1. `run_config` the edited config.
  2. `extract_deps` with that `runId`, the real file's path from the repository
     root as `fileName` and its text as `content`. Read the rows,
     `explanation`, `notes` and, when your manager did not run, `claims` and
     `fileSelection`.
  3. `simulate` on the same `runId` with the row's `dep` object.

  This proves extraction, not the lookup or the write-back. Regexes run as
  JavaScript `RegExp`: a note flags syntax that RE2 refuses, and Renovate will
  not run it. A typo (`datasoure=`) loses rows, so check that every expected row
  is there. Details: `reference/custom-managers.md`.
- **`matchJsonata`**: `simulate` evaluates it with Renovate's own matcher over
  the config plus the dep fields you pass. `readFields` is always `[]`, so a
  field you left out gives a plain `no-match`, not `no-input`. Set every field
  the expression reads and run one control dependency that must match. A field
  that the dep schema refuses (`registryUrl`) cannot be proven this way; say so.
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
   what was not, and what to watch. A custom manager that was not run against the
   real file and a preset that could not be fetched belong here.

State what is true for this config. Put counts in context ("734 rules: 1 yours,
733 from `local>org/renovate-config`"). Claim only checks you ran.

# Template fields and helpers

Copied from Renovate 45.44.5 (`util/template/index.js`). Re-verify per pin.
Templates are Handlebars, without HTML escaping: `{{x}}` and `{{{x}}}` give the
same text.

**Unknown fields pass validation and render as empty.** The run logs `Disallowed
variable names in template` at INFO with the names. Never guess a name:
`prettyCurrentVersion`, `pendingVersions` and `upgradeType` do not exist.

## Which option changes what

| part | option |
| --- | --- |
| "react" in "Update dependency react to v19" | `commitMessageTopic` |
| "to v19" | `commitMessageExtra` |
| "Update" | `commitMessageAction` |
| the scope in `chore(deps):` | `semanticCommitScope` |
| the type in `chore(deps):` | `semanticCommitType` |
| text after the title | `commitMessageSuffix` |
| a cell of the PR table | `prBodyDefinitions.<Column>`, shown if the column is in `prBodyColumns` |
| an extra note in the PR | `prBodyNotes` |

- The PR title comes from the same parts. Do not set `commitMessage` or
  `prTitle`; editing them directly is deprecated.
- Set these in a rule. Some managers and datasources have their own default
  (cargo: `commitMessageTopic: "Rust crate {{depName}}"`), which beats a
  top-level value.
- In a grouped PR the `group` block supplies the topic (`{{{groupName}}}`). Change
  it with `group: { commitMessageTopic: … }`.
- Do not use `overrideDepName` for wording. It changes what later rules match.
  It can also break the file update: Renovate compares the name when it extracts
  the file again (debug line `depName mismatch`).

Example, the current version with exactly one `v`:

```json
{
  "matchPackageNames": ["example/tool"],
  "commitMessageExtra": "from v{{replace \"^v\" \"\" currentVersion}} to v{{replace \"^v\" \"\" newVersion}}"
}
```

## Fields

- **Names:** `depName`, `depNameLinked`, `depNameSanitized`, `packageName`,
  `packageScope`, `newName`, `newNameLinked`
- **Current:** `currentValue`, `currentVersion`, `currentVersionAgeInDays`,
  `currentVersionTimestamp`, `currentDigest`, `currentDigestShort`, `major`,
  `minor`, `patch`
- **New:** `newValue`, `newVersion`, `newVersionAgeInDays`, `newDigest`,
  `newDigestShort`, `newMajor`, `newMinor`, `newPatch`, `prettyNewVersion`,
  `prettyNewMajor` (both with `v`), `releaseTimestamp`
- **For display:** `displayFrom`, `displayTo`, `displayPending` (latest version
  still waiting)
- **Kind of update:** `updateType`, `isMajor`, `isMinor`, `isPatch`, `isPin`,
  `isPinDigest`, `isRollback`, `isReplacement`, `isLockfileUpdate`,
  `isVulnerabilityAlert`, `vulnerabilitySeverity`, `isGroup`, `isRange`,
  `isSingleVersion`
- **Where:** `manager`, `categories`, `datasource`, `effectiveDatasource`,
  `versioning`, `depType`, `depTypes`, `prettyDepType`, `packageFile`,
  `packageFileDir`, `parentDir`, `indentation`
- **Source and notes:** `sourceUrl`, `sourceRepo`, `sourceRepoName`,
  `sourceRepoOrg`, `sourceRepoSlug`, `references`, `hasReleaseNotes`,
  `releaseNotes`, `releases`, `versions`, `version`, `body`, `url`, `project`,
  `logJSON`
- **Run:** `repository`, `parentOrg`, `topLevelOrg`, `platform`, `baseBranch`,
  `renovateVersion`, `recreateClosed`, `semanticPrefix`, `upgrades`
- **Values of config options:** `additionalBranchPrefix`, `addLabels`,
  `allowedVersions`, `branchName`, `branchPrefix`, `branchTopic`, `commitBody`,
  `commitMessage`, `commitMessageAction`, `commitMessageExtra`,
  `commitMessagePrefix`, `commitMessageSuffix`, `commitMessageTopic`,
  `gitAuthor`, `group`, `groupName`, `groupSlug`, `labels`, `prBodyColumns`,
  `prBodyDefinitions`, `prBodyNotes`, `prTitle`, `semanticCommitScope`,
  `semanticCommitType`, `separateMajorMinor`, `separateMinorPatch`,
  `separateMultipleMinor`, `sourceDirectory`

Not every field has a value in every place. Prove a template with `simulate`:
`rendered.titles` holds the finished commit message and PR title,
`rendered.prTable` the table in the PR, and `rendered.notes` names variables that
do not exist. A `{field}` in the text is a value you must set on `dep`.

## Helpers

| helper | use |
| --- | --- |
| `replace` | `{{replace '<regex>' '<text>' depName}}`; replaces all matches, RE2 |
| `lowercase`, `uppercase` | `{{lowercase depName}}` |
| `containsString` | `{{#if (containsString depName 'python')}}…{{/if}}` |
| `equals`, `and`, `or` | `{{#if (and isMajor (equals manager 'npm'))}}…{{/if}}` |
| `includes` | `{{#if (includes labels 'x')}}`; the list must hold only strings |
| `split`, `lookupArray`, `distinct`, `toArray`, `toObject` | build and read lists and objects |
| `add` | two numbers only, otherwise an error |
| `encodeURIComponent`, `decodeURIComponent`, `encodeBase64`, `decodeBase64` | encoding |
| `toJSON`, `stringToPrettyJSON` | JSON output |

Built-in Handlebars blocks (`if`, `unless`, `each`, `with`, `lookup`) also work.

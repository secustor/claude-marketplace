# Templates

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

## Fields and helpers

The full list with a description of each field and helper is in Renovate's
documentation: <https://docs.renovatebot.com/templates/>. Look a name up there
before you use it; do not rely on memory.

That page describes the latest release. For the user's version, read the same list
in `https://github.com/renovatebot/renovate/blob/<version>/lib/util/template/index.ts`
(`exposedConfigOptions`, `allowedFields`).

Not every field has a value in every place. Prove a template with `simulate`:
`rendered.titles` holds the finished commit message and PR title,
`rendered.prTable` the table in the PR, and `rendered.notes` names variables that
do not exist. A `{field}` in the text is a value you must set on `dep`.

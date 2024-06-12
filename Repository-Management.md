## Table of contents

- [Table of contents](#table-of-contents)
- [Overview](#overview)
- [Repository Labels Management](#repository-labels-management)
- [Issue/Task Management](#issuetask-management)
  - [Issue/Task Management : Dependencies](#issuetask-management--dependencies)
  - [Issue/Task Management : Backlog Item Creation](#issuetask-management--backlog-item-creation)

## Overview

The purpose of this documentation is to list the set of tools used for managing
and automating the repository management.

## Repository Labels Management

[github-label-sync][github-label-sync-url] is used for the repository labels
management

- install

```bash
sudo npm install github-label-sync -g
```

- Update labels

```bash
export GITHUB_TOKEN="<your-github-token>" ;
github-label-sync \
  --access-token "${GITHUB_TOKEN}" \
  --labels ".github-labels.json" \
  "$(git remote get-url origin | grep -Po "(?<=github.com[:/])[^<]+(?=\.git)")"
```

## Issue/Task Management

### Issue/Task Management : Dependencies

- [`Github CLI`][6] : Github CLI is used for managing backlog items in form of
  `Issues` from the Terminal.
- [`ripgrep`][1]: Cross-platform `grep` replacement; used for detecting
  required parameters from markdown files.
- [`prettier`][5] : Used for formatting issue markdown files.
- [`remarkjs`][4] : Used for formatting issue markdown files.

### Issue/Task Management : Backlog Item Creation

- Copy the appropriate template from `.github/ISSUE_TEMPLATE` to
  `.github/ISSUES`
  - Ensure that the markdown file name matches your issue number.
  - use three-digit format for filename . e.g. `.github/ISSUES/001.md`
- Update the front-matter of the markdown file and ensure
  `title`,`milestone`,`project` are present. e.g

```markdown
---
title: "<submodule-name> module"
milestone: "v0.1.0"
project: "<github-project-name>"
number: 1
---

# FEATURE REQUEST

## Description of Request

## Reason or Need for Feature

## Design / Proposal / Acceptance Criteria

## Build Information

## Additional context
```

- Update the copied template with appropriate information.
- optionally use [`remark`][4] and [`prettier`][5] to format your issue
  markdown files

```bash
while read md;do
  cp "${md}" "${md}.bak"
  remark \
    --use remark-frontmatter \
    --use remark-reference-links \
    --use remark-toc='"tight" : true' \
    --use remark-stringify='bullet: "-",listItemIndent: "one"' \
    --output "${md}" \
    "${md}" || break ;
  prettier \
    --print-width="79" \
    --prose-wrap="always" \
    --parser="markdown" \
    --write \
    "${md}" || break ;
done < <(find ".github/ISSUES" -type f -name '*.md')
```

- use [`github-cli`][6] to create the issues
  - Ensure `GITHUB_TOKEN` environment variable is set to a Github token with
    appropriate permissions
  - Use the following snippet to create issues from changed/unstaged issue
    markdown files

```bash
while read issue_file;do
  title="$(rg -NPo '^title\s*:\s*"?([^"]*)"?$' --replace '$1' "${issue_file}")"
  milestone="$(rg -NPo '^milestone\s*:\s*"?([^"]*)"?$' --replace '$1' "${issue_file}")"
  project="$(rg -NPo '^projects\s*:\s*"?([^"]*)"?$' --replace '$1' "${issue_file}")"
  gh issue create --title "${title}" -F "${issue_file}" --milestone "${milestone}" --project "${project}" --assignee "@me"
done < <(
  git ls-files --others --exclude-standard -- ':(glob).github/ISSUES/*.md' ;
)
```

- The created issue would have formatting issues due to including YAML front
  matter file. Manually edit and fix it on Github UI.
- Use the following example snippet as a template to update labels

```bash
gh issue edit --add-label "Issue: Feature" "1"
```

- Commit your issue to the repository.
  - Use [`conventional commit`][7] message format
  - As an example,you can use the following snippet to generate conventional
    commit message :

```bash
while read issue_file;do
git add "${issue_file}" ;
pre-commit ;
git add "${issue_file}" ;
git commit -m "chore(issues): issue \`$(basename -s.md "${issue_file}")\` initial commit" || break ;
done < <(
  git ls-files --others --exclude-standard -- ':(glob).github/ISSUES/*.md' ;
)
```

[github-label-sync-url]: https://github.com/Financial-Times/github-label-sync
[4]: https://remark.js.org
[5]: https://prettier.io/
[6]: https://cli.github.com
[7]: https://www.conventionalcommits.org/en/v1.0.0
[1]: https://github.com/BurntSushi/ripgrep

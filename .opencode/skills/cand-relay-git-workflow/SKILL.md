---
name: cand-relay-git-workflow
description: Commit and pull request rules for the cand-relay repository. Use whenever creating a commit, writing a commit message, pushing a branch or opening/updating a pull request.
---

<!--
SPDX-FileCopyrightText: 2026 Copyright (c) Contributors to cand-relay

See the NOTICE file(s) distributed with this work for additional
information regarding copyright ownership.

This program and the accompanying materials are made available under the
terms of the Apache License Version 2.0 which is available at
https://www.apache.org/licenses/LICENSE-2.0

SPDX-License-Identifier: Apache-2.0
-->

# cand-relay Git Workflow

Do not commit, push or open PRs unless the user asks for it.

## Commits

- Use Conventional Commits (enforced by the `conventional-pre-commit` commit-msg hook) with the
  crate as scope, e.g. `fix(cand-relay-core): ...`, `feat(cand-relay-backend-vector): ...`,
  `chore(deps): ...`. Check `git log --oneline -10` for the style.
- Every commit must carry a DCO sign-off: `git commit -s`
  (adds `Signed-off-by: Name <email>` from the git config).
- Do not add `Co-authored-by:` trailers or any other AI attribution to commit messages.
- Before committing, inspect `git status` and `git diff`, stage only the intended files and
  never commit secrets or the local `cand-relay.toml`. Run the pre-commit hooks
  (`make precommit`) and fix findings.
- If a hook rejects the commit, fix the issue and create a new commit; do not amend a failed
  commit or skip hooks.

## Pull requests

### Description

Use the Eclipse OpenSOVD PR template from the organization defaults in
`eclipse-opensovd/.github`:

```sh
gh api repos/eclipse-opensovd/.github/contents/PULL_REQUEST_TEMPLATE.md --jq .content | base64 -d
```

Fill in every section of the template (drop the HTML comments and the SPDX header):

- **Summary**: what, why and how.
- **Checklist**: tick only items that are actually done; remove irrelevant lines.
- **Related**: linked issues/PRs (`Fixes #12`, `Closes #34`), or remove if none.
- **Notes for Reviewers**: open questions, decisions, known limitations (optional). Mention
  if Vector backend code changed but could not be compiled (no XL Driver Library).

### PR description trailer

Some contributors must add a trailer to the PR description (e.g. a ticket reference or a
statement required by their organization). It is configured per user in the gitignored file
`.opencode/pr-trailer` (relative to the repository root).

1. Check whether `.opencode/pr-trailer` exists.
2. If it exists, append its content verbatim at the end of the PR description, after the
   template sections, separated by an empty line.
3. If the file does not exist, no trailer is needed. Do not create the file or invent a
   trailer.

The trailer applies only to the PR description, never to commit messages.

### Creating the PR

1. Inspect `git status`, the remote tracking branch, and all commits of the PR against the
   base branch (`git log origin/main..HEAD`, `git diff origin/main...HEAD`), not just the
   latest commit.
2. Verify every commit follows the commit rules above.
3. Push the branch (`git push -u origin <branch>`; never force-push unless asked).
4. Create the PR with `gh`: write the description (filled template plus the PR trailer, if
   configured) to a temporary file and run
   `gh pr create --title "<conventional commit style title>" --body-file <file>`.
   Return the PR URL.

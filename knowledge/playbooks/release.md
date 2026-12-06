---
type: Playbook
title: Cut a release
description: How a new version of the tool and baseline is published: each merge to main that changes them releases one by itself.
tags: [release]
status: stable
generated: { by: claude-code/claude-opus-5-5, at: 2026-12-06T16:30:00Z }
sources:
  - id: workflow
    resource: ../../.github/workflows/release.yml
    title: .github/workflows/release.yml
  - id: versions
    resource: ../rules/baseline-content.md
    title: What belongs in the baseline
---

# Steps

1. Give each commit the type its change has in the table in
   [what belongs in the baseline](../rules/baseline-content.md): a
   breaking change (`feat!:` or a `BREAKING CHANGE:` footer) for a major
   one, `feat` for a minor one, `fix`, `docs` or another type for a
   patch.[^versions]
2. Title the pull request with what changes in the baseline. The
   release notes list the titles of the pull requests in it, and
   `okf status` prints them to agents in other repositories.
3. The owner merges. If the merge changes `cmd/`, `internal/`,
   `knowledge/baseline/`, `go.mod`, `go.sum` or the `Dockerfile`, the
   release workflow tests it, tags the next version from the commits
   since the last tag, builds the binaries, pushes the image as
   `ghcr.io/salkz/okf-kit:<tag>` and `:latest`, and creates the GitHub
   release.[^workflow] A merge of anything else ships with the next one,
   and merges made while a release runs go out together in the next.
4. If a run fails, re-run it. One that failed after pushing its tag
   publishes that tag.

A tag `v<major>.<minor>.<patch>` pushed by hand publishes that version
instead, for example to release what is on `main` without a merge.

# Who

The owner decides that a release happens, by merging. A merge to `main`
that changes what the kit ships is a release: every repository that
updates gets it, and a major version tells their agents to stop and ask
the owner. An agent may push a tag by hand only when the owner said so
for that release.

# After the first release

The container package on GitHub starts out private. It has to be made
public once, in the package's settings, for other machines to pull it
without logging in.

[^workflow]: .github/workflows/release.yml
[^versions]: What belongs in the baseline

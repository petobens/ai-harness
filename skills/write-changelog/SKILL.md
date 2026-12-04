---
name: write-changelog
description: >-
    Writes reader-focused changelogs and release notes grouped by the impact of
    each change. Use when asked to summarize commits or revise a changelog.
metadata:
    short-description: Write release notes grouped by reader impact
    category: git
    requires:
        bins:
            - git
---

# Write Changelog

Read the target repository's changelog and release instructions. Return a draft
unless the user asks to edit the file. Preserve the project's version headings,
release dates, and any format required by its release workflow.

Use the commits or range requested. By default, review changes since the latest
release tag on the current branch, or the branch history for a first release.
Check diffs and merged PRs when a commit subject leaves the outcome unclear.
Place pending changes under `## [Unreleased]`. For dated releases, use the
repository's format or default to `## [<version>] - <YYYY-MM-DD>`.

## Release sections

Follow the repository's requested categories. Otherwise, use the following
headings in order and omit empty sections:

- **Breaking changes** for changes that require readers to migrate. Name the
  affected command, API, or behavior and explain what to do.
- **Features** for new capabilities and meaningful enhancements.
- **Bug fixes** for corrections to existing behavior.
- **Performance improvements** for changes that reduce runtime or resource use.
  Include measurements when the source provides them.
- **Security** for vulnerabilities and security-relevant changes. Retain
  advisory links when available.
- **Other changes** for notable reader-facing changes that fit nowhere else.

Write one short bullet per outcome. Combine related commits and put each outcome
in a single section. Include routine tooling updates only when they matter to
the intended audience.

End each bullet with a parenthesized link to the implementing PR, or to the
commit when there is no PR. Keep these links together on the final source line
of the sentence. Use the PR number or abbreviated SHA as the link text and the
full SHA in commit URLs. Verify references against the repository history.
Leave pending work unlinked until a PR or commit exists.

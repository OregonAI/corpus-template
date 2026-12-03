# Changelog — {{CORPUS_NAME}}

Keep a Changelog format; ISO dates. Change types: Added, Source-Updated,
Superseded, Repealed, Removed, Verified, Fixed, Security.
Repo-curation dates only — official effective dates live in frontmatter.

## [Unreleased]

### Fixed
- 2026-12-03: the monthly `drift` job in `scheduled.yml` no longer runs in `OregonAI/corpus-template` itself
  (the template's empty manifest made it red every month and let an empty drift PR merge, #49). Corpora
  made from the template run it unchanged.

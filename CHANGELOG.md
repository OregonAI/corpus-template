# Changelog — {{CORPUS_NAME}}

Keep a Changelog format; ISO dates. Change types: Added, Source-Updated,
Superseded, Repealed, Removed, Verified, Fixed, Security.
Repo-curation dates only — official effective dates live in frontmatter.

## [Unreleased]

### Added
- 2026-12-12: the `Dockerfile` builds the semantic (vector) index in the image build (#55, corpus-toolkit#256).
  Stage 1 fetches the pinned static model (`corpus-fetch-semantic-model`, checked against
  `_meta/semantic-model.manifest.json`) and builds the index (`corpus-build-semantic-index`); the serving image
  copies only `/embeddings` and sets `CORPUS_EMBEDDINGS_DIR`, so it holds the index for exactly its own content and
  no model. `_meta/corpus.yml` now enables `semantic_search_module` and names `semantic_backend`, `semantic_model`
  and `semantic_model_revision`. Stage 1's toolkit install is derived from `requirements.txt` (still the only pin
  site). Queries need `CORPUS_SEMANTIC_ENCODER_URL` at run time. `tests/test_image.py` pins all of it. Needs
  corpus-toolkit v1.41.0, so `requirements.txt` moves to it.

### Fixed
- 2026-12-03: the monthly `drift` job in `scheduled.yml` no longer runs in `OregonAI/corpus-template` itself
  (the template's empty manifest made it red every month and let an empty drift PR merge, #49). Corpora
  made from the template run it unchanged.

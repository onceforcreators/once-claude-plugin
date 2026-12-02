---
name: release-metadata
description: Prepare or review ONCE release metadata (titles, artist names, featured artists, writers, ISRC, UPC, genres, languages, AI disclosure, covers) so it passes ONCE and store validation on the first try. Use before submitting a release, when a ONCE release was rejected or needs attention, or when someone asks how a field should be filled.
---

# Get ONCE release metadata right

Most rejected releases fail on metadata, not audio. The rules change, so read the current ones
every time rather than relying on memory of them.

## Sources of truth (all on the `once` connector)

- `get_metadata_rules`: the metadata hitlist as markdown (same content as the
  `mcp://docs/metadata-rules-hitlist` resource).
- `get_release_schema`: every release and track field, required or optional, with allowed values.
- `get_distribution_stores`: store ids for `distribution_store_ids`.
- `get_once_info` with a `question`: matching sections of docs.once.app, with links.
- Public, no sign-in: https://beta.once.app/v1/metadata-rules

## Working method

1. Fetch the rules and the schema before collecting anything.
2. Collect values from the person. Ask when unsure; never guess an ISRC, a writer's legal name, a
   release date or a genre.
3. Check each value against the rules and the schema, then save it to the draft with
   `upsert_release_snapshot`.
4. For a release already in ONCE, read it with `get_release_metadata` and list every field that
   breaks a rule, quoting the rule, before suggesting a fix.

## Frequently missed

- Artist names match across the release and its tracks unless it is genuinely a compilation.
- Featuring, remix and version information goes in the dedicated fields, not the title.
- Localized artist names take an ISO 639-1 language code. Non-Latin metadata also declares its
  script in `language_and_script_code` (for example `ja-Kana`) and can carry a Latin
  transliteration in `title_locals` / `artist_locals` so listeners can find it.
- Contributor roles come from a fixed vocabulary in the schema.
- Covers of someone else's song are declared as covers, with the original writers credited.
- AI-assisted audio is disclosed.

---
name: release-music
description: Prepare and send a music release with ONCE through the ONCE connector - assemble metadata, add audio and cover art from links, choose stores and submit for distribution. Use when someone wants to release, distribute or put out a song, single, EP or album with ONCE, or to finish a ONCE draft.
---

# Release music with ONCE

ONCE delivers a release to Spotify, Apple Music, YouTube Music, TikTok, Amazon and other stores.
The tools below are on the `once` connector bundled with this plugin. The first call opens a
sign-in to the person's ONCE account; they sign in themselves.

## Order of operations

1. **Read the rules first.** `get_metadata_rules` decides what to collect and how it must be
   written (see the `release-metadata` skill).
2. **Read the schema.** `get_release_schema` lists required and optional release and track fields.
3. **Start or resume a draft.** `upsert_release_snapshot` creates a draft and returns its
   `releaseId`; call it again with that id as details arrive. `list_releases` finds an existing
   draft and `get_release_metadata` reads one back.
4. **Add audio and cover art.** `upload_file_from_url` takes a direct, publicly reachable link to
   the file itself (not a share or preview page). Cover art must be square and meet the size rule
   in the tool description; if the result says the art was upscaled, tell the person. Files can
   also be added to the draft in the ONCE app.
5. **Choose stores.** `get_distribution_stores`, then `set_distribution_stores`. Leaving it out
   means every supported store.
6. **Confirm, then submit.** Read the final title, artists, tracks, release date and stores back
   to the person and get a clear yes. `submit_release` starts delivery right away and cannot be
   recalled. It returns field errors when metadata is incomplete: fix those and submit again.
   Releases use credits from the person's ONCE account, which they manage in the ONCE app.
7. **Track it.** Delivery is asynchronous. Use the `release-status` skill to check progress.

## Rules that catch most releases out

- Never invent metadata. Unknown ISRC, writer legal name, release date or genre: ask.
- Featured artists, remixers and version tags go in their own fields, not in the title.
- Every track needs at least one writer with a first and last name (legal name, or the name the
  writer is registered under at their PRO).
- A release date less than 3 days out may go live a day or two late; a past date is rejected by
  some stores.
- AI-assisted audio is disclosed. `detect_audio_ai` shows how ONCE's detection reads a track.
- After submission, `add_distribution_stores` adds stores and `takedown_release` removes the
  release. A takedown takes days and cannot be withdrawn; confirm both with the person.

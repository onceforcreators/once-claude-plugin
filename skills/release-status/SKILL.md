---
name: release-status
description: Check where a ONCE release is live, why a store rejected it, when it should go live, and how a release or the whole catalog is streaming, using the ONCE connector. Use for questions like "is my single live on Spotify", "why is my release stuck", "how were my streams last month" or "which store streams this the most".
---

# Check ONCE release status and streams

All tools below are on the `once` connector bundled with this plugin.

## Find the release

`list_releases` returns the signed-in account's releases, newest first, paged with
`limit`/`offset` (`nextOffset` is null on the last page). Match by title; if more than one fits,
ask which.

## Is it live, and where?

- `get_release_status` gives per-store delivery status from the distributor.
  - `aggregateStatus` is live; `storedRevelatorStatus` is what `list_releases` shows as
    `revelator_status`. They can differ: trust the live one.
  - `dateLive` stays null until a store has the release live. Status 50 "Delivered to DSP" is not
    live yet.
  - `linkPending: true` means live at the distributor but the store link does not resolve yet.
  - `supported: false` is a store ONCE no longer offers.
- `get_release_job` shows the latest delivery job when a release looks stuck.
- `get_once_info` with the `releaseId` gives the go-live estimate (stores usually take 1 to 3
  business days, held until a future release date) and `nextCheckAt`.
- A release in `attention_needed` usually has a metadata problem: switch to the
  `release-metadata` skill.

## How is it streaming?

- `get_performance_summary`: catalog-wide totals, daily series, top stores and top releases.
  Defaults to the 30 days ending at the newest fully synced day.
- `get_release_performance`: one release, per store, and per track with `includeTracks: true`.
- `fromDate`/`toDate` (YYYY-MM-DD) set a custom window.
- Past `freshness.storesThrough` the response is `partial: true` and `periodChangePct` is null;
  say the numbers are incomplete rather than reading a drop into them. Stores report with a lag of
  a few days, and ONCE syncs about hourly.
- A release that never reached a store returns `release_not_distributed`.

## Changing stores

`add_distribution_stores` sends a submitted release to more stores; `takedown_release` removes it
from some or all. Both act on real stores: confirm with the person first. A takedown takes days and
cannot be withdrawn.

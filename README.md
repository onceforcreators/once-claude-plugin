# ONCE for Claude

[ONCE](https://once.app) distributes independent artists' music to Spotify, Apple Music,
YouTube Music, TikTok, Amazon and other streaming services, and reports how it performs. This
plugin connects your ONCE account to Claude.

## Install

In Claude Code:

```
/plugin install once --marketplace onceforcreators/once-claude-plugin
```

In the Claude apps, add it from the plugin directory.

## What it adds

- **The ONCE connector** (`https://beta.once.app/api/mcp/claude`). You sign in to your own ONCE
  account the first time Claude uses it.
- **Skills**
  - `release-music`: prepare a release, add audio and cover art, choose stores and send it, with
    a confirmation before anything goes to stores.
  - `release-metadata`: get titles, artists, writers, codes and disclosures right the first time.
  - `release-status`: where a release is live, why it is held up, when it should go live, and
    how it is streaming.

## Try

- "Show my ONCE releases"
- "Is my latest release live on Spotify yet?"
- "How were my streams over the last 30 days?"

Requires a ONCE account. Releases use credits from your ONCE account, managed in the ONCE app.
Streaming numbers follow each store's reporting, which usually lags a few days.

- Support: https://once.app/support
- Privacy: https://beta.once.app/privacy
- Terms: https://beta.once.app/terms

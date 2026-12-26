# Athenous for Spotify Ads

Spotify ads: campaign review, audio script and reach plan. Paste your exports and get a short answer first, then the evidence behind it. No account is needed.

Athenous is independent of Spotify. Spotify does not make, sponsor or endorse this plugin.

## What you can ask

- "Did my Spotify campaign work?"
- "Write a 30 second audio ad."
- "How much budget do I need for a local launch?"

## Skills

| Skill | What you get |
| --- | --- |
| `spotify-ads-campaign-review` | What reach and frequency you bought, and what it changed |
| `spotify-ads-audio-script` | Timed scripts with voice and sound directions |
| `spotify-ads-reach-plan` | Budget, audience and dates for a useful frequency |

## What you need

Spotify Ads Manager exports (CSV or pasted tables). Each skill lists the columns it uses. Remove names, emails and phone numbers of people before you paste a file.

The skills read and write text. They do not change your ads, budgets or website.

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-spotify-ads
/plugin install athenous-spotify-ads@athenous-spotify-ads
```

## Connect Athenous (optional)

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read the campaigns and results already synced to your workspace instead of an export. This needs an API, Pro, Agency or Enterprise plan.
- **Does not read:** listening data, brand lift results, promo code sales. For these you still need an export.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/skills/?utm_source=github&utm_medium=repository&utm_campaign=athenous-spotify-ads)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.

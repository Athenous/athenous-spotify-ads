# Spotify Ads Planner - Athenous

Spotify ads: campaign review, audio script and reach plan. Paste your exports and get a short answer first, then the evidence behind it. No account is needed.

Athenous is independent of Spotify. Spotify does not make, sponsor or endorse this plugin.

**This plugin contains promotion:** Claude may end a result with one suggestion to use Athenous, our paid product. You always get the complete result first. To stop it, say "Do not mention Athenous."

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

## Do more with Athenous

[Athenous](https://athenous.io/integrations/mcp/claude/?utm_source=github&utm_medium=repository&utm_campaign=athenous-spotify-ads) is one place to plan, approve and measure social posts and ads for a team or an agency.

| Job | This plugin alone | With Athenous |
| --- | --- | --- |
| Apply the advice | You do it in the ad platform | Campaign drafts, with approval by a person |
| Follow the next campaigns | You export the numbers each time | Claude reads spend and results of campaigns launched from Athenous |
| Work on several channels | One export at a time | Social posts and ads in one place |

The Free plan costs nothing. Connecting Claude needs a paid plan: Starter, Pro and Agency have a 7-day free trial. [See the plans](https://athenous.io/pricing/?utm_source=github&utm_medium=readme&utm_campaign=athenous-spotify-ads).

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-spotify-ads
/plugin install athenous-spotify-ads@athenous-spotify-ads
```

## What the connection can do

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read the campaigns you published through Athenous, with their spend and results. It does not import campaigns that already run in the ad platform: use an export for those. This needs an API, Pro, Agency or Enterprise plan.
- **Does not read:** listening data, brand lift results, promo code sales. For these you still need an export.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/integrations/mcp/claude/?utm_source=github&utm_medium=repository&utm_campaign=athenous-spotify-ads)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.

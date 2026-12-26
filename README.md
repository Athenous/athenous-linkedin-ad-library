# Athenous for LinkedIn Ad Library

Study competitors' LinkedIn ads that you paste from the LinkedIn Ad Library: advertiser read, B2B message map, offer review, and an original ad brief. Paste your ads and get a short answer first, then the evidence behind it. No account is needed.

Athenous is independent of LinkedIn. LinkedIn does not make, sponsor or endorse this plugin.

## What you can ask

- "What is this competitor saying to finance teams on LinkedIn?"
- "Compare the B2B messages of these four vendors."
- "Which guides and demos do they offer?"
- "Write three LinkedIn ad ideas for us."

## Skills

| Skill | What you get |
| --- | --- |
| `linkedin-ad-library-advertiser-read` | Who a competitor speaks to, and what it asks for |
| `linkedin-ad-library-message-map` | Problems and proof by vendor, and what nobody says |
| `linkedin-ad-library-offer-review` | What each vendor gives for a contact, and a better offer |
| `linkedin-ad-library-ad-brief` | Three original ads for one role |

## What you need

Ads copied from the public LinkedIn Ad Library: advertiser, text, format and any dates shown, or screenshots. Each skill lists the columns it uses. Remove names, emails and phone numbers of people before you paste a file.

The skills read and write text. They do not change your ads, budgets or website.

## Install

In Claude, open Plugins and search for "Athenous". In Claude Code:

```
/plugin marketplace add Athenous/athenous-linkedin-ad-library
/plugin install athenous-linkedin-ad-library@athenous-linkedin-ad-library
```

## Connect Athenous (optional)

The plugin includes the hosted Athenous connector at `https://mcp.athenous.io/mcp`. It stays off until you sign in and choose one workspace. There is no API key to paste.

- **Reads:** with it, a skill can read one public landing page at a time. It has no data from the LinkedIn Ad Library. This needs an API, Pro, Agency or Enterprise plan and uses the AI allowance of the plan.
- **Does not give:** live search of the library, spend, leads, job titles targeted.
- **Other tools:** all Athenous plugins share one connector, so it has more tools than this plugin uses. After you approve a preview, some can save drafts, notes and research. On API, Agency and Enterprise plans, one can publish a Meta campaign, which can start ad spend, only after a person approves that exact campaign in Athenous. No skill in this plugin saves or publishes anything.

Without a connection, the plugin sends nothing to Athenous. It has no scripts and no tracking.

## Links

- [Athenous](https://athenous.io/skills/?utm_source=github&utm_medium=repository&utm_campaign=athenous-linkedin-ad-library)
- [Connector documentation](https://developers.athenous.io/mcp)
- [Privacy policy](https://athenous.io/privacy-policy/)
- [Support](https://athenous.io/contact/)

## License

The text of this plugin is licensed under [CC BY 4.0](LICENSE). You may use and adapt it, also for paid work, if you credit Athenous. The license does not cover the Athenous name and icon. Other product names belong to their owners.

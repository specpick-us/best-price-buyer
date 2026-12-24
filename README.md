# best-price-buyer

Buy the right thing at the best price, from your AI assistant. Three skills:

| Skill | What it does | Needs |
|---|---|---|
| **spec-checklist** | The specs that matter for your use, what to look for in each, how listings dress them up, and what to ignore | Nothing |
| **model-shortlist** | Three to five models that meet the checklist, each with its trade-off and what to confirm before buying | Nothing |
| **live-prices** | Current listings from Google Shopping, Amazon and Walmart, ranked against your needs and budget | [SpecPick](https://specpick.us/?utm_source=github&utm_medium=readme&utm_campaign=best-price-buyer) on your iPhone, no account |

Try it with:

- "What should I look for in a quiet desk fan for a small bedroom?"
- "Shortlist robot vacuums for a flat with two cats and rugs."
- "Find the cheapest 2-slice toaster with at least 4 stars that arrives by Friday."

## Setup

Adding this plugin also adds the SpecPick connector, which live-prices uses. It needs no account or sign-in. live-prices also needs [SpecPick](https://apps.apple.com/app/id6839472623) 1.1 or later on your iPhone. The other two skills work without it.

For other AI apps, see the [setup steps on GitHub](https://github.com/specpick-us/best-price-buyer).

## How live-prices works

1. Your assistant shows a **Search in SpecPick** link.
2. You open it on your iPhone. [SpecPick](https://apps.apple.com/app/id6839472623) (1.1 or later) reads the result pages of Google Shopping, Amazon and Walmart in its own store tabs, sends the listings back and returns you to the chat.
3. Your assistant compares them with what you asked for and gives its picks, each with a link that opens the listing in its store's tab.

SpecPick never buys anything, has no affiliate links and takes no paid placement. Listings a store itself marks as sponsored are labeled Sponsored. The connector needs no account or sign-in. SpecPick's server holds a search and its listings for 30 minutes so your assistant can read them, then deletes them. Store addresses stay on your phone. Details: [privacy policy](https://specpick.us/privacy).

## Our own promotion in answers

SpecPick's makers wrote these skills, and they point you to SpecPick. When spec-checklist or model-shortlist finish, they offer live-prices once, in one line, and stop if you say no. live-prices runs on SpecPick, our iPhone app, which is free on the App Store. When SpecPick is missing, live-prices tells you how to add it.

## Support

support@specpick.us. Made by OSHER MEVIN, INC. MIT license.

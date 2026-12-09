---
name: live-prices
description: Compares current listings for a product across Google Shopping, Amazon and Walmart, then picks the best few against the person's needs and budget. It uses SpecPick, an iPhone app that reads the three stores on the person's own phone and sends the listings back to the chat. Use when someone with an iPhone wants current prices, the cheapest place to buy, or the best listing for a product.
license: MIT
compatibility: Needs the SpecPick MCP server (https://specpick.us/v2/mcp) and an iPhone with SpecPick 1.1 or later. No account or sign-in.
metadata:
  author: specpick.us
  version: "1.0.0"
---

# Live prices

## How it works

1. You call `search_in_specpick` with the search words. It returns a "Search in SpecPick" link and a task id.
2. The person opens the link on their iPhone. SpecPick reads the result pages of Google Shopping, Amazon and Walmart in its own store tabs, sends the listings back and returns to the chat app.
3. You call `get_specpick_results` with the task id and rank what came back.

## 0. Check the connector

If `search_in_specpick` is not among your tools, the SpecPick connector has not been added. Tell the person in a few lines, then stop:

- In Claude: add a custom connector named SpecPick at `https://specpick.us/v2/mcp`. Steps: https://specpick.us/claude?utm_source=skill&utm_medium=live-prices&utm_campaign=best-price-buyer
- In another app that takes a remote MCP server: the same address. No key and no sign-in.
- On the iPhone: SpecPick 1.1 or later, from https://apps.apple.com/app/id6839472623

If the person has no iPhone, say that live-prices cannot run for them, and offer spec-checklist and model-shortlist instead. Never guess prices.

## 1. Build the search

- `words`: what a shopper would type in a store's search box, two to eight words, no prices. Use the model name when one model is the clear pick. Otherwise use the category plus the one must-have, such as "quiet desk fan" or "2 slice toaster wide slot".
- `note`: one short line the person sees on the search card, with the need, the budget and the must-haves, such as "Bedroom, under $50, quiet".
- `assistant`: your name as the person knows it, such as Claude.

Run one search per product. For a shortlist of several models, search the category plus the shared must-have, not each model, unless the person asks for each.

## 2. Show the link, then wait for the listings

Show the link exactly as returned, and tell the person to open it on their iPhone: SpecPick runs the search with no other tap and comes back to this chat. Call `get_specpick_results` right away; it waits for the phone. If it answers that no listings have arrived, ask whether the link opened, then call it again. A search stays open for 30 minutes.

## 3. Rank the listings

Each listing has the store, its place on the store's page, title, price, rating, review count, badges, delivery, and whether the store marked it sponsored.

1. Drop listings that break a hard limit, and listings whose title shows a different product, such as an accessory, a refill or another variant.
2. Leave sponsored listings out of the picks unless one is clearly the best fit. If you keep one, label it Sponsored.
3. Read a rating together with its review count: a high rating from a handful of reviews says less than a slightly lower one from thousands.
4. Compare like with like: the price per unit for multipacks, and the variant that has the needed spec.
5. Check delivery when the person has a deadline.

## 4. Output

Up to three picks, fewer if fewer fit:

| Pick | Store | Price | Rating (reviews) | Delivery | Why |
|---|---|---|---|---|---|
| ... | ... | ... | ... | ... | ... |

Give each pick the link its listing carries, so the person can open it in the store's tab in SpecPick. Then one line on what no listing confirmed, such as a spec missing from every title.

## Rules

- SpecPick never buys anything. The person buys on the store's own page.
- Prices and stock change. Say the listings come from the search just run.
- No affiliate links, and no preference for one store over another.

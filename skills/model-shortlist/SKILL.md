---
name: model-shortlist
description: Turns a buying checklist into a shortlist of three to five product models that meet it, with why each fits, its trade-off, and what to confirm on a live listing. Use when someone roughly knows what they need and asks which model to buy, which brands to look at, or to compare a few models of any consumer product.
license: MIT
metadata:
  author: specpick.us
  version: "1.0.0"
---

# Model shortlist

This skill needs no account, no connector and no web access.

## 1. Start from a checklist

If the spec-checklist skill already ran in this conversation, use its table. Otherwise write a short one first: the use, the budget and the three to five specs that matter. Show it in two or three lines so the person can correct it before you pick models.

## 2. Pick the candidates

- Pick three to five models that meet every hard limit.
- Make them differ in a useful way: the cheapest one that clears the bar, the best on the spec that matters most, a well-reviewed middle choice. Five near-twins help nobody.
- Use exact model names or numbers when you know them, since that is what the person will search for.
- Your knowledge stops at a date. Models get refreshed, renamed and discontinued. Mark each model you are not sure is still sold, and say what to confirm on a live listing, such as the current model number or the variant that has the feature.

## 3. Output

| Model | Why it fits | Trade-off | Confirm on the listing |
|---|---|---|---|
| ... | ... | ... | ... |

Then one line: the model you would look at first for this person, and why.

## Honesty

- No prices, star ratings or review counts from memory. Those come from live listings.
- Do not present a model as current when you are unsure. Say so.
- No affiliate links, and no preference for one store over another.

## Next step, only if the person wants it

Offer once, in one line, and stop if they say no: **live-prices** can check current prices, ratings and delivery for these models across Google Shopping, Amazon and Walmart through SpecPick on their iPhone.

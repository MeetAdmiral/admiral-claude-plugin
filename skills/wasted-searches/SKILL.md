---
name: wasted-searches
description: Find the searches in a Google Ads account that cost money and brought no result, and prepare a list to block. Use when someone asks what is wasting money, which search terms to block, or wants negative keywords for their own account.
---

# Searches that cost money and brought nobody

Needs the Admiral connector and a Google Ads account. For a pasted export, use the `block-list-from-an-export` skill.

## Read

1. `get_account_overview`: spend, clicks and conversions for the last 30 days.
2. `get_search_terms`: searches with a cost and no conversion. Each row has its own `currency`.
3. `get_keywords`: what the account chose to bid on.
4. `get_campaigns`: the `id` of each campaign, needed for a suggestion.
5. `get_open_proposals`: suggestions already waiting, so none is repeated.

If the account shows no conversions at all, say that first. Then nobody can tell a wasted search from a good one that was never counted, and conversion tracking is the thing to check before blocking anything.

## Judge

Sort each search into one of three groups and give the reason in a few words.

- **Block**: the person clearly wants something this business does not sell. Jobs, courses, free versions, another trade, another city. The words decide this, not the cost.
- **Watch**: it fits the business but has not brought a result yet. One or two clicks prove nothing, so the click count goes beside it.
- **Leave**: it is what the business sells.

If it is not clear what the business sells or where, ask before sorting.

## Show

A table with the search, clicks, cost with its currency, group and reason. Under it, the total cost of the Block group and nothing about future savings, because that figure is not known.

## Suggest

Offer to leave the Block group in Admiral, one suggestion for each campaign, and file them only after a yes. Use `file_proposal` with `action.type` set to `add_negative_keywords` and `action.params` holding `campaign_id`, `terms` (a list) and `match_type` (`EXACT` or `PHRASE`). Nothing changes in the ad account until a person approves it in Admiral, so say it is waiting there and not that the searches are blocked.

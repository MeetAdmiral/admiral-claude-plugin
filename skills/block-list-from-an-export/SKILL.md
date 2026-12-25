---
name: block-list-from-an-export
description: Turn a Google Ads search terms export (CSV or pasted rows) into a negative keyword list that can be pasted back into Google Ads. Works without an Admiral account. Use when someone shares a search terms report or asks for negative keywords from a file.
---

# A block list from a search terms export

No account or connector is needed. The person gives a search terms report, as a file or pasted.

In Google Ads the report is under Campaigns, then Insights and reports, then Search terms, with a download button above the table.

## Before sorting

Ask two things if the file does not make them clear: what the business sells, and where it serves customers.

Read the column names from the file. Exports in other languages and currencies are normal. Drop the total rows at the bottom so nothing is counted twice.

## Sort

- **Block** a search when its words show the person wants something the business does not sell.
- **Keep** a search that brought a conversion, whatever its words look like.
- **Unsure** goes in its own list with a question for the owner. A search with one or two clicks and words that fit stays out of the block list.

## Give back

1. The list, one per line, ready to paste. Use `"phrase"` for a word pattern that is wrong everywhere, such as `"jobs"`, and `[exact]` for one single search.
2. A check against the kept searches. Name any kept search that a phrase negative would also block, and change that entry to exact.
3. What the blocked searches cost in the file, with its currency and dates. Make no promise about savings.

Say that the person adds the list themselves in Google Ads, under Negative keywords.

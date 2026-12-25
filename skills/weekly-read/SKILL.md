---
name: weekly-read
description: Write a short plain read of the last seven days in a Google Ads or Meta ad account against the seven days before. Use for a weekly ads report, a client update, or when someone asks what changed in their ads this week.
---

# What changed this week

Needs the Admiral connector.

## Read

1. `get_daily_history` with `days` set to 15. The newest row is usually today, which is not finished, so leave it out. The seven days before it are this week, and the seven before those are last week. `spend_micros` divided by 1,000,000 is the amount.
2. `get_campaigns`: status, daily budget and spend for each campaign, with the account's currency.
3. `get_alerts`: what Admiral has flagged and not yet seen fixed.
4. `get_open_proposals`: what is waiting for a yes or no.

## Write

Five lines at most, for someone who does not run ads for a living.

1. What was spent, and how that compares with the week before.
2. How many results came in, and what each one cost. With no results, say so and give no cost per result.
3. The one campaign that explains most of the change, by name.
4. The most serious open alert, in plain words.
5. What needs a decision, and that it waits in Admiral.

With fewer than ten results in either week, give the counts and leave percentages out. A move from two to three is not a trend.

If days are missing from the history, say which ones, and do not fill them in.

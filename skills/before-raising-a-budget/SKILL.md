---
name: before-raising-a-budget
description: Check whether a campaign is ready for a bigger daily budget. Use when someone wants to spend more, scale a campaign, or asks where extra ad budget should go.
---

# Before raising a budget

Needs the Admiral connector.

## Read

`get_campaigns`, then `get_health`, `get_trends` and `get_alerts`.

## Four questions, in this order

Stop at the first no and explain it.

1. **Does it count results?** No conversions in 30 days means the extra money cannot be judged.
2. **Does it use what it has?** Compare `window.spend` with `daily_budget` times 30. A campaign well under its ceiling will not spend more because the ceiling moved.
3. **Is a result worth its cost?** Work out spend divided by conversions and ask what a customer is worth. The account cannot answer that part, the owner has to.
4. **Is anything broken?** An open alert on the campaign comes before more money.

## Answer

Say yes or no for each campaign with the figures behind it. On a yes, suggest a small step up and a date to look again. This plugin cannot change a budget, so the person makes the change in Admiral or in the ad platform.

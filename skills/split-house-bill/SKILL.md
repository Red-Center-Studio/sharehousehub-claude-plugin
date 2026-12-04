---
name: split-house-bill
description: Splits weekly rent and shared bills between housemates, equally or by room weight, using SharehouseHub. Needs no account. Use when housemates ask who pays what for rent, power, gas, water or internet.
---

# Split Rent and Bills

Use `split_house_costs`. It needs no account.

## Workflow

1. Ask for the total weekly rent, the weekly amount of shared bills and the housemates. For a quarterly or monthly bill, convert it to a weekly figure first and show the sum.
2. Ask whether to split the rent equally or by room weight (for example a bigger room or an ensuite counts for more).
3. Call `split_house_costs` and show each person's share, then offer a short message to copy into the house chat.
4. The tool does not split a bill by the days each person was home. Say so if asked, rather than presenting an equal split as a usage split.

Members who use Sharehouse Manager can read the house's recorded bills with `get_house_bills`.

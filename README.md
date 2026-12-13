---
license: cc-by-4.0
pretty_name: AwardSecrets points transfer partners and bonuses
language:
- en
tags:
- travel
- loyalty-programs
- credit-card-points
- airline-miles
- transfer-partners
size_categories:
- n<1K
configs:
- config_name: transfers
  data_files: transfers.csv
- config_name: bonuses
  data_files: bonuses.csv
---

# AwardSecrets points transfer partners and bonuses

Which airline loyalty programmes each credit-card, bank and hotel points currency transfers to: the ratio, the points
needed for 10,000 miles, transfer time, minimum, steps, fee or cap, the transfer bonus running today, and where each row
comes from. Plus every points-to-miles transfer bonus running today, with its end date.

Version 2026-12-13. 667 transfer rows from 61 points currencies to 45 airline programmes; 6 bonuses running.
Live copy, updated when the data changes (checked hourly): https://awardsecrets.com/open-data/

## Files

| File | What it is |
|---|---|
| `transfers.csv`, `transfers.json` | One row per points currency and airline programme it transfers to |
| `bonuses.csv`, `bonuses.json` | Every transfer bonus running today, ending soonest first |
| `bonuses.rss` | The same bonuses as an RSS feed |
| `currencies.json` | The points currencies (country, card) and the programmes they reach |
| `datapackage.json` | Field names, types and descriptions (Frictionless Data) |

## Where the data comes from

Each row is read from the issuer's or the programme's own page or announcement where they publish one; a row from a
published list instead (a secondary source) has `source_type` = `secondary`. Bonuses carry the page or email that
announced them. Ratios change: check the issuer's page before you transfer, and find the award seats first, since
transfers usually can't be undone. How the data is kept right: https://awardsecrets.com/data-quality.html

These are the same rows as the pages at https://awardsecrets.com/transfers/ and the answers at https://awardsecrets.com/qsearch.php. Award prices
(how many miles a flight costs in each programme) are not in these files: they come from the answer API,
https://awardsecrets.com/api.html

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/

You may copy, share and adapt the data, including commercially, if you credit AwardSecrets with a link. Suggested
credit: "Transfer data: AwardSecrets (https://awardsecrets.com/transfers/), CC BY 4.0". Programme and card names are their owners' trademarks.

Questions or corrections: info@awardsecrets.com

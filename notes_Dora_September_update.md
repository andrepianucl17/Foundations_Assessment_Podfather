# Q1 spatial pressure: September update

**Dora Huang · 2 December 2026**

I have updated my Q1 borough notes to use the 17 September 2026 Inside Airbnb listings file, matching the snapshot used for the host-concentration work. My earlier spatial notebook uses the June file, so I am keeping those June results separate rather than treating the difference as growth.

## What I counted

The September file has 91,954 listings and 51,348 host accounts. I kept listings marked `Entire home/apt` for the housing analysis. That gives 61,074 entire-home listings. For the active-listing figure, I counted a listing as active if `number_of_reviews_ltm > 0`; 33,402 listings meet that rule.

For the borough rates, I divided listing counts by dwelling stock at 31 March 2025. This is the latest official housing-stock year I have for this analysis, so the denominator year is older than the September listing snapshot. I report both the full entire-home count and the active count because they answer slightly different questions.

| Borough | Entire-home listings per 1,000 dwellings | Active entire-home listings per 1,000 dwellings |
|---|---:|---:|
| City of London | 68.85 | 40.93 |
| Westminster | 65.78 | 39.98 |
| Kensington and Chelsea | 60.08 | 34.86 |
| Camden | 39.14 | 23.96 |
| Hammersmith and Fulham | 29.29 | 17.17 |
| Islington | 30.21 | 16.25 |
| Hackney | 31.63 | 15.34 |
| London overall (weighted) | 15.84 | 8.67 |

The City of London has the highest rate, but Westminster has the largest active count: 5,338 listings. The City has 318 active listings and a much smaller housing-stock denominator. I think both the rate and the count are useful here; the rate shows relative concentration, while the count shows how many listing records are involved.

A recent review suggests some guest activity, but it does not tell us exactly how many nights the property was let. It also does not show whether someone let their own home while away. I would avoid saying these listings have all left the long-term housing market.

## 90-night estimate

For each active entire-home listing, I used this estimate:

> estimated nights = reviews in the last 12 months ÷ assumed review rate × average stay

For average stay, I used the mean of the 12 ONS monthly observations for each borough in 2025. I capped estimated nights at 365. The review rate and length of stay are assumptions, so I ran nine combinations rather than relying on one number.

| Assumed review rate | 0.8× average stay | Average stay | 1.2× average stay |
|---|---:|---:|---:|
| 30% | 13,899 | 16,160 | 17,990 |
| 50% | 8,924 | **10,972** | 12,822 |
| 70% | **5,988** | 7,869 | 9,576 |

These are listings estimated to exceed 90 nights, not confirmed homes or observed bookings. Westminster has the largest number in each scenario. Some smaller boroughs have a higher share of their active listings above 90 nights, so I would show counts and shares separately.

## Rent comparison

I compared listings estimated above 90 nights with the ONS September 2026 median rent for the same borough and bedroom category. For short-let revenue, I multiplied estimated nights by the listing's advertised nightly price, then subtracted 12 months of the matched median rent.

In the middle scenario (50% review rate and borough average stay), 10,972 listings were estimated above 90 nights. I could match 9,003 of them (82.1%) to a usable price and rent category. The median estimated gross-revenue gap across those matches is about **£11,355 per year**. The boroughs with the largest median gaps are:

| Borough | Median estimated gap | Matched listings |
|---|---:|---:|
| Westminster | £20,508 | 1,749 |
| Kensington and Chelsea | £17,366 | 951 |
| Camden | £17,081 | 777 |

This is a rough gross comparison, not profit. It does not include fees, cleaning, tax, operating costs, empty nights or differences in property quality. The ONS September rent data give a same-month borough and bedroom comparison; I will not use these snapshots to claim rent changes over time. City of London does not have a matched rent value in this dataset, so I have left its rent gap blank.

## Business rates note

The usual England test is for commercial self-catering stays of 28 nights or less, availability of at least 140 nights and actual letting of at least 70 nights in the previous 12 months, plus a plan to make the property available for at least 140 nights in the next 12 months. Our `availability_365` field and review-based night estimate are only proxies. They cannot confirm actual stays, commercial intent or tax status. There are also some special cases in the current guidance that we cannot identify from these listing fields.

## Host concentration and Q2 link

Alina's September analysis gives us the host-concentration baseline: 5,161 accounts have 2+ entire-home listings and manage 32,180 listings; 2,765 accounts have 3+ and manage 27,388. I also counted single-listing accounts with `availability_365 >= 120`:

- Across all listing types: 14,775 accounts have exactly one listing and availability of at least 120 days.
- Looking only at entire-home listings: 10,234 accounts meet that rule.

For an entire-home-only definition, adding the second group to hosts with 2+ entire homes gives 15,395 accounts. I would describe this as a broad working proxy, not a legal or definitive count of professional landlords. Availability is not the same as nights actually let.

## First Q3 count

The proposal does not define “professional landlord”, so I ran three thresholds against the September entire-home sample. These are listing records that could be in scope, not verified unique properties.

| Scenario | Host rule | Entire-home listing records | Share of entire-home listings |
|---|---|---:|---:|
| Narrow | 3+ entire homes | 27,388 | 44.8% |
| Main | 2+ entire homes | 32,180 | 52.7% |
| Broad | 2+ entire homes, plus single entire-home listings available ≥120 days | 42,414 | 69.4% |

The first borough map is ready: I joined the results to the shared boundary file using borough GSS codes. Westminster has the largest number of potentially affected listing records. The map shows counts, so I would pair it with a rate or share map in the final briefing.

![Potentially affected entire-home listings by borough](q3_affected_properties_by_borough_map.png)

## What I still need to do

- Rerun the calculations in the group’s Python Quarto document. The figures above came from my local R script; the final assessment figures need to be generated in Python code cells.
- Add a consistent year-by-year series before making a claim about which borough has grown fastest. I need to define whether “fastest-growing” means more listings, faster percentage growth or a bigger change in listings per host.
- Check that our September cleaning rules are the same across the Q1 and Q2 analyses, especially the treatment of hotels, student accommodation and listings near borough boundaries.
- Agree the Q3 “professional landlord” threshold with the group. The proposal does not specify one, so the final answer should show a range and explain what each threshold means.

## Sources

- [FSDS group assessment and data](https://jreades.github.io/fsds/assessments/group.html)
- [FSDS briefing guidance](https://jreades.github.io/fsds/assessments/content.html)
- [Inside Airbnb London listings, 17 September 2026](https://orca.casa.ucl.ac.uk/~jreades/data/20260917-London-listings.csv.gz)
- [MHCLG dwelling stock estimates, England: 31 March 2025](https://www.gov.uk/government/statistics/dwelling-stock-estimates-in-england-2025)
- [ONS average length of short-term stay data](https://www.ons.gov.uk/explore-local-statistics/api/v1/data/average-length-of-short-term-let-stay.csv?time=all)
- [ONS private rent median and quartiles, England and Wales](https://www.ons.gov.uk/peoplepopulationandcommunity/housing/datasets/privaterentpricemedianandquartilesenglandandwales)
- [GOV.UK business rates for self-catering and holiday lets](https://www.gov.uk/introduction-to-business-rates/self-catering-and-holiday-let-accommodation)
- Shabrina, Z., Arcaute, E. and Batty, M. (2022), “Airbnb and its potential impact on the London housing market.”
- Quattrone, G. et al. (2016), “Who Benefits from the ‘Sharing’ Economy of Airbnb?”

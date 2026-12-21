# Status: AET price list app

Shared between AET (Brian) and Unique Travel (Ricko). Updated by whoever changes something.

## Now

- Unique Travel: hotel list, hotel card, quick quote and the Edit profile panel are built on branch `design/hotel-list-and-card`. They wait for review as a pull request.
- AET: import of the remaining approx. 508 hotels with the rules from the pilot.

## Work split

- AET: database, import, prices, offers, rules, contracts.
- Unique Travel: the screens (hotel list, hotel card, quick quote, edit profile) and the hotel profiles (status, order, assessment, suitable for, inspection).

## Waiting on AET

1. Fill `destinations.sort_order` from `destination_sort_order.csv` (sent 20 Dec).
2. Give Unique Travel write access to the profile fields on `hotels` (status, sort_order, area, suitable_for, assessment, not_suitable_for, check_before_quote, guide_url, website, booking_url, tripadvisor_url, last_inspected_by, last_inspected_on, inspection_basis, stars_ours) and to `score` and `checked_on` in `hotel_scores`. Prices, contracts and rules stay AET only.
3. Confirm the value used for "Do not use" in `hotels.status` (the panel saves `do_not_use`).
4. 143 of the 191 filled `assessment` fields hold text imported from the price sheets (child policy, occupancy and so on, often over 1,000 characters). That text belongs in rules or room types. Once it is moved, Unique Travel writes its own short assessments.

## Done

- 20 Dec: Edit profile panel per EditProfile design; destinations are sorted by `sort_order` once it is filled.
- 17 Dec: hotel list and hotel card per design, countries front page, quick quote, only published contracts shown.

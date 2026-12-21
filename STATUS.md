# Status: AET price list app

Shared between AET (Brian) and Unique Travel (Ricko). Updated by whoever changes something.

## Now

- Preview with the new screens: https://harryboysen.github.io/aet-pricelist-app/preview/ (Brian's index.html is untouched).
- Unique Travel: hotel card follows the Hotel list design (merged 21 Dec). Countries front page redesigned (pull request).
- AET: import of the remaining approx. 508 hotels with the rules from the pilot.

## Work split

- AET: database, import, prices, offers, rules, contracts.
- Unique Travel: the screens (hotel list, hotel card, quick quote, edit profile) and the hotel profiles (status, order, assessment, suitable for, inspection).

## Waiting on AET

1. Give Unique Travel write access to the profile fields on `hotels` (status, sort_order, area, suitable_for, assessment, not_suitable_for, check_before_quote, guide_url, website, booking_url, tripadvisor_url, last_inspected_by, last_inspected_on, inspection_basis, stars_ours) and to `score` and `checked_on` in `hotel_scores`. Prices, contracts and rules stay AET only.
2. Confirm the value used for "Do not use" in `hotels.status` (the panel saves `do_not_use`).
3. 143 of the 191 filled `assessment` fields hold text imported from the price sheets (child policy, occupancy and so on, often over 1,000 characters). That text belongs in rules or room types. Once it is moved, Unique Travel writes its own short assessments.

## Done

- 21 Dec (Unique Travel): Edit profile panel and new hotel card merged into the preview.

- 20 Dec (AET): preview online, destinations.sort_order filled for all 86 destinations, Claude app installed, Ricko's password reset.

- 20 Dec: Edit profile panel per EditProfile design; destinations are sorted by `sort_order` once it is filled.
- 17 Dec: hotel list and hotel card per design, countries front page, quick quote, only published contracts shown.

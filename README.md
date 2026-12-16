ACADEMIC PROTOTYPE · Student simulation project · Not an official Government of Telangana, HMWSSB or GHMC website

Anurag University logoAU

# Smart Water Grid Monitoring · Hyderabad pilot line Telangana water supply · SCADA control room · Anurag University

🚨 112

## SCADA · Live pipeline – click a pipe to cut it

Speed Mode

1 tick = 1 hour, 24 ticks = 1 day. Meters sit at the start, at every house and at the far end. A mismatch between what leaves one meter and what reaches the next (after the house use) is a leak.

**0** Inlet today (L)

**0** Houses today (L)

**0** Far end today (L)

**0** Lost today (L)

**Day 1 · 00:00** Sim clock

## Emergency & municipal services

🚨 Emergency 112 💧 Water Board helpline 155313[🗺 Open site in Google Maps](https://www.google.com/maps/search/?api=1&query=17.385,78.4867)

Water board portal: hyderabadwater.gov.in. This prototype never places real calls or sends real reports; the crew dispatch is simulated.

## Acoustic & pressure sensors

| Segment | Sound | Pressure (bar) | Status |
| --- | --- | --- | --- |
| Start → House 1 | 27 dB ▮▮ | 3.50 | Normal |
| House 1 → House 2 | 28 dB ▮▮ | 3.42 | Normal |
| House 2 → House 3 | 28 dB ▮▮ | 3.34 | Normal |
| House 3 → House 4 | 30 dB ▮▮▮ | 3.26 | Normal |
| House 4 → House 5 | 31 dB ▮▮▮ | 3.18 | Normal |
| House 5 → End | 26 dB ▮▮ | 3.10 | Normal |

## Site map (schematic)

Real Google Maps cannot load inside this hosted page (it needs your API key and external scripts). To use it in your own copy, see the CONFIG block at the top of the script, then replace the schematic with a google.maps.Map and put one marker per house using the lat/lng values.

## Settings – edit anything, it applies instantly

Supply (L/hr) Tolerance (%) Leak size (L/hr) Site name

## Houses between start and end

| House | Use (L/hr) | Daily limit (L) | Today (L) |
| --- | --- | --- | --- |
|  |  |  | 0 |
|  |  |  | 0 |
|  |  |  | 0 |
|  |  |  | 0 |
|  |  |  | 0 |

Set a house use above its limit divided by 24 to trigger a high-consumption fault.

## Daily readings

| Day | Inlet L | Houses L | Far end L | Loss L | Status |
| --- | --- | --- | --- | --- | --- |
| Finish a day to see readings here. |  |  |  |  |  |

## Alerts

| WORK ORDER | Repair crew dispatched (simulated) to site inspection. Ref WO-17491 | Day 1 00:00 |
| --- | --- | --- |
| WORK ORDER | Repair crew dispatched (simulated) to site inspection. Ref WO-16186 | Day 1 00:00 |

# GDO Internal News Report — 2026-11-30

*Source: Global Dengue Observatory (accessed 2026-11-30).*

Snapshot folder: `snapshots/2026_11_23` (reused — **unchanged since 2026-11-23**).
Step 0.5's date rule computed this week's `target_render_date` as 2026-11-18
— the most recent of {2026-11-04, 2026-11-18, 2026-10-18} strictly before
today — which is identical to the `target_render_date` already recorded in
the most recent manifest (`snapshots/2026_11_23/manifest.json`). No new
render has happened on the public site since the last pull, so this is a
genuine **news-only week**: Step 1 (fetch/diff) was skipped entirely, and
the active snapshot for this run is the unchanged `snapshots/2026_11_23/`
folder. Upstream data vintage: `Output/2026_11_04` from
`DENV_global_observatory`, commit `1d039b61e627d5ffacb39b390774056bce303acb`.
85 countries/territories tracked.

---

## 1. This week's snapshot

The underlying nowcast data hasn't moved since last week's report, so the
severity picture below is identical to 2026-11-23. Across the 85 tracked
countries, the current-season severity picture splits:

| Current-season severity | Countries |
|---|---|
| Extremely High | 5 |
| High | 10 |
| Normal | 27 |
| Low | 30 |
| Extremely Low | 7 |
| Unknown | 6 |

(Cumulative-season severity, a slightly different cut, runs 10 Extremely
High / 13 High / 28 Normal / 23 Low / 5 Extremely Low / 6 Unknown.)

The five countries at **Extremely High** on the current-season read are
Cuba and Kenya (both 100th percentile), Cambodia (99.9th), Sudan (95.9th)
and Peru (95.7th) — all tagged "running well above" on the monthly ratio.
The ten at **High** range from Maldives (94.3rd) and Mauritania (91.7th)
down to Afghanistan (76.1st); see §2 for Afghanistan specifically. Regional
coverage remains Caribbean-heavy (21 countries) and Pacific Islands (15),
with South America (13), Sub-Saharan Africa (10), East & Southeast Asia
(9), North & Central America (8) and South Asia (8) also represented;
Europe/Middle East/North Africa has only Sudan in this tracked set.

---

## 2. News — targeted (countries flagged by the active snapshot's data)

`movers.csv` for the active snapshot still has its 10 category-C,
zero-delta rows (an artefact of the 2026-11-23 pull falling back to
identical upstream data — see that week's report). Per Step 3 we ran a
fresh targeted search against the same 10-country list this week: Aruba,
Afghanistan, Argentina, Antigua and Barbuda, Australia, Burkina Faso,
Bangladesh, Bahamas, Saint Barthélemy and Belize.

### Aruba
GDO: Low cumulative severity (6.3rd percentile, "Below average"); Extremely
Low current-season band (3.8th percentile, "Rare good event"). Monthly
ratio 0.029 — running well below baseline (1 observed case against an
expected ~34). Estimated season total: 14.
*Caveat: latest observed month is August 2026 — roughly a 4-month gap, well
outside GDO's 1–2 month nowcast sweet spot. The small baseline (~34
cases/month) also makes this ratio sensitive to single-case noise.*
News context: unchanged from last week — no Aruba-specific November 2026
reporting surfaced. Aruba's Department of Public Health (DVG) has undated
notices on file both denying an outbreak and separately flagging a "slight
increase in suspected cases"; neither can be dated to this month. A PAHO
update dated 20 October 2026 notes a Caribbean-subregion upward trend in
dengue without naming Aruba specifically.
Sources: [Government of Aruba — Aruba has no dengue outbreak](https://www.gobierno.aw/en/aruba-has-no-dengue-outbreak); [Government of Aruba — Increase in suspected dengue cases in Aruba](https://gobierno.aw/en/increase-in-suspected-dengue-cases-in-aruba); [PAHO — epidemiological update, 20 October 2026](https://www.paho.org/sites/default/files/2026/10/2026-20-october-phe-dengue-chkvfinalen.pdf).

### Afghanistan
GDO: High cumulative severity (82.4th percentile, "Above average"); High
current-season band (76.1st percentile, same interpretation). Monthly ratio
1.02 — tracking near baseline (272 observed cases against an expected
~265). Estimated season total: 6,758.
*Caveat: latest observed month is August 2026 (~4-month gap) — outside the
nowcast sweet spot.*
News context: still no Afghanistan-specific dengue reporting dated to
November 2026 in this pass. The most recent WHO/EMRO situation reports
found (January and April 2026) describe declines from the 2025 season, with
no dengue-associated deaths reported since January 2026. The
widely-circulating "significant rise" and 1,000+ case figures are from
November–December **2025**, not this season — a genuine information gap
persists, not a confirmed quiet season, since GDO's own read here is
itself ~4 months stale.
Sources: [WHO EMRO — Afghanistan emergency situation report, January 2026](https://www.emro.who.int/images/stories/afghanistan/emergency-situation-report-60-January-2026.pdf); [WHO EMRO — Afghanistan emergency situation report, April 2026](https://www.emro.who.int/images/stories/afghanistan/emergency-situation-report-63-April-2026.pdf).

### Argentina
GDO: Low cumulative severity (20.1st percentile, "Below average"); Normal
current-season band (25.2nd percentile, "Average"). Monthly ratio 0.0081 —
running well below baseline (1 observed case against an expected ~123).
Estimated season total: 128.
*Caveat: latest observed month is September 2026 (~3-month gap). A single
observed case against a ~123 expected makes this one of the more fragile
ratios in this week's list — read "well below" cautiously.*
News context: no fresher signal than last week's report surfaced. The
national health ministry's 14 November statement (broad-based weekly rise,
five new deaths, no national total given) and the 16 November regional note
putting Americas-wide new cases 56% below the same point in 2025 remain the
most recent items found. Taken together, a real within-country uptick was
underway in mid-November even as GDO's September-dated snapshot still shows
a very quiet season — the gap between the two readings is the story, not
new data this week.
Sources: [Sitio Andino — se registran cinco nuevas muertes por dengue en el país](https://www.sitioandino.com.ar/sociedad/se-registran-cinco-nuevas-muertes-el-pais-dengue-n5672907); [Intramed — nuevos casos de dengue en las Américas bajaron un 56% respecto de 2025](https://www.intramed.net/content/nuevos-casos-de-dengue-en-las-americas-bajaron-un-56-respecto-de-2025-pero-hay-mucho-por-hacer).

### Antigua and Barbuda
GDO: Normal cumulative severity (28.4th percentile, "Average"); Low
current-season band (15.5th percentile, "Below average"). Monthly ratio 0 —
running well below baseline (0 observed cases against an expected ~10).
Estimated season total: 30.
*Caveat: latest observed month is July 2026 — roughly a 5-month gap, one of
the stalest reads in this week's list.*
News context: still nothing more recent than the January 2026 Cabinet
statement denying an outbreak (lab-confirmed cases down from 106 in 2023 to
11 in 2025, zero confirmed so far in 2026 as of that statement). October
2026 PAHO updates note a general Caribbean-subregion rise without an
Antigua-specific figure, so we still can't say whether that regional trend
has reached the island.
Sources: [Antigua.news — No Dengue Outbreak in Antigua and Barbuda, Health Minister Assures Cabinet and Public](https://antigua.news/2026/01/16/no-dengue-outbreak-in-antigua-and-barbuda-health-minister-assures-cabinet-and-public); [PAHO — epidemiological update, 20 October 2026](https://www.paho.org/sites/default/files/2026/10/2026-20-october-phe-dengue-chkvfinalen.pdf).

### Australia
GDO: Normal cumulative severity (45.4th percentile, "Average");
`current_season_severity` is "Unknown" (21.9th percentile, "Cannot
determine" — quoted verbatim, not resolved here). Monthly ratio 0.476 —
running well below baseline (34 observed cases against an expected ~71).
Estimated season total: 1,216.
*Caveat: latest observed month is September 2026 (~3-month gap).*
News context: the one fresh item this week is a vaccine-policy update, not
a case count. ATAGI (Australia's immunisation advisory body) issued updated
clinical guidance on Qdenga in November 2026, describing it as the only
dengue vaccine available in the country. No current outbreak was reported
in this pass; dengue remains non-endemic in mainland Australia (a
peer-reviewed 2012–2022 analysis found 94.2% of Australian cases were
travel-imported), and WHO's Western Pacific bulletin continues to note only
past outbreaks in parts of northern/central Queensland.
Sources: [Australian Government Department of Health — ATAGI statement on the clinical use of the dengue vaccine Qdenga for Australians](https://www.health.gov.au/sites/default/files/2026-11/atagi-statement-on-the-clinical-use-of-the-dengue-vaccine-qdenga-for-australians_0.pdf); [Insurance Business Magazine — Dengue risk is rising in Australia, but travel is still where most cases start](https://www.insurancebusinessmag.com/au/news/travel/dengue-risk-is-rising-in-australia-but-travel-is-still-where-most-cases-start-593345.aspx).

### Burkina Faso
GDO: `severity` (cumulative) is "Unknown" (percentile not available);
Normal current-season band (64.8th percentile, "Average"). Monthly ratio
0.432 — running well below baseline (1,195 observed cases against an
expected ~2,768). Estimated season total: 91,990.
*Caveat: latest observed month is August 2026 (~4-month gap). The
cumulative-severity field being "Unknown" means the percentile model lacked
sufficient data for that cut — treat the current-season figure as the only
usable GDO read for Burkina Faso this week.*
News context: the 2 November report naming Burkina Faso (with Chad,
Senegal and the Central African Republic) as facing a WHO-surveillance-
flagged dengue "flare-up" is now over three weeks old, and no fresher
Burkina Faso-specific figure surfaced this pass. No case or death counts
were given in the original report either. This remains a real external
signal GDO's own ~4-month-old read can't yet confirm or quantify.
Source: [tchadinfos — dengue: quatre pays africains confrontés à des flambées épidémiques](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/).

### Bangladesh
GDO: High cumulative severity (90.3rd percentile, "Above average"); High
current-season band (85.0th percentile, same interpretation). Monthly ratio
4.53 — running well above baseline (43,774 observed cases against an
expected ~9,672). Estimated season total: 127,875.
*Caveat: latest observed month is September 2026 (~3-month gap) — not
within the tightest nowcast window, but the large baseline here means the
ratio isn't a small-denominator artefact.*
News context: still the best-corroborated read on this week's list, and
the toll keeps climbing. As of 19 November, the 2026 death toll had reached
510 (two more deaths in the preceding 24 hours), with 164,107 cumulative
hospital admissions and 502 deaths recorded from 1 January to 16 November,
and roughly 1,615 hospitalisations in a single 24-hour period around that
date. October was reportedly the deadliest month of the year (173 deaths),
and health experts quoted in early-November coverage didn't expect
significant easing before December — no indication that has changed since.
*Caveat: one Xinhua-sourced figure circulating this period (301,225 cases,
1,549 deaths) conflicts sharply with the roughly 164,000-case, ~500-death
figures above and looks mislabelled or drawn from a different period —
treated as unreliable, not used.*
Sources: [bdnews24 — dengue deaths and cases update, 4 November 2026](https://bdnews24.com/health/fr19qmjm3b); [Jagonews24 — dengue update, 16 November 2026](https://www.jagonews24.com/en/national/news/98394); [Jagonews24 — dengue update, 19 November 2026](https://www.jagonews24.com/en/national/news/98540); [Bernama — dengue deaths cross 500 in Bangladesh as 3 more die](https://www.bernama.com/en/world/news.php?id=2635329).

### Bahamas
GDO: Normal cumulative severity (31.9th percentile, "Average"); Low
current-season band (10.4th percentile, "Below average"). Monthly ratio 0 —
running well below baseline (0 observed cases against an expected ~70).
Estimated season total: 15.
*Caveat: latest observed month is May 2026 — roughly a 7-month gap, one of
the stalest reads this week; treat "well below" as largely historical.*
News context: no 2026 Bahamas-specific case count surfaced again this week.
The clearest documented figures remain from the 2023 outbreak (a child's
death, 168 confirmed cases, mostly in New Providence). This remains
effectively a blind spot given both GDO's own gap and the lack of fresh
country reporting.
Sources: [Jamaica Observer — child dies from dengue amid outbreak in the Bahamas (2023)](https://www.jamaicaobserver.com/latest-news/child-dies-from-dengue-amid-outbreak-in-the-bahamas); [ECDC — Dengue worldwide overview](https://www.ecdc.europa.eu/en/all-topics-z/dengue/surveillance-and-disease-data/dengue-worldwide-overview).

### Saint Barthélemy
GDO: Low cumulative severity (9.6th percentile, "Below average");
Extremely Low current-season band (2.2nd percentile, "Rare good event").
Monthly ratio 0 — running well below baseline (0 observed cases against an
expected ~31). Estimated season total: 0.
*Caveat: latest observed month is May 2026 (~7-month gap) — one of the
stalest reads this week.*
News context: the one country this week where fresh reporting continues to
corroborate GDO's "quiet" read directly. Santé publique France's regional
Antilles bulletin (30 October 2026, the most recent found) still describes
the situation on Saint-Martin and Saint-Barthélemy as calm for several
months, with the only confirmed case in that bulletin on Saint-Martin, not
Saint-Barthélemy.
Sources: [Santé publique France — bulletin régional dengue Antilles, 30 octobre 2026](https://www.santepubliquefrance.fr/en/regions-and-territories/west-indies/regional-bulletin/dengue-caribbean-bulletin-dated-october-30-2026); [Santé publique France — bulletin régional dengue Antilles, 10 septembre 2026](https://www.santepubliquefrance.fr/sites/default/files/2026-09/bullreg_dengue_antilles_20260910.pdf).

### Belize
GDO: Low cumulative severity (6.4th percentile, "Below average"); Normal
current-season band (32.9th percentile, "Average"). Monthly ratio 0.078 —
running well below baseline (11 observed cases against an expected ~142).
Estimated season total: 631.
*Caveat: latest observed month is April 2026 — roughly an 8-month gap, the
stalest read in this week's entire list; treat "well below" as largely out
of date.*
News context: no fresher Belize-specific figure surfaced than last week's
mid-2026 count (865 confirmed cases, concentrated in Orange Walk, Cayo and
Toledo districts). PAHO's region-wide situation report for epidemiological
week 42 (13 November 2026) puts the Americas total at 1,914,591 suspected
cases but doesn't break out Belize. The gap between GDO's ~8-month-old read
and anything currently verifiable for Belize remains open.
Sources: [Belize Live News — dengue cases update](https://belizelivenews.com/?p=1822); [PAHO — dengue situation report, epidemiological week 42](https://www.paho.org/en/documents/dengue-epidemiological-situation-region-americas-epidemiological-week-08-2025).

---

## 3. News — general scan

Independent broad scan, capped at 5 items, explicitly including
non-endemic/no-GDO-data geographies.

- **Malaysia (Johor)** — cases up roughly 159% and deaths risen to 18 this
  year, with outbreak localities up to 1,489 (from 532 in the corresponding
  period last year), per mid-November reporting. GDO already has Malaysia
  at High cumulative severity (82.6th percentile) with a monthly ratio of
  3.30 — "running well above" baseline — so this corroborates an existing
  GDO signal even though Malaysia isn't in this week's (non-functional)
  movers list.
  [Source](https://www.nst.com.my/amp/news/regional/2026/11/1579163/johor-dengue-cases-surge-159pct-deaths-rise-18).
- **West Africa (regional, partly non-GDO-tracked)** — the 2 November
  WHO-surveillance-sourced flare-up report naming Burkina Faso, Chad,
  Senegal and the Central African Republic is still the most recent
  regional item found; Chad and the Central African Republic aren't in
  GDO's 85-country tracked set.
  [Source](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/).
- **Americas (PAHO, regional)** — PAHO's epidemiological week 40 situation
  report lists 1,845,488 suspected and 576,964 lab-confirmed dengue cases
  for weeks 1–40 of 2026, with 3,834 severe cases and 614 deaths through
  week 39 (case-fatality rate 0.034%) — a large, continuing multi-country
  season across the Americas, not attributable to any single tracked
  country.
  [Source](https://www.paho.org/en/documents/epidemiological-update-dengue-and-chikungunya-americas-region-20-october-2026).
- **United States (Hawaii, non-endemic)** — Hawaii's Department of Health
  confirmed an 11th travel-related dengue case on 5 November; no local
  transmission reported.
  [Source](https://www.hawaiinewsnow.com/2026/11/05/dept-health-confirms-11th-travel-related-dengue-case-hawaii/).
- **Europe (imported and limited local transmission, non-endemic)** — ECDC
  reporting shows the wave of cases imported from travel to the Maldives
  (over 107 since 2025) has been declining since spring 2026, while Italy
  and France have each reported a small number of locally-acquired cases
  this year; onward spread risk in mainland Europe after an imported case
  is still considered low.
  [Source](https://www.mesvaccins.net/web/news/23998-plusieurs-pays-europeens-signalent-une-augmentation-du-nombre-de-cas-de-dengue-importes-lies-a-des-voyages-aux-maldives).

---

## 4. Trend since last update

- **Genuine news-only week.** Step 0.5's `target_render_date` (2026-11-18)
  matches the value already recorded in `snapshots/2026_11_23/manifest.json`
  — no new public-site render since the last pull, so Step 1 was skipped
  entirely (not attempted, not a fallback).
- **No GDO data movement at all.** `latest_status.csv` and `movers.csv` are
  byte-for-byte the same inputs as the 2026-11-23 report. Zero severity-band
  crossings, zero monthly-ratio-descriptor crossings, zero genuine
  category A/B moves.
- **Targeted-country news updates, no GDO-data updates.** Of this week's 10
  targeted countries, only Bangladesh (toll still climbing) and Australia
  (new ATAGI Qdenga guidance) had materially fresh news since last week's
  report; the other eight are unchanged or still blind spots.
- **Next render expected 2026-12-04** (this month's 4th).

---

## 5. Social-media candidate flags

Ranked short-list. With GDO's own data unchanged this week (§4), these lean
entirely on news corroboration rather than any data movement.

1. **Bangladesh** — High band on both cumulative (90.3rd) and current-season
   (85.0th) percentiles, "running well above" baseline, and still the
   best-corroborated story: 2026 death toll at 510 as of 19 November, with
   no easing expected before December. *Caveat: GDO's own read is ~3 months
   stale (observed September); the November figures come from press
   reporting, not the GDO file itself.*
2. **Malaysia (Johor)** — already High on cumulative severity (82.6th
   percentile) with a 3.30 monthly ratio ("running well above"), now
   corroborated by a 159% case rise and 18 deaths in Johor state this
   season. *Caveat: Malaysia's current-season band is still Normal (63.5th
   percentile) — the cumulative/monthly reads and the news point the same
   direction, but the current-season classification is milder.*
3. **Burkina Faso / West Africa flare-up** — a WHO-surveillance-sourced
   regional flare-up (Burkina Faso, Chad, Senegal, Central African
   Republic), first reported 2 November and still the most recent item on
   it. *Caveat: GDO's own Burkina Faso current-season read is only Normal
   (64.8th percentile) and ~4 months stale, with the cumulative-severity
   field "Unknown" this pull — frame as a fresh external alert GDO hasn't
   caught up to, not a GDO-confirmed severity story.*
4. **Argentina** — a national health-ministry report of a broad-based
   weekly case rise and five new deaths (14 November), still the most
   recent country-specific figure available. *Caveat: GDO's own cumulative
   (20.1st percentile) and current-season (25.2nd percentile) reads are
   both mild and ~3 months old — the news is well ahead of GDO's own
   picture; frame as an emerging signal, not a confirmed severity story.*

---

## 6. Scientific literature findings

Light pass, dengue forecasting/surveillance/vaccine-policy methods:

- Singapore's National Environment Agency and research partners described
  a forecasting model that pairs climate variables with circulating dengue
  serotypes (as a proxy for population immunity), predicting outbreaks up
  to two months ahead; predicted risk peaked under El Niño conditions.
  [Source](https://www.biospectrumasia.com/article/pdf/27364).
- OUCRU and Oxford researchers have developed DART, a machine-learning tool
  giving district-level dengue forecasts up to 12 weeks ahead in Vietnam; a
  related E-Dengue platform (one-to-three-month forecasts) is being rolled
  out in Mekong Delta districts with a randomised controlled trial planned.
  [Source](https://www.tropicalmedicine.ox.ac.uk/news/oucru-scientists-are-using-machine-learning-to-forecast-the-next-dengue-outbreak).
- Australia's ATAGI issued updated clinical guidance on Qdenga (TAK-003) in
  November 2026, confirming it remains the only dengue vaccine available in
  the country — relevant to the Australia item in §2. This sits alongside
  the broader 2026 vaccine-policy picture carried in last week's report:
  Brazil's Butantan-DV suspended since June 2026 pending a safety review,
  India's July 2026 Qdenga authorisation (ages 4–60), and Sanofi's planned
  Q3 2026 discontinuation of Dengvaxia.
  [Source](https://www.health.gov.au/sites/default/files/2026-11/atagi-statement-on-the-clinical-use-of-the-dengue-vaccine-qdenga-for-australians_0.pdf).

---

## 7. Appendix

### 7.1 Full movers table (`snapshots/2026_11_23/movers.csv`, reused unchanged)

All 10 rows are category C with zero delta — an artefact of the
2026-11-23 pull's fallback fetch returning identical upstream data to the
prior pull (see that week's report, §0/§4). No new diff was computed this
week since Step 1 was skipped entirely.

| iso3 | country | region | category | field | prior value | current value | delta |
|---|---|---|---|---|---|---|---|
| ABW | Aruba | Caribbean | C | current_season_percentile | 3.8 | 3.8 | 0 |
| AFG | Afghanistan | South Asia | C | current_season_percentile | 76.1 | 76.1 | 0 |
| ARG | Argentina | South America | C | current_season_percentile | 25.2 | 25.2 | 0 |
| ATG | Antigua And Barbuda | Caribbean | C | current_season_percentile | 15.5 | 15.5 | 0 |
| AUS | Australia | Pacific Islands | C | current_season_percentile | 21.9 | 21.9 | 0 |
| BFA | Burkina Faso | Sub-Saharan Africa | C | current_season_percentile | 64.8 | 64.8 | 0 |
| BGD | Bangladesh | South Asia | C | current_season_percentile | 85 | 85 | 0 |
| BHS | Bahamas | Caribbean | C | current_season_percentile | 10.4 | 10.4 | 0 |
| BLM | Saint Barthelemy | Caribbean | C | current_season_percentile | 2.2 | 2.2 | 0 |
| BLZ | Belize | North & Central America | C | current_season_percentile | 32.9 | 32.9 | 0 |

### 7.2 Consolidated citation list

**Targeted news (§2):**
- [Government of Aruba — Aruba has no dengue outbreak](https://www.gobierno.aw/en/aruba-has-no-dengue-outbreak)
- [Government of Aruba — Increase in suspected dengue cases in Aruba](https://gobierno.aw/en/increase-in-suspected-dengue-cases-in-aruba)
- [PAHO — epidemiological update, 20 October 2026](https://www.paho.org/sites/default/files/2026/10/2026-20-october-phe-dengue-chkvfinalen.pdf)
- [WHO EMRO — Afghanistan emergency situation report, January 2026](https://www.emro.who.int/images/stories/afghanistan/emergency-situation-report-60-January-2026.pdf)
- [WHO EMRO — Afghanistan emergency situation report, April 2026](https://www.emro.who.int/images/stories/afghanistan/emergency-situation-report-63-April-2026.pdf)
- [Sitio Andino — se registran cinco nuevas muertes por dengue en el país](https://www.sitioandino.com.ar/sociedad/se-registran-cinco-nuevas-muertes-el-pais-dengue-n5672907)
- [Intramed — nuevos casos de dengue en las Américas bajaron un 56% respecto de 2025](https://www.intramed.net/content/nuevos-casos-de-dengue-en-las-americas-bajaron-un-56-respecto-de-2025-pero-hay-mucho-por-hacer)
- [Antigua.news — No Dengue Outbreak in Antigua and Barbuda, Health Minister Assures Cabinet and Public](https://antigua.news/2026/01/16/no-dengue-outbreak-in-antigua-and-barbuda-health-minister-assures-cabinet-and-public)
- [Australian Government Department of Health — ATAGI statement on the clinical use of the dengue vaccine Qdenga for Australians](https://www.health.gov.au/sites/default/files/2026-11/atagi-statement-on-the-clinical-use-of-the-dengue-vaccine-qdenga-for-australians_0.pdf)
- [Insurance Business Magazine — Dengue risk is rising in Australia, but travel is still where most cases start](https://www.insurancebusinessmag.com/au/news/travel/dengue-risk-is-rising-in-australia-but-travel-is-still-where-most-cases-start-593345.aspx)
- [tchadinfos — dengue: quatre pays africains confrontés à des flambées épidémiques](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/)
- [bdnews24 — dengue deaths and cases update, 4 November 2026](https://bdnews24.com/health/fr19qmjm3b)
- [Jagonews24 — dengue update, 16 November 2026](https://www.jagonews24.com/en/national/news/98394)
- [Jagonews24 — dengue update, 19 November 2026](https://www.jagonews24.com/en/national/news/98540)
- [Bernama — dengue deaths cross 500 in Bangladesh as 3 more die](https://www.bernama.com/en/world/news.php?id=2635329)
- [Jamaica Observer — child dies from dengue amid outbreak in the Bahamas (2023)](https://www.jamaicaobserver.com/latest-news/child-dies-from-dengue-amid-outbreak-in-the-bahamas)
- [ECDC — Dengue worldwide overview](https://www.ecdc.europa.eu/en/all-topics-z/dengue/surveillance-and-disease-data/dengue-worldwide-overview)
- [Santé publique France — bulletin régional dengue Antilles, 30 octobre 2026](https://www.santepubliquefrance.fr/en/regions-and-territories/west-indies/regional-bulletin/dengue-caribbean-bulletin-dated-october-30-2026)
- [Santé publique France — bulletin régional dengue Antilles, 10 septembre 2026](https://www.santepubliquefrance.fr/sites/default/files/2026-09/bullreg_dengue_antilles_20260910.pdf)
- [Belize Live News — dengue cases update](https://belizelivenews.com/?p=1822)
- [PAHO — dengue situation report, epidemiological week 42](https://www.paho.org/en/documents/dengue-epidemiological-situation-region-americas-epidemiological-week-08-2025)

**General scan (§3):**
- [New Straits Times — Johor dengue cases surge 159pct, deaths rise to 18](https://www.nst.com.my/amp/news/regional/2026/11/1579163/johor-dengue-cases-surge-159pct-deaths-rise-18)
- [tchadinfos — dengue: quatre pays africains confrontés à des flambées épidémiques](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/)
- [PAHO — epidemiological update, dengue and chikungunya in the Americas, 20 October 2026](https://www.paho.org/en/documents/epidemiological-update-dengue-and-chikungunya-americas-region-20-october-2026)
- [Hawaii News Now — Dept. of Health confirms 11th travel-related dengue case in Hawaii](https://www.hawaiinewsnow.com/2026/11/05/dept-health-confirms-11th-travel-related-dengue-case-hawaii/)
- [Mesvaccins.net — plusieurs pays européens signalent une augmentation du nombre de cas de dengue importés, liés à des voyages aux Maldives](https://www.mesvaccins.net/web/news/23998-plusieurs-pays-europeens-signalent-une-augmentation-du-nombre-de-cas-de-dengue-importes-lies-a-des-voyages-aux-maldives)

**Scientific literature (§6):**
- [BioSpectrum Asia — Singapore NEA dengue forecasting model](https://www.biospectrumasia.com/article/pdf/27364)
- [University of Oxford / OUCRU — scientists using machine learning to forecast the next dengue outbreak](https://www.tropicalmedicine.ox.ac.uk/news/oucru-scientists-are-using-machine-learning-to-forecast-the-next-dengue-outbreak)
- [Australian Government Department of Health — ATAGI statement on the clinical use of the dengue vaccine Qdenga for Australians](https://www.health.gov.au/sites/default/files/2026-11/atagi-statement-on-the-clinical-use-of-the-dengue-vaccine-qdenga-for-australians_0.pdf)

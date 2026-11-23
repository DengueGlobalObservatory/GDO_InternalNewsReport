# GDO Internal News Report — 2026-11-23

*Source: Global Dengue Observatory (accessed 2026-11-23).*

Snapshot folder: `snapshots/2026_11_23`. This was flagged a **pull week** by
the Step 0.5 date rule — the target render date advanced to 2026-11-18 since
the last pull's recorded 2026-11-04 — so the pipeline ran a fresh fetch.
However, `Output/2026_11_18` isn't yet published in `DENV_global_observatory`
(fallback flag set), and the fetch fell back to the nearest earlier folder,
`Output/2026_11_04` — the **same folder and the same commit** underlying the
2026-11-09 and 2026-11-16 reports. Net effect: no new GDO data actually
entered this week's snapshot, even though the date rule called it a pull
week. Upstream data vintage: `Output/2026_11_04` from
`DENV_global_observatory`, commit `1d039b61e627d5ffacb39b390774056bce303acb`.
85 countries/territories tracked.

---

## 1. This week's snapshot

Because the underlying nowcast data hasn't advanced (same upstream commit as
the last two reports), the severity picture below is identical to
2026-11-09/2026-11-16. Across the 85 tracked countries, the current-season
severity picture splits:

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

The five countries sitting at **Extremely High** on the current-season read
are Cuba and Kenya (both 100th percentile), Cambodia (99.9th), Sudan (95.9th)
and Peru (95.7th). One oddity worth flagging rather than smoothing over:
Timor-Leste sits at the 97.4th current-season percentile but its
`current_season_severity` field reads "Unknown" rather than "Extremely
High" — quoted verbatim from `latest_status.csv`, not resolved here, since
we don't re-derive GDO's classifications.

Regionally, the tracked set remains heavily Caribbean (21 countries) and
Pacific Islands (15), with South America (13), Sub-Saharan Africa (10), East
& Southeast Asia (9), North & Central America (8) and South Asia (8) also
represented; Europe/Middle East/North Africa has just one tracked country
(Sudan) in this dataset.

---

## 2. News — targeted (countries flagged by the active snapshot's data move)

This week's `movers.csv` has 10 rows, all category C (biggest
current-season-percentile movers), all with **delta = 0**. That's a direct
consequence of §0 above: since the fetch fell back to the identical upstream
commit as the prior pull, nothing in `latest_status.csv` actually changed,
so every country tied at zero movement and the diff script's tie-break
(alphabetical by iso3) picked the first 10: Aruba, Afghanistan, Argentina,
Antigua and Barbuda, Australia, Burkina Faso, Bangladesh, Bahamas, Saint
Barthélemy and Belize. *Flagging clearly: this is not a real "top 10
movers" list this week — it's an artefact of the zero-delta tie-break.*
Per Step 3 of the routine we still ran a fresh targeted search against this
list; findings below.

### Aruba
GDO: Low cumulative severity (6.3rd percentile, "Below average"); Extremely
Low current-season band (3.8th percentile, "Rare good event"). Monthly
ratio 0.029 — running well below baseline (1 observed case against an
expected ~34). Estimated season total: 14.
*Caveat: latest observed month is August 2026 — a ~3.7-month gap, well
outside GDO's 1–2 month nowcast sweet spot. The baseline here (~34
cases/month) is also small, so the ratio is sensitive to single-case noise.*
News context: Aruba's Department of Public Health (DVG) has undated notices
on file stating there is currently no dengue outbreak on the island (dengue
is treated as endemic with sporadic year-round cases), alongside a separate,
also-undated notice of a "slight increase in suspected cases." Neither can
be pinned to November 2026. A PAHO update dated 20 October 2026 notes an
upward trend in dengue across parts of the Caribbean subregion in the last
quarter of 2026 but doesn't name Aruba specifically. No Aruba-specific
November figure surfaced.
Sources: [Government of Aruba — Aruba has no dengue outbreak](https://www.gobierno.aw/en/aruba-has-no-dengue-outbreak); [Government of Aruba — Increase in suspected dengue cases in Aruba](https://gobierno.aw/en/increase-in-suspected-dengue-cases-in-aruba); [PAHO — epidemiological update, 20 October 2026](https://www.paho.org/sites/default/files/2026/10/2026-20-october-phe-dengue-chkvfinalen.pdf).

### Afghanistan
GDO: High cumulative severity (82.4th percentile, "Above average"); High
current-season band (76.1th percentile, same interpretation). Monthly ratio
1.02 — tracking near baseline (272 observed cases against an expected
~265). Estimated season total: 6,758.
*Caveat: latest observed month is August 2026 (~3.7-month gap) — outside the
nowcast sweet spot.*
News context: no Afghanistan-specific dengue reporting dated to November
2026 surfaced in this pass. The only 2026 WHO/EMRO updates found (January
and April) describe declines from the 2025 season — dengue, malaria and
ARI-Pneumonia down 33.5–62.4% in January versus December, and no
dengue-associated deaths reported since January 2026. The widely-reported
"significant rise" and 1,000+ case figures in the search results are from
November–December **2025**, not this season, and are not evidence of a
current surge. This is a genuine information gap, not a quiet season
confirmed — GDO's own read here is itself ~3.7 months stale.
Sources: [WHO EMRO — Afghanistan emergency situation report, January 2026](https://www.emro.who.int/images/stories/afghanistan/emergency-situation-report-60-January-2026.pdf); [WHO EMRO — Afghanistan emergency situation report, April 2026](https://www.emro.who.int/images/stories/afghanistan/emergency-situation-report-63-April-2026.pdf).

### Argentina
GDO: Low cumulative severity (20.1st percentile, "Below average"); Normal
current-season band (25.2nd percentile, "Average"). Monthly ratio 0.0081 —
running well below baseline (1 observed case against an expected ~123).
Estimated season total: 128.
*Caveat: latest observed month is September 2026 (~2.7-month gap). The
single observed case against a ~123 expected makes this one of the more
fragile ratios in this week's list — read the "well below" tag cautiously.*
News context: this is the one country in this week's list with a genuinely
fresh signal that runs ahead of GDO's own stale read. Argentina's national
health ministry reported on 14 November that the rise in dengue cases over
the preceding week held across almost the whole country, with five new
deaths recorded (no national total given in the available excerpt). A
regional note published two days later put the Americas-wide new-case count
56% below the same point in 2025, without breaking out Argentina. Taken
together: a real within-country uptick is underway as of mid-November, even
though GDO's September-dated snapshot still shows a very quiet season — a
reminder that this list's "well below" tags describe a two-month-old
snapshot, not this week.
Sources: [Sitio Andino — se registran cinco nuevas muertes por dengue en el país](https://www.sitioandino.com.ar/sociedad/se-registran-cinco-nuevas-muertes-el-pais-dengue-n5672907); [Intramed — nuevos casos de dengue en las Américas bajaron un 56% respecto de 2025](https://www.intramed.net/content/nuevos-casos-de-dengue-en-las-americas-bajaron-un-56-respecto-de-2025-pero-hay-mucho-por-hacer).

### Antigua and Barbuda
GDO: Normal cumulative severity (28.4th percentile, "Average"); Low
current-season band (15.5th percentile, "Below average"). Monthly ratio 0 —
running well below baseline (0 observed cases against an expected ~10).
Estimated season total: 30.
*Caveat: latest observed month is July 2026 — a ~4.8-month gap, one of the
stalest reads in this week's list.*
News context: the most recent country-specific reporting found is from
January 2026, when the Health Minister told Cabinet there was no dengue
outbreak or unusual mosquito-borne disease activity, citing lab-confirmed
cases falling from 106 in 2023 to 11 in 2025, with zero confirmed cases so
far in 2026 as of that statement. Nothing more recent on Antigua's own
numbers surfaced; regional PAHO updates from October 2026 note rising
dengue across the Caribbean subregion generally, but without an
Antigua-specific figure, we can't say whether that regional rise has
reached the island.
Sources: [Antigua.news — No Dengue Outbreak in Antigua and Barbuda, Health Minister Assures Cabinet and Public](https://antigua.news/2026/01/16/no-dengue-outbreak-in-antigua-and-barbuda-health-minister-assures-cabinet-and-public); [PAHO — epidemiological update, 20 October 2026](https://www.paho.org/sites/default/files/2026/10/2026-20-october-phe-dengue-chkvfinalen.pdf).

### Australia
GDO: Normal cumulative severity (45.4th percentile, "Average");
`current_season_severity` is "Unknown" (21.9th percentile, "Cannot
determine" — quoted verbatim, not resolved). Monthly ratio 0.476 — running
well below baseline (34 observed cases against an expected ~71). Estimated
season total: 1,216.
*Caveat: latest observed month is September 2026 (~2.7-month gap).*
News context: dengue isn't endemic in Australia — a peer-reviewed analysis
covering 2012–2022 found 94.2% of Australian dengue cases were
travel-imported. No current outbreak was reported in this pass; the most
relevant 2026 item is an October Monash University study warning that
climate warming is raising dengue (and malaria) risk in northern Australia
over the longer term, not a current-season alert. WHO's Western Pacific
bulletin (August 2026) notes past outbreaks in parts of northern/central
Queensland but gives no November figures.
Sources: [Insurance Business Magazine — Dengue risk is rising in Australia, but travel is still where most cases start](https://www.insurancebusinessmag.com/au/news/travel/dengue-risk-is-rising-in-australia-but-travel-is-still-where-most-cases-start-593345.aspx); [WHO WPRO — dengue biweekly update, 29 October 2026](https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/dengue/dengue_20261029.pdf).

### Burkina Faso
GDO: `severity` (cumulative) is "Unknown" (percentile not available);
Normal current-season band (64.8th percentile, "Average"). Monthly ratio
0.432 — running well below baseline (1,195 observed cases against an
expected ~2,768). Estimated season total: 91,990.
*Caveat: latest observed month is August 2026 (~3.7-month gap). GDO's own
cumulative-severity field being "Unknown" here means the percentile model
had insufficient data for that cut this pull — treat the current-season
figure as the only usable GDO read for Burkina Faso this week.*
News context: a 2 November 2026 report, citing WHO surveillance data, says
Burkina Faso is one of four countries (with Chad, Senegal and the Central
African Republic) facing a dengue "flare-up," with authorities stepping up
insecticide spraying, larval-habitat removal and public awareness campaigns.
No case or death counts were given in that report. This is a real,
WHO-flagged regional signal that GDO's own ~3.7-month-old Burkina Faso read
can't yet confirm or quantify — worth a follow-up once fresher country
data surfaces.
Source: [tchadinfos — dengue: quatre pays africains confrontés à des flambées épidémiques](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/).

### Bangladesh
GDO: High cumulative severity (90.3rd percentile, "Above average"); High
current-season band (85.0th percentile, same interpretation). Monthly ratio
4.53, running well above baseline (43,774 observed cases against an
expected ~9,672). Estimated season total: 127,875.
*Latest observed month is September 2026 (~2.7-month gap) — not within the
tightest nowcast window, but the baseline here is large, so the ratio isn't
a small-denominator artefact.*
News context: this is the best-corroborated read in this week's list.
Bangladeshi press reported the 2026 death toll reaching 510 as of 19
November (two more deaths in the preceding 24 hours), with 164,107
cumulative hospital admissions and 502 deaths recorded from 1 January to 16
November, and roughly 1,615 hospitalisations in a single 24-hour period
around that date. October was the deadliest month of the year (173 deaths,
per one outlet), and health experts quoted in early-November coverage don't
expect significant easing before December. *Caveat: one Xinhua-sourced
figure circulating this week (301,225 cases, 1,549 deaths) conflicts
sharply with the roughly 164,000-case, ~500-death figures from the other
2026 reports and looks mislabelled or drawn from a different period —
treated as unreliable here, not used.*
Sources: [bdnews24 — dengue deaths and cases update, 4 November 2026](https://bdnews24.com/health/fr19qmjm3b); [Jagonews24 — dengue update, 16 November 2026](https://www.jagonews24.com/en/national/news/98394); [Jagonews24 — dengue update, 19 November 2026](https://www.jagonews24.com/en/national/news/98540); [Daily Sabah — Bangladesh records deadliest dengue month as deaths reach 418](https://www.dailysabah.com/world/asia-pacific/bangladesh-records-deadliest-dengue-month-as-deaths-reach-418/amp).

### Bahamas
GDO: Normal cumulative severity (31.9th percentile, "Average"); Low
current-season band (10.4th percentile, "Below average"). Monthly ratio 0 —
running well below baseline (0 observed cases against an expected ~70).
Estimated season total: 15.
*Caveat: latest observed month is May 2026 — a ~6.8-month gap, one of the
stalest reads in this week's list; treat the "well below" tag as largely
historical rather than a current picture.*
News context: no 2026 Bahamas-specific case count surfaced. The clearest
documented figures in this pass are from the 2023 outbreak (a child's death
and 168 confirmed cases, mostly in New Providence); the Ministry of Health
said at that time dengue wasn't considered endemic enough to warrant
vaccine consideration. A September 2026 ECDC global update records over 2
million dengue cases and 1,000+ deaths worldwide this year but doesn't
break out the Bahamas. Given both GDO's own gap and the lack of fresh
country reporting, this one is effectively a blind spot this week.
Sources: [Jamaica Observer — child dies from dengue amid outbreak in the Bahamas (2023)](https://www.jamaicaobserver.com/latest-news/child-dies-from-dengue-amid-outbreak-in-the-bahamas); [ECDC — Dengue worldwide overview](https://www.ecdc.europa.eu/en/all-topics-z/dengue/surveillance-and-disease-data/dengue-worldwide-overview).

### Saint Barthélemy
GDO: Low cumulative severity (9.6th percentile, "Below average");
Extremely Low current-season band (2.2nd percentile, "Rare good event").
Monthly ratio 0 — running well below baseline (0 observed cases against an
expected ~31). Estimated season total: 0.
*Caveat: latest observed month is May 2026 (~6.8-month gap) — one of the
stalest reads this week.*
News context: this is the one country this week where fresh reporting
directly corroborates GDO's "quiet" read. Santé publique France's regional
Antilles bulletin (30 October 2026) describes the situation on Saint-Martin
and Saint-Barthélemy as "calm for several months," with the only confirmed
case in that bulletin recorded on Saint-Martin, not Saint-Barthélemy. The
preceding bulletin (10 September) reported zero confirmed cases on either
island over the prior four weeks, placing them in the lowest tier of the
local PSAGE dengue alert plan. Earlier 2026 bulletins (January–June)
describe the same calm picture throughout the year.
Sources: [Santé publique France — bulletin régional dengue Antilles, 30 octobre 2026](https://www.santepubliquefrance.fr/en/regions-and-territories/west-indies/regional-bulletin/dengue-caribbean-bulletin-dated-october-30-2026); [Santé publique France — bulletin régional dengue Antilles, 10 septembre 2026](https://www.santepubliquefrance.fr/sites/default/files/2026-09/bullreg_dengue_antilles_20260910.pdf).

### Belize
GDO: Low cumulative severity (6.4th percentile, "Below average"); Normal
current-season band (32.9th percentile, "Average"). Monthly ratio 0.078 —
running well below baseline (11 observed cases against an expected ~142).
Estimated season total: 631.
*Caveat: latest observed month is April 2026 — a ~7.8-month gap, the
stalest read in this week's entire list; the "well below" tag should be
treated as largely out of date.*
News context: the most recent country-specific figure found is from early
July 2026 (Belize's Ministry of Health and Wellness reporting 865
confirmed cases concentrated in Orange Walk, Cayo and Toledo districts), with
a September report citing a similar "over 800" total — likely the same
mid-year vintage rather than a fresh count. PAHO's region-wide situation
report for epidemiological week 42 (13 November 2026) puts the Americas
total at 1,914,591 suspected cases but doesn't break out Belize. No
November-specific Belize figure surfaced — another gap between GDO's
~7.8-month-old read and anything currently verifiable.
Sources: [Belize Live News — dengue cases update](https://belizelivenews.com/?p=1822); [PAHO — dengue situation report, epidemiological week 42](https://www.paho.org/en/documents/dengue-epidemiological-situation-region-americas-epidemiological-week-08-2025).

---

## 3. News — general scan

Independent broad scan, capped at 5 items, explicitly including
non-endemic/no-GDO-data geographies.

- **Malaysia (Johor)** — cases up roughly 159% and deaths risen to 18 this
  year, with outbreak localities up about 180% year-on-year, per a 16
  November report. GDO itself already has Malaysia at High cumulative
  severity (82.6th percentile) with a monthly ratio of 3.30 — "running well
  above" baseline — so this corroborates an existing GDO signal even though
  Malaysia wasn't flagged by this week's (non-functional) movers list.
  [Source](https://www.nst.com.my/amp/news/regional/2026/11/1579163/johor-dengue-cases-surge-159pct-deaths-rise-18).
- **West Africa (regional, partly non-GDO-tracked)** — WHO surveillance
  data cited 2 November flags Chad, Burkina Faso, Senegal and the Central
  African Republic as facing dengue flare-ups; Chad and the Central
  African Republic aren't in GDO's 85-country tracked set.
  [Source](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/).
- **Americas (PAHO, regional)** — PAHO's epidemiological week 42 situation
  report (13 November 2026) puts the regional total at 1,914,591 suspected
  dengue cases for the year — a large, continuing multi-country season
  across the Americas, not attributable to any single tracked country.
  [Source](https://www.paho.org/sites/default/files/2026/10/2026-cde-dengue-sitrep-americas-epi-week-42-oct.pdf).
- **United States (Hawaii, non-endemic)** — Hawaii's Department of Health
  confirmed an 11th travel-related dengue case on 5 November; no local
  transmission reported.
  [Source](https://www.hawaiinewsnow.com/2026/11/05/dept-health-confirms-11th-travel-related-dengue-case-hawaii/).
- **Europe (imported and limited local transmission, non-endemic)** — ECDC
  reporting through mid-October 2026 shows the wave of cases imported from
  travel to the Maldives (over 107 since 2025) has been declining since
  spring 2026, while Italy (70 cases) and France (6 cases) have each
  reported a small number of locally-acquired cases this year; onward
  spread risk in mainland Europe after an imported case is still considered
  low.
  [Source](https://www.mesvaccins.net/web/news/23998-plusieurs-pays-europeens-signalent-une-augmentation-du-nombre-de-cas-de-dengue-importes-lies-a-des-voyages-aux-maldives).

---

## 4. Trend since last update

- **Date rule says pull week; data says no change.** Target render date
  advanced to 2026-11-18, triggering a fetch — but `Output/2026_11_18`
  isn't published yet, so the fetch fell back to `Output/2026_11_04`
  (`fallback_used: true`), the same commit as the last two reports.
- **No genuine category A/B moves this week.** Zero severity-band crossings,
  zero monthly-ratio-descriptor crossings.
- **Category C "movers" (10 rows) are not real movement.** All 10 flagged
  rows have `delta = 0`; selection is an alphabetical tie-break artefact
  (Aruba, Afghanistan, Argentina, Antigua and Barbuda, Australia, Burkina
  Faso, Bangladesh, Bahamas, Saint Barthélemy, Belize), not a genuine
  "biggest movers" ranking.
- **Net read:** functionally a news-only week, despite the pull-week label.
  Next render expected 2026-12-04 (this month's 4th).

---

## 5. Social-media candidate flags

Ranked short-list. Given this week's GDO data is unchanged (§4), these lean
more heavily on news corroboration than on any genuine data movement.

1. **Bangladesh** — High band on both cumulative (90.3rd) and current-season
   (85.0th) percentiles, "running well above" baseline, and the
   best-corroborated news this week: 510 deaths in 2026 as of 19 November,
   with experts not expecting easing before December. *Caveat: GDO's own
   read is ~2.7 months stale (observed September); the November figures
   come from press reporting, not the GDO file itself.*
2. **Burkina Faso / West Africa flare-up** — a WHO-surveillance-sourced
   regional flare-up (Burkina Faso, Chad, Senegal, Central African
   Republic) reported 2 November. *Caveat: GDO's own Burkina Faso
   current-season read is only Normal (64.8th percentile) and ~3.7 months
   stale, and the cumulative-severity field is "Unknown" this pull — treat
   this as a fresh external alert GDO hasn't yet caught up to, not a
   GDO-confirmed severity story.*
3. **Argentina** — a genuinely fresh (14 November) national health-ministry
   report of a broad-based weekly case rise and five new deaths. *Caveat:
   GDO's own cumulative (20.1st percentile) and current-season (25.2nd
   percentile) reads are both mild, and observed data is ~2.7 months old —
   this is a case where the news is well ahead of GDO's own picture; frame
   as an emerging signal, not a confirmed severity story.*
4. **Malaysia (not in this week's targeted list)** — already High on
   cumulative severity (82.6th percentile) with a 3.30 monthly ratio
   ("running well above"), now corroborated by a 16 November regional
   report of a 159% case rise and 18 deaths in Johor state. *Caveat:
   Malaysia's current-season band is still Normal (63.5th percentile) —
   the cumulative/monthly reads and the news point the same direction, but
   the current-season classification is milder; worth noting both cuts if
   used.*

---

## 6. Scientific literature findings

Light pass, dengue forecasting/surveillance/climate/vaccine-policy methods:

- A One Health ensemble-forecasting framework for Brazil and Panama
  (Charles, Edwards & Phillips, October 2026) finds temperature,
  precipitation variability and urban environmental indicators as the
  dominant transmission-risk drivers, cutting forecast error by roughly
  20% (Brazil) and 36% (Panama) versus the best single-model alternative.
  [Source](https://www.pnnl.gov/publications/environmental-and-epidemiological-drivers-dengue-forecasting-across-heterogeneous).
- A 2026 PLOS Global Public Health deep-learning forecasting study for
  Bangladesh found weather variables accounted for 76.2% of predictive
  accuracy in a daily case-forecasting model, with lagged climate features
  contributing 59.4% on their own.
  [Source](https://econpapers.repec.org/RePEc:plo:pgph00:0006405).
- PAHO published updated Americas dengue-vaccine recommendations in
  November 2026, widening the recommended TAK-003 (Qdenga) age range to 6–59
  years in high-burden/high-transmission settings (versus WHO's global 6–16
  recommendation) and advising separate administration from other vaccines,
  especially live-attenuated ones, for cleaner safety monitoring. The same
  update notes Brazil's Butantan-DV vaccine remains under a safety-related
  suspension introduced in June 2026, pending further pharmacovigilance
  evidence.
  [Source](https://www.paho.org/sites/default/files/2026/11/recommendations-use-dengue-vaccine-region-americas-2026.pdf).

---

## 7. Appendix

### 7.1 Full movers table (`snapshots/2026_11_23/movers.csv`)

All 10 rows are category C with zero delta — an artefact of the fallback
fetch returning identical upstream data to the prior pull (see §0, §4).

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
- [Insurance Business Magazine — Dengue risk is rising in Australia, but travel is still where most cases start](https://www.insurancebusinessmag.com/au/news/travel/dengue-risk-is-rising-in-australia-but-travel-is-still-where-most-cases-start-593345.aspx)
- [WHO WPRO — dengue biweekly update, 29 October 2026](https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/dengue/dengue_20261029.pdf)
- [tchadinfos — dengue: quatre pays africains confrontés à des flambées épidémiques](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/)
- [bdnews24 — dengue deaths and cases update, 4 November 2026](https://bdnews24.com/health/fr19qmjm3b)
- [Jagonews24 — dengue update, 16 November 2026](https://www.jagonews24.com/en/national/news/98394)
- [Jagonews24 — dengue update, 19 November 2026](https://www.jagonews24.com/en/national/news/98540)
- [Daily Sabah — Bangladesh records deadliest dengue month as deaths reach 418](https://www.dailysabah.com/world/asia-pacific/bangladesh-records-deadliest-dengue-month-as-deaths-reach-418/amp)
- [Jamaica Observer — child dies from dengue amid outbreak in the Bahamas (2023)](https://www.jamaicaobserver.com/latest-news/child-dies-from-dengue-amid-outbreak-in-the-bahamas)
- [ECDC — Dengue worldwide overview](https://www.ecdc.europa.eu/en/all-topics-z/dengue/surveillance-and-disease-data/dengue-worldwide-overview)
- [Santé publique France — bulletin régional dengue Antilles, 30 octobre 2026](https://www.santepubliquefrance.fr/en/regions-and-territories/west-indies/regional-bulletin/dengue-caribbean-bulletin-dated-october-30-2026)
- [Santé publique France — bulletin régional dengue Antilles, 10 septembre 2026](https://www.santepubliquefrance.fr/sites/default/files/2026-09/bullreg_dengue_antilles_20260910.pdf)
- [Belize Live News — dengue cases update](https://belizelivenews.com/?p=1822)
- [PAHO — dengue situation report, epidemiological week 42](https://www.paho.org/en/documents/dengue-epidemiological-situation-region-americas-epidemiological-week-08-2025)

**General scan (§3):**
- [New Straits Times — Johor dengue cases surge 159pct, deaths rise to 18](https://www.nst.com.my/amp/news/regional/2026/11/1579163/johor-dengue-cases-surge-159pct-deaths-rise-18)
- [tchadinfos — dengue: quatre pays africains confrontés à des flambées épidémiques](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/)
- [PAHO — dengue situation report, epidemiological week 42](https://www.paho.org/sites/default/files/2026/10/2026-cde-dengue-sitrep-americas-epi-week-42-oct.pdf)
- [Hawaii News Now — Dept. of Health confirms 11th travel-related dengue case in Hawaii](https://www.hawaiinewsnow.com/2026/11/05/dept-health-confirms-11th-travel-related-dengue-case-hawaii/)
- [Mesvaccins.net — plusieurs pays européens signalent une augmentation du nombre de cas de dengue importés, liés à des voyages aux Maldives](https://www.mesvaccins.net/web/news/23998-plusieurs-pays-europeens-signalent-une-augmentation-du-nombre-de-cas-de-dengue-importes-lies-a-des-voyages-aux-maldives)

**Scientific literature (§6):**
- [PNNL — environmental and epidemiological drivers of dengue forecasting across heterogeneous settings](https://www.pnnl.gov/publications/environmental-and-epidemiological-drivers-dengue-forecasting-across-heterogeneous)
- [PLOS Global Public Health — deep-learning dengue forecasting, Bangladesh](https://econpapers.repec.org/RePEc:plo:pgph00:0006405)
- [PAHO — recommendations for the use of dengue vaccine in the Region of the Americas, 2026](https://www.paho.org/sites/default/files/2026/11/recommendations-use-dengue-vaccine-region-americas-2026.pdf)

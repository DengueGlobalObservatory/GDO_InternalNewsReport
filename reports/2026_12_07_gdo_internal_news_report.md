# GDO Internal News Report — 2026-12-07

*Source: Global Dengue Observatory (accessed 2026-12-07).*

Snapshot folder: `snapshots/2026_12_07`. **Pull week**, and a genuine one:
Step 0.5's date rule computed this week's `target_render_date` as
2026-12-04 — this month's 4th, the most recent of {2026-12-04, 2026-11-18}
strictly before today — which differs from the 2026-11-18 render date
recorded in the last pull's manifest, so the pipeline fetched fresh.
Unlike the last two pulls, `Output/2026_12_04` was published and matched
exactly (`fallback_used: false`) — no fallback to an earlier folder was
needed. Upstream data vintage: `Output/2026_12_04` from
`DENV_global_observatory`, commit `5f199425e5c1e1e64275485ef6c3f7f446ba4bd2`.
This is the first new upstream commit behind the data since
`Output/2026_11_04` (in place since the 2026-11-09 report). 85
countries/territories tracked.

---

## 1. This week's snapshot

Across the 85 tracked countries, the current-season severity picture now
splits:

| Current-season severity | Countries |
|---|---|
| Extremely High | 8 |
| High | 13 |
| Normal | 27 |
| Low | 26 |
| Extremely Low | 6 |
| Unknown | 5 |

(Cumulative-season severity, a slightly different cut, runs 11 Extremely
High / 11 High / 30 Normal / 21 Low / 6 Extremely Low / 6 Unknown.)

The eight countries sitting at **Extremely High** on the current-season
read, ranked: Cuba and Kenya (both 100th percentile), Peru (99.98th),
Cambodia (99.96th), Sudan (99.52nd), Guyana (99.16th), Ecuador (97.49th)
and Maldives (95.97th).

Regionally, the tracked set remains heavily Caribbean (21 countries) and
Pacific Islands (15), with South America (13), Sub-Saharan Africa (10),
East & Southeast Asia (9), North & Central America (8) and South Asia (8)
also represented; Europe/Middle East/North Africa has just one tracked
country (Sudan).

---

## 2. News — targeted (countries flagged by the active snapshot's data move)

This week's `movers.csv` carries 38 rows across 26 unique countries — by
far the largest weekly movement in recent reports, a direct consequence of
§0: this is the first pull in a month where the upstream data actually
advanced. With more than 10 countries flagged across categories A/B, this
week's 10-country targeted list is drawn from the category A/B pool only
(23 countries), ranked by current-season percentile (highest first) to
surface the most severe band-crossers.

### Sudan
GDO: Extremely High cumulative severity (99.45th percentile, "Rare bad
event — unusually high cases to date"); Extremely High current-season band
(99.52nd percentile, same interpretation). Monthly ratio 11.09 — running
well above baseline (36,082 observed cases against an expected ~3,254).
Estimated season total: 83,341.
*Caveat: latest observed month is October 2026 — a ~2-month gap, right at
the edge of GDO's 1–2 month nowcast sweet spot. An 11x ratio is an extreme
multiple even against a baseline that isn't tiny; treat the exact
magnitude with some caution even though the underlying signal (a severe,
active outbreak) looks real.*
News context: an Al Jazeera report dated 4 December 2026 describes
mosquito swarms in Khartoum and authorities stepping up control campaigns,
calling malaria and dengue recurring health threats in Khartoum State —
the most current, geographically relevant signal found, and it post-dates
GDO's own October read. Regional picture is uneven: Sennar state reported
declining dengue cases on 14 November as mosquito-control campaigns
intensified, while North Darfur's Tawila locality reported 500+ cases in
October with a local aid group appealing for help — a conflict-affected
area where health-system strain likely compounds reporting gaps. WHO's
Sudan Health Spotlight (August 2026) gives a cumulative 85,782 cases and
180 deaths for weeks 31/2024–34/2026 — a different time window to GDO's
model, so not directly comparable to the figures above.
Sources: [Al Jazeera — Mosquitoes swarm Khartoum as authorities step up control campaigns](https://www.aljazeera.com/news/2026/12/4/mosquitoes-swarm-khartoum-as-authorities-step-up-control-campaigns); [Sudan Tribune — dengue fever cases decline in Sudan's Sennar state, health ministry says](https://sudantribune.com/dengue-fever-cases-decline-in-sudans-sennar-state-health-ministry-says/); [WHO EMRO — Sudan Health Spotlight, August 2026](https://www.emro.who.int/images/stories/sudan/Sudan-Health-Spotlight-August-2026.pdf).

### Guyana
GDO: Extremely High cumulative severity (99.32nd percentile, "Rare bad
event"); Extremely High current-season band (99.16th percentile, same
interpretation). Monthly ratio 0.886 — running slightly below baseline
(734 observed cases against an expected ~829). Estimated season total:
94,564.
*Caveat: latest observed month is November 2026 (~1-month gap, within the
sweet spot) — this is a genuinely fresh read. Note the apparent tension
between the band ("Extremely High", 99th-percentile) and the monthly-ratio
descriptor ("running slightly below"): this reads as a plateau at an
already-extreme cumulative/seasonal level, not a fresh month-on-month
spike — worth explaining rather than flattening into a single headline.*
News context: no Guyana-specific December figure surfaced. The most recent
regional context found is PAHO's Americas-wide tally of 122,090 cases
through late January 2026 (stale, and not Guyana-specific), plus a general
CDC travel-risk flag for Guyana. This is a genuine information gap — GDO's
own current read is the most up-to-date figure available this week.
Sources: [Kaieteur News — PAHO recommends strengthened surveillance to tackle dengue in the Americas](https://kaieteurnewsonline.com/2026/02/24/paho-recommends-strengthened-surveillance-to-tackle-dengue-in-americas); [The Traveler — new CDC dengue alert puts Guyana on high-risk travel map](https://www.thetraveler.org/new-cdc-dengue-alert-puts-guyana-on-high-risk-travel-map/).

### Ecuador
GDO: Extremely High cumulative severity (99.998th percentile, "Rare bad
event"); Extremely High current-season band (97.49th percentile, same
interpretation). Monthly ratio 7.10 — running well above baseline (5,697
observed cases against an expected ~803). Estimated season total: 142,228.
*Caveat: latest observed month is November 2026 (~1-month gap, within the
sweet spot) — one of the freshest, best-supported reads this week.*
News context: this is the best-corroborated story in this week's list.
Ecuador's Ministry of Health bulletin for epidemiological week 45 (data
cut 14 November) reported 48,422 dengue cases so far in 2026, severe
dengue up 18% on the year, with three serotypes (DENV-1, DENV-2, DENV-3)
circulating. A Xinhua-sourced update citing the same ministry put the
total at roughly 50,261 cases and 55 deaths through 21 November — already
above the 37,840 cases recorded for all of 2025 — with cases reported in
all 24 provinces and DENV-3 predominant. A domestic outlet (Primicias)
frames 2026 as the second-worst year since 1994, behind 2024. GDO's
Extremely High read and the sharp national rise point the same direction.
Sources: [Ministry of Health Ecuador — Gaceta ETV 45](https://www.salud.gob.ec/wp-content/uploads/2026/11/ETV_Gaceta_45.pdf); [GNA/Xinhua — Ecuador reports over 50,000 dengue cases, 55 deaths through Nov. 21](https://gna.org.gh/2026/12/ecuador-reports-over-50000-dengue-cases-55-deaths-through-nov-21/); [Primicias — 2026 es el segundo año con más casos de dengue desde 1994 en Ecuador](https://www.primicias.ec/sociedad/dengue-casos-ecuador-fenomeno-nino-ministerio-salud-135931/).

### Senegal
GDO: High cumulative severity (94.83rd percentile, "Above average — more
cases than typical at this point"); High current-season band (91.61st
percentile, same interpretation). Monthly ratio 3.24 — running well above
baseline (308 observed cases against an expected ~95). Estimated season
total: 8,531.
*Caveat: latest observed month is August 2026 — a ~4-month gap, well
outside GDO's nowcast sweet spot — and the baseline here (~95 cases/month)
is modest, so the ratio is more sensitive to short-term noise than the raw
"well above" tag suggests.*
News context: a 2 November 2026 report citing WHO surveillance data names
Senegal as one of four African countries (with Chad, Burkina Faso and the
Central African Republic) facing a dengue "flare-up," with no case counts
given. That sits oddly next to earlier-year Africa CDC/ECDC figures
showing just 35 confirmed national cases as of 20 March 2026 — a much
smaller absolute number, though a different reporting stream and cut. A
preprint describes a sylvatic DENV-2-linked cluster of eight RT-PCR-
positive patients in Kédougou/Tambacounda (southeastern Senegal) in
August — a research finding, not an official outbreak declaration. No
official national total for the second half of 2026 surfaced. Net: GDO's
stale-but-elevated August read is broadly consistent with the early-
November WHO-flagged regional flare-up, but nothing fresher quantifies it.
Sources: [tchadinfos — dengue: quatre pays africains confrontés à des flambées épidémiques](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/); [Sciety — preprint, sylvatic DENV-2 cluster, Kédougou/Tambacounda](https://sciety.org/articles/activity/10.64898/2026.10.19.26365950).

### Afghanistan
GDO: High cumulative severity (81.49th percentile, "Above average"); High
current-season band (87.69th percentile, same interpretation). Monthly
ratio 1.47 — running well above baseline (366 observed cases against an
expected ~250). Estimated season total: 6,512.
*Caveat: latest observed month is September 2026 (~3-month gap) — outside
the nowcast sweet spot. Absolute case counts here are modest (366
nationwide), so read the "well above" classification as relative to
Afghanistan's own typically low baseline, not a large absolute burden.*
News context: the Ministry of Public Health's Week 30 report (roughly
end-July) recorded 664 suspected dengue cases and zero deaths for 2026 to
that point, with weekly counts in the mid-30s through August. WHO monthly
figures (128 cases in January, rising to 283 in April) show no deaths
reported since January. For context, 2025 was far larger (5,828 suspected
cases, 3 deaths by week 48, concentrated in Nangarhar). No reporting
covering September–December 2026 surfaced, so whether this "above
average" read persisted into autumn is unconfirmed.
Sources: [WHO EMRO — Afghanistan NDSR WER 30, 2026](https://moph.gov.af/sites/default/files/2026-09/NDSR%20WER%2030-%202026.pdf); [WHO EMRO — Afghanistan Outbreaks Situation report, week 48 2025](https://www.emro.who.int/images/stories/afghanistan/Afghanistan-Outbreaks-Situation-report-week-48-2025.pdf).

### Viet Nam
GDO: High cumulative severity (90.66th percentile, "Above average"); High
current-season band (84.87th percentile, same interpretation). Monthly
ratio 3.03 — running well above baseline (64,626 observed cases against an
expected ~21,337). Estimated season total: 268,746.
*Caveat: latest observed month is October 2026 (~2-month gap), at the edge
of the sweet spot.*
News context: figures conflict sharply across sources. WHO's Western
Pacific bulletin, current to late October 2026, records just 62 dengue
notifications for the month and a cumulative 2026 total of 899 — far
below domestic press reporting of 50,000+ infections in the first five
months of the year and 56,300+ cases in southern Vietnam alone through
week 30. Vietnamese officials and experts quoted through November describe
the 2026 season as unusually erratic, with case numbers staying elevated
into November–December rather than declining seasonally as in prior
years — a departure the press links to shifting climate patterns. The
WHO/domestic-press gap looks like a reporting-definition mismatch (WHO
notifications vs. national hospital/surveillance totals) rather than a
correction of one by the other; both are reported here without trying to
reconcile them. GDO's own High, "well above baseline" October read is
directionally consistent with the "sustained, unusual surge" narrative.
Sources: [WHO WPRO — dengue surveillance update, 29 October 2026](https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/dengue/dengue_20261029.pdf); [Vietnam News — experts warn of erratic dengue surge across Viet Nam](https://vietnamnews.vn/society/1783239/experts-warn-of-erratic-dengue-surge-across-viet-nam.html); [Việt Nam News — Việt Nam records over 50,000 dengue cases as experts warn of unpredictable outbreak](https://vietnamnews.vn/society/1783268/viet-nam-records-over-50-000-dengue-cases-as-experts-warn-of-unpredictable-outbreak.html).

### Burkina Faso
GDO: High cumulative severity (89.26th percentile, "Above average"); High
current-season band (83.97th percentile, same interpretation). Monthly
ratio 2.53 — running well above baseline (51,389 observed cases against an
expected ~20,321). Estimated season total: 148,260.
*Caveat: latest observed month is October 2026 (~2-month gap).*
News context: the same 2 November WHO-sourced report flagging Senegal (see
above) names Burkina Faso as part of the same four-country West African
flare-up, again without 2026 case figures. Most of the detailed numbers
found in this pass are historical — roughly 242,425 cases nationally in
2023, and an ECOWAS analysis (published February 2026, undated underlying
data) crediting Burkina Faso with 98% of a regional confirmed/probable
case total of 71,229 — so treat those figures as likely pre-2026 context,
not a current count. No verified fresh 2026 national total surfaced; GDO's
own October-dated High read is the most current figure available and is
broadly consistent with the early-November regional flare-up signal.
Sources: [tchadinfos — dengue: quatre pays africains confrontés à des flambées épidémiques](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/); [AFENET Journal — ECOWAS regional dengue/chikungunya analysis](https://afenet-journal.org/10-37432-jieph-d-25-00201/).

### Timor-Leste
GDO: Normal cumulative severity (25.47th percentile, "Average"); current-
season `severity` field reads "Unknown" (80.56th percentile, "Cannot
determine" — quoted verbatim, not resolved, the same internal
inconsistency flagged in earlier reports). Monthly ratio 0 — running well
below baseline (0 observed cases against an expected ~26). Estimated
season total: 55.
*Caveat: latest observed month is October 2026 (~2-month gap). Zero
observed cases against a small ~26/month baseline is one of the more
fragile reads in this list — treat "well below" as indicative, not
precise.*
News context: ECDC's September 2026 update shows Timor-Leste's dengue
curve surged early in the year (1,281 cases in January; 2,105 in
February, a roughly 10-fold year-on-year rise) then eased from April
onward (83 cases in June versus 126 in May). A February Tatoli report
described 1,000+ cumulative cases and seven child deaths, though that
figure predates the mid-year decline. The Ministry of Health, with
partners, completed a Wolbachia mosquito-release programme in Dili (a
March 2026 milestone) as a longer-term vector-control measure. Overall,
the "surge-then-ease" pattern in the news is broadly consistent with GDO's
"well below baseline" October read, though no fresh reporting
independently confirms the specific October figure.
Sources: [ECDC — Dengue worldwide overview](https://www.ecdc.europa.eu/en/all-topics-z/dengue/surveillance-and-disease-data/dengue-worldwide-overview); [Menzies School of Health Research — completion of Wolbachia mosquito release activities in Dili](https://www.menzies.edu.au/page/News_and_Events/Latest_News/MEDIA_RELEASE_Completion_of_Wolbachia_mosquito_release_activities_in_Dili/).

### Mauritania
GDO: Normal cumulative severity (65.98th percentile, "Average"); Normal
current-season band (74.70th percentile, same interpretation). Monthly
ratio 1.03 — tracking near baseline (351 observed cases against an
expected ~339). Estimated season total: 2,140.
*Caveat: latest observed month is October 2026 (~2-month gap).*
News context: reporting is thin. Africa CDC/ECDC figures from early
February 2026 put a regional outbreak (Mali, Mauritania, Senegal) at 209
total cases, with Mauritania's share at 13; a later-year summary describes
Mali as the largest contributor (~590 cases) with Mauritania, Senegal and
the Central African Republic smaller. A March 2026 US CDC travel notice
flagged Mauritania among countries with a higher-than-expected number of
dengue cases in returning travellers. No Mauritania-specific case count
for the second half of 2026 surfaced; nothing found contradicts GDO's
"tracking near baseline" October read.
Sources: [travelhealthpro.org.uk — outbreak updates](https://travelhealthpro.org.uk/updates.php?base=4999); [Mappr — Dengue Outbreak 2026: Cases by Country (Map)](https://www.mappr.co/dengue-outbreak-map/).

### Brazil
GDO: High cumulative severity (86.43rd percentile, "Above average"); but a
milder Normal current-season band (67.35th percentile, "Average") — worth
citing both cuts, since they diverge. Monthly ratio 1.32 — running well
above baseline this specific month (61,866 observed cases against an
expected ~46,767).
*Caveat: latest observed month is November 2026 (~1-month gap, within the
sweet spot) for the ratio/percentile figures above. The file's
`predicted_total_seasonal_cases` for Brazil reads 3,023,592 — roughly 65x
the observed monthly count and wildly out of step with the ~46,767/month
seasonal average. This looks like a late-season extrapolation artefact
rather than a real estimate; it's reported here verbatim per the
no-omission rule, but it should not be used in any social post or framed
as a credible season total.*
News context: national reporting this year describes a large year-on-year
decline from 2024/2025's severe season — cited variously as a 67–75% drop
depending on the cut-off date used. A 1 December 2026 Ministry of Health
report projects dengue could rise by up to 40% in 2027, linked to El Niño,
and confirms the Butantan-DV vaccine remains under a safety-related
suspension introduced in June 2026 (distinct from the WHO/PAHO-endorsed
TAK-003/Qdenga — see §6). One Spanish-language report (18 November) cites
987 deaths nationally, a 301% rise versus 2021, but this couldn't be
confirmed as a clean full-year-2026 figure and is flagged accordingly.
Net: the national year-on-year decline narrative and GDO's milder
current-season band point the same direction; GDO's one-month "well above"
ratio describes a single recent uptick within that otherwise quieter
season, not a contradiction of the decline — different baselines, same
underlying picture.
Sources: [Ministério da Saúde — nota informativa, dengue 2027 projection](https://www.band.com.br/nacional/brasil/dengue-pode-aumentar-ate-40-em-2027-com-avanco-do-el-nino); [Folha de Pernambuco — país pode chegar a 860 mil casos prováveis de dengue em 2027](https://www.folhape.com.br/noticias/pais-pode-chegar-a-860-mil-casos-provaveis-de-dengue-em-2027/522804/).

---

## 3. News — general scan

Independent broad scan, capped at 5 items, explicitly including
non-endemic/no-GDO-data geographies.

- **Bangladesh** — WHO's South-East Asia bulletin (as of 17 November 2026)
  describes an ongoing large outbreak, 12,596 suspected cases, with
  impact expected in waves through November–December; a separate bulletin
  logs 43 new deaths in Week 44, up 19.4% on Week 43. GDO itself already
  has Bangladesh at High cumulative severity (93.34th percentile) and High
  current-season (91.47th percentile), "running well above" baseline —
  this corroborates an existing GDO signal, though Bangladesh wasn't
  flagged by this week's movers list (no band crossing this pull).
  [Source](https://cdn.who.int/media/docs/default-source/searo/whe/wherepib/2026_14_searo_epi_bulletin.pdf).
- **Philippines (non-endemic in GDO's 85-country tracked set — no GDO
  data)** — as of 1 December 2026, rising cases and deaths have pushed
  local governments in Misamis Oriental, Eastern Samar and Bohol to step
  up prevention measures; one town has formally declared a dengue
  outbreak, unlocking its quick-response emergency fund.
  [Source](https://asianews.network/?p=318271).
- **Peru** — travel-health monitoring reports 76,784 dengue cases (59,728
  confirmed) and 81 deaths as of 17 October 2026. GDO has Peru at
  Extremely High on both cuts (cumulative 99.996th; current-season
  99.98th percentile, "Rare bad event"), "running well above" baseline —
  strongly corroborating, though Peru wasn't a mover this week either
  (already at the ceiling, so no further band to cross).
  [Source](https://travelhealthpro.org.uk/tag/dengue).
- **United States (Florida, local transmission)** — as of 10 October 2026,
  368 cases of locally acquired (non-travel) dengue have been reported in
  Florida; a 30 November commentary frames this as part of a broader trend
  of dengue "surging globally," not confined to traditionally endemic
  countries. GDO tracks the USA at national level only (High, 88.84th
  current-season percentile) and doesn't resolve to the state/local
  transmission detail that's the actual news story here.
  [Source](https://www.healio.com/news/infectious-disease/20261130/not-just-florida-dengue-surging-globally-too).
- **Europe (imported/travel-associated, non-endemic, no GDO data)** — ECDC
  reporting through mid-2026 shows a wave of cases imported from travel to
  the Maldives (at least 107 since 2025) has been declining since spring
  2026. England alone recorded 137 imported cases from January–June 2026,
  led by travel to Thailand (27) and the Maldives (19); Denmark logs
  roughly 65 imported cases a year over 2010–2025. ECDC continues to rate
  onward local-transmission risk in mainland Europe from an imported case
  as low.
  [Source](https://www.ecdc.europa.eu/en/dengue/surveillance/dengue-virus-infections-travellers).

---

## 4. Trend since last update

- **Genuine data advance.** First real upstream commit behind the
  snapshot since `Output/2026_11_04` (in place for the 2026-11-09,
  2026-11-16 and 2026-11-23 reports). `Output/2026_12_04` matched the
  target render date exactly — no fallback needed this time.
- **38 mover rows across 26 unique countries/territories** — the largest
  weekly movement in recent reports.

| Category | Definition | Countries flagged |
|---|---|---|
| A — severity-band crossing | `severity_interpretation` changed | 14 |
| B — ratio-descriptor crossing | `monthly_ratio_descriptor` changed | 14 |
| C — biggest percentile swing | `current_season_percentile` moved most | 10 |

- **Five countries crossed in both A and B this pull** (the strongest
  double signal): Australia, Burkina Faso, Brazil, China, Côte d'Ivoire.
- **Sharpest current-season percentile jumps (category C):** Ecuador
  (0 → 97.5, +97.5 points) and Guyana (5.9 → 99.2, +93.2 points) — both
  already in this week's targeted 10 (§2).
- **Geographic spread of the 26 flagged countries:** Sub-Saharan Africa
  and South America (5 each), East & Southeast Asia (5), Caribbean (4),
  Pacific Islands (2), North & Central America (2), South Asia (2),
  Europe/Middle East/North Africa (1, Sudan).
- **Direction:** of the 14 category-A severity-band crossings, most moved
  toward a *more* severe band this pull (e.g. Ecuador and Sudan both
  crossed into "Rare bad event"); a handful moved toward a milder band
  (e.g. China eased from "Above average" to "Average").

Full 38-row table in §7.1.

---

## 5. Social-media candidate flags

Ranked short-list, reflecting this week's genuinely large data movement
(§4) plus news corroboration.

1. **Ecuador** — Extremely High on both GDO cuts, a 7.1x monthly ratio,
   and the best-corroborated news this week: ~50,261 cases and 55 deaths
   through 21 November, already above all of 2025, per the Ministry of
   Health. *Caveat: GDO's own read is fresh (~1-month gap), so this is a
   high-confidence story, but the national YTD total and GDO's
   seasonally-adjusted percentile are different metrics — don't quote them
   interchangeably.*
2. **Sudan** — Extremely High, an 11x monthly ratio, and a 4 December
   report of Khartoum stepping up mosquito-control campaigns. *Caveat:
   regional picture is uneven (Sennar declining, North Darfur strained by
   conflict-affected reporting gaps); frame as an active, serious, but
   geographically uneven outbreak, not a single national number.*
3. **West African flare-up (Senegal, Burkina Faso)** — a WHO-surveillance-
   sourced regional flare-up (with Chad and the Central African Republic,
   neither GDO-tracked) reported 2 November. *Caveat: GDO's own reads for
   both tracked countries are 2–4 months stale, and no fresh case count
   has emerged to confirm the WHO signal — treat as an external alert
   GDO's own data hasn't caught up to yet.*
4. **Guyana** — Extremely High (99.2nd percentile) but this month's ratio
   actually reads "running slightly below" baseline. *Good opportunity to
   explain the nowcast nuance (plateau at an extreme level, not a fresh
   spike) rather than a straightforward "getting worse" framing — caveat
   this explicitly if used.*
5. **Viet Nam** — High band, "well above" baseline, and press explicitly
   describing an unusually sustained surge running into November–December
   instead of the typical seasonal decline. *Caveat: WHO's own notification
   count (899 cumulative) and domestic press totals (50,000+) disagree
   sharply — flag the data-reconciliation gap prominently if used.*

---

## 6. Scientific literature findings

Light pass, dengue forecasting/surveillance/climate/vaccine-policy
methods:

- A One Health ensemble-forecasting framework for Brazil and Panama
  (October 2026) finds temperature, precipitation variability and urban
  environmental indicators as the dominant transmission-risk drivers,
  with ensembles outperforming individual models.
  [Source](https://www.pnnl.gov/publications/environmental-and-epidemiological-drivers-dengue-forecasting-across-heterogeneous).
- Singapore's National Environment Agency, with academic partners,
  reports that incorporating circulating-serotype information alongside
  climate data improves outbreak-risk prediction up to two months ahead,
  beyond climate-only models (Nature Communications).
- A Lancet Planetary Health 21-country study estimates how El
  Niño–Southern Oscillation relates to dengue risk and how much of that
  risk is attributable to anthropogenic climate change — directly
  relevant to the Brazilian Ministry of Health's own El Niño-linked 2027
  projection cited in §2.
- PAHO's updated Americas dengue-vaccine recommendations (November 2026)
  widen the recommended TAK-003 (Qdenga) age range to 6–59 years in
  high-burden/high-transmission settings — broader than WHO's global
  6–16 recommendation — and reaffirm that Brazil's Butantan-DV vaccine
  remains under its June 2026 safety-related suspension pending further
  evidence.
  [Source](https://www.paho.org/sites/default/files/2026/11/recommendations-use-dengue-vaccine-region-americas-2026.pdf).

---

## 7. Appendix

### 7.1 Full movers table (`snapshots/2026_12_07/movers.csv`)

| iso3 | country | region | category | field | prior value | current value | delta |
|---|---|---|---|---|---|---|---|
| ABW | Aruba | Caribbean | A | severity_interpretation | Below average - fewer cases than typical at this point | Rare good event - unusually low cases to date | NA |
| AUS | Australia | Pacific Islands | A | severity_interpretation | Average - typical case load at this point | Cannot determine | NA |
| BFA | Burkina Faso | Sub-Saharan Africa | A | severity_interpretation | Cannot determine | Above average - more cases than typical at this point | NA |
| BHS | Bahamas | Caribbean | A | severity_interpretation | Average - typical case load at this point | Below average - fewer cases than typical at this point | NA |
| BRA | Brazil | South America | A | severity_interpretation | Average - typical case load at this point | Above average - more cases than typical at this point | NA |
| CHN | China | East & Southeast Asia | A | severity_interpretation | Above average - more cases than typical at this point | Average - typical case load at this point | NA |
| CIV | Cote D'ivoire | Sub-Saharan Africa | A | severity_interpretation | Below average - fewer cases than typical at this point | Average - typical case load at this point | NA |
| CRI | Costa Rica | North & Central America | A | severity_interpretation | Below average - fewer cases than typical at this point | Average - typical case load at this point | NA |
| ECU | Ecuador | South America | A | severity_interpretation | Above average - more cases than typical at this point | Rare bad event - unusually high cases to date | NA |
| MEX | Mexico | North & Central America | A | severity_interpretation | Below average - fewer cases than typical at this point | Average - typical case load at this point | NA |
| MYS | Malaysia | East & Southeast Asia | A | severity_interpretation | Above average - more cases than typical at this point | Average - typical case load at this point | NA |
| PRI | Puerto Rico | Caribbean | A | severity_interpretation | Average - typical case load at this point | Below average - fewer cases than typical at this point | NA |
| SDN | Sudan | Europe, Middle East & North Africa | A | severity_interpretation | Above average - more cases than typical at this point | Rare bad event - unusually high cases to date | NA |
| TLS | Timor-Leste | East & Southeast Asia | A | severity_interpretation | Rare bad event - unusually high cases to date | Average - typical case load at this point | NA |
| AFG | Afghanistan | South Asia | B | monthly_ratio_descriptor | tracking near | running well above | NA |
| AUS | Australia | Pacific Islands | B | monthly_ratio_descriptor | running well below | running well above | NA |
| BFA | Burkina Faso | Sub-Saharan Africa | B | monthly_ratio_descriptor | running well below | running well above | NA |
| BRA | Brazil | South America | B | monthly_ratio_descriptor | running well below | running well above | NA |
| CHN | China | East & Southeast Asia | B | monthly_ratio_descriptor | running slightly below | running well below | NA |
| CIV | Cote D'ivoire | Sub-Saharan Africa | B | monthly_ratio_descriptor | running well below | running slightly above | NA |
| COL | Colombia | South America | B | monthly_ratio_descriptor | running slightly below | tracking near | NA |
| GRD | Grenada | Caribbean | B | monthly_ratio_descriptor | tracking near | running well above | NA |
| GUY | Guyana | South America | B | monthly_ratio_descriptor | running well above | running slightly below | NA |
| IND | India | South Asia | B | monthly_ratio_descriptor | running slightly above | running well above | NA |
| LAO | Lao People's Democratic Republic | East & Southeast Asia | B | monthly_ratio_descriptor | running well below | running slightly below | NA |
| MRT | Mauritania | Sub-Saharan Africa | B | monthly_ratio_descriptor | running well below | tracking near | NA |
| SEN | Senegal | Sub-Saharan Africa | B | monthly_ratio_descriptor | running slightly below | running well above | NA |
| VNM | Viet Nam | East & Southeast Asia | B | monthly_ratio_descriptor | running slightly above | running well above | NA |
| ECU | Ecuador | South America | C | current_season_percentile | 0 | 97.5 | 97.49 |
| GUY | Guyana | South America | C | current_season_percentile | 5.9 | 99.2 | 93.23 |
| BRA | Brazil | South America | C | current_season_percentile | 7.6 | 67.4 | 59.80 |
| BOL | Bolivia | South America | C | current_season_percentile | 47 | 76.8 | 29.81 |
| CIV | Cote D'ivoire | Sub-Saharan Africa | C | current_season_percentile | 10.8 | 40.3 | 29.48 |
| AUS | Australia | Pacific Islands | C | current_season_percentile | 21.9 | 48.1 | 26.14 |
| FJI | Fiji | Pacific Islands | C | current_season_percentile | 36.3 | 60.2 | 23.90 |
| REU | Reunion | Sub-Saharan Africa | C | current_season_percentile | 21.5 | 44.3 | 22.76 |
| VNM | Viet Nam | East & Southeast Asia | C | current_season_percentile | 65 | 84.9 | 19.92 |
| BFA | Burkina Faso | Sub-Saharan Africa | C | current_season_percentile | 64.8 | 84 | 19.21 |

### 7.2 Consolidated citation list

**Targeted news (§2):**
- [Al Jazeera — Mosquitoes swarm Khartoum as authorities step up control campaigns](https://www.aljazeera.com/news/2026/12/4/mosquitoes-swarm-khartoum-as-authorities-step-up-control-campaigns)
- [Sudan Tribune — dengue fever cases decline in Sudan's Sennar state, health ministry says](https://sudantribune.com/dengue-fever-cases-decline-in-sudans-sennar-state-health-ministry-says/)
- [WHO EMRO — Sudan Health Spotlight, August 2026](https://www.emro.who.int/images/stories/sudan/Sudan-Health-Spotlight-August-2026.pdf)
- [Kaieteur News — PAHO recommends strengthened surveillance to tackle dengue in the Americas](https://kaieteurnewsonline.com/2026/02/24/paho-recommends-strengthened-surveillance-to-tackle-dengue-in-americas)
- [The Traveler — new CDC dengue alert puts Guyana on high-risk travel map](https://www.thetraveler.org/new-cdc-dengue-alert-puts-guyana-on-high-risk-travel-map/)
- [Ministry of Health Ecuador — Gaceta ETV 45](https://www.salud.gob.ec/wp-content/uploads/2026/11/ETV_Gaceta_45.pdf)
- [GNA/Xinhua — Ecuador reports over 50,000 dengue cases, 55 deaths through Nov. 21](https://gna.org.gh/2026/12/ecuador-reports-over-50000-dengue-cases-55-deaths-through-nov-21/)
- [Primicias — 2026 es el segundo año con más casos de dengue desde 1994 en Ecuador](https://www.primicias.ec/sociedad/dengue-casos-ecuador-fenomeno-nino-ministerio-salud-135931/)
- [tchadinfos — dengue: quatre pays africains confrontés à des flambées épidémiques](https://tchadinfos.com/2026/11/02/dengue-quatre-pays-africains-confrontes-a-des-flambees-epidemiques/)
- [Sciety — preprint, sylvatic DENV-2 cluster, Kédougou/Tambacounda](https://sciety.org/articles/activity/10.64898/2026.10.19.26365950)
- [WHO EMRO — Afghanistan NDSR WER 30, 2026](https://moph.gov.af/sites/default/files/2026-09/NDSR%20WER%2030-%202026.pdf)
- [WHO EMRO — Afghanistan Outbreaks Situation report, week 48 2025](https://www.emro.who.int/images/stories/afghanistan/Afghanistan-Outbreaks-Situation-report-week-48-2025.pdf)
- [WHO WPRO — dengue surveillance update, 29 October 2026](https://cdn.who.int/media/docs/default-source/wpro---documents/emergency/surveillance/dengue/dengue_20261029.pdf)
- [Vietnam News — experts warn of erratic dengue surge across Viet Nam](https://vietnamnews.vn/society/1783239/experts-warn-of-erratic-dengue-surge-across-viet-nam.html)
- [Việt Nam News — Việt Nam records over 50,000 dengue cases as experts warn of unpredictable outbreak](https://vietnamnews.vn/society/1783268/viet-nam-records-over-50-000-dengue-cases-as-experts-warn-of-unpredictable-outbreak.html)
- [AFENET Journal — ECOWAS regional dengue/chikungunya analysis](https://afenet-journal.org/10-37432-jieph-d-25-00201/)
- [ECDC — Dengue worldwide overview](https://www.ecdc.europa.eu/en/all-topics-z/dengue/surveillance-and-disease-data/dengue-worldwide-overview)
- [Menzies School of Health Research — completion of Wolbachia mosquito release activities in Dili](https://www.menzies.edu.au/page/News_and_Events/Latest_News/MEDIA_RELEASE_Completion_of_Wolbachia_mosquito_release_activities_in_Dili/)
- [travelhealthpro.org.uk — outbreak updates](https://travelhealthpro.org.uk/updates.php?base=4999)
- [Mappr — Dengue Outbreak 2026: Cases by Country (Map)](https://www.mappr.co/dengue-outbreak-map/)
- [Band.com.br — dengue pode aumentar até 40% em 2027 com avanço do El Niño](https://www.band.com.br/nacional/brasil/dengue-pode-aumentar-ate-40-em-2027-com-avanco-do-el-nino)
- [Folha de Pernambuco — país pode chegar a 860 mil casos prováveis de dengue em 2027](https://www.folhape.com.br/noticias/pais-pode-chegar-a-860-mil-casos-provaveis-de-dengue-em-2027/522804/)

**General scan (§3):**
- [WHO SEARO epi bulletin, week 14 2026](https://cdn.who.int/media/docs/default-source/searo/whe/wherepib/2026_14_searo_epi_bulletin.pdf)
- [AsiaNews Network — Philippines' dengue surge grips provinces as cases, death toll mount](https://asianews.network/?p=318271)
- [travelhealthpro.org.uk — dengue updates (Peru)](https://travelhealthpro.org.uk/tag/dengue)
- [Healio — not just Florida, dengue surging globally too](https://www.healio.com/news/infectious-disease/20261130/not-just-florida-dengue-surging-globally-too)
- [ECDC — travel-associated dengue cases reported by place of infection](https://www.ecdc.europa.eu/en/dengue/surveillance/dengue-virus-infections-travellers)

**Scientific literature (§6):**
- [PNNL — environmental and epidemiological drivers of dengue forecasting across heterogeneous settings](https://www.pnnl.gov/publications/environmental-and-epidemiological-drivers-dengue-forecasting-across-heterogeneous)
- [PAHO — recommendations for the use of dengue vaccine in the Region of the Americas, 2026](https://www.paho.org/sites/default/files/2026/11/recommendations-use-dengue-vaccine-region-americas-2026.pdf)

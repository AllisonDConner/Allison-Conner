---
title: "Cyberattacks, Outages and IoT Growth Since ChatGPT: What the Public Numbers Show, and What They Miss"
date: 2026-12-01
period_covered: 2021–2025
companion_file: Attacks_Outages_IoT_2021-2025.xlsx
---

# Cyberattacks, Outages and IoT Growth Since ChatGPT: What the Public Numbers Show, and What They Miss

## Summary

- **Publicly reported data breaches in the US rose about 79% between 2021 and 2025.** Almost all of that increase came in a single step in 2023, the first full year after ChatGPT was released.
- **Major publicly reported IT outages stayed close to flat** over the same period, rising about 12%.
- **Connected IoT devices grew steadily** (about +73%), with no break around 2023.
- **Public figures understate the real level of attacks by a wide margin.** For ransomware, the one attack type where outsiders can see past public disclosure, only about **13–14% of attacks were publicly disclosed** in each year from 2023 to 2025.
- The timing fits the idea that something changed for attackers after late 2022. But the data can't separate AI from other causes, and the gap between reported and actual attacks has to be considered when reading any public trend.

---

## 1. The question

ChatGPT was released on **30 November 2022**, and widely available AI tools followed. That makes 2023 a possible break point, a "natural experiment": if AI made attacks cheaper or easier, attack counts should change after 2022 in ways that outages and the general growth of connected devices don't.

This analysis compares three public annual series over five years:

| Measure | What it counts | Source |
|---|---|---|
| **Disclosed attacks** | Publicly reported US data compromises (breaches, exposures and leaks), most of them caused by cyberattacks | Identity Theft Resource Center (ITRC) |
| **Reported outages** | Major IT and data-center outages reported publicly worldwide that caused significant financial loss, disruption or reputational damage | Uptime Institute |
| **IoT devices** | Active connected IoT devices worldwide | IoT Analytics |

2021 and 2022 are the "before" years; 2023, 2024 and 2025 are the "after" years.

---

## 2. The data

| Year | Period | US data compromises (ITRC) | Major public outages (Uptime) | Connected IoT devices (billions) |
|---|---|---:|---:|---:|
| 2021 | Before ChatGPT | 1,860 | 109 | 12.2 |
| 2022 | Before ChatGPT | 1,801 | 111 | 14.3 |
| 2023 | After ChatGPT | 3,205 | 110 | 16.6 |
| 2024 | After ChatGPT | 3,152 | 119 | 18.5 |
| 2025 | After ChatGPT | 3,322 | 122 | 21.1* |

\* The 2025 IoT figure is a forecast published in October 2025, based on data from the first half of the year.

### Rescaled so that 2021 = 100

The three series are measured in different units. Rescaling each one so that its 2021 value equals 100 puts them on one scale.

| Year | Data compromises | Major outages | IoT devices |
|---|---:|---:|---:|
| 2021 | 100 | 100 | 100 |
| 2022 | 97 | 102 | 117 |
| 2023 | **172** | 101 | 136 |
| 2024 | 169 | 109 | 152 |
| 2025 | 179 | 112 | 173 |

### Growth before and after

| | Data compromises | Major outages | IoT devices |
|---|---:|---:|---:|
| Before: change from 2021 to 2022 | −3.2% | +1.8% | +17.2% |
| After: average annual growth, 2022 to 2025 | +22.6% | +3.2% | +13.8% |
| Whole period: total change, 2021 to 2025 | **+78.6%** | +11.9% | +73.0% |

The "after" figure for data compromises averages a single large jump (+78% from 2022 to 2023) across three years. In reality the series stepped up once and then stayed at the new level; it did not climb smoothly.

---

## 3. What the comparison suggests

**Breaches moved and the other two didn't.** Data compromises went down slightly from 2021 to 2022, then nearly doubled in 2023 and stayed at that level. Outages barely moved. IoT growth, which could plausibly push both attacks and outages up just by enlarging what can be attacked, kept the same steady pace before and after 2022.

The timing therefore fits a change in attacks that happened after 2022 and wasn't driven by growth in connected devices or by a general rise in outages. **It does not show that AI caused the change.** Several other things happened in 2023:

- **MOVEit.** A mass exploitation of the MOVEit file-transfer software in 2023 produced a large number of breach notices on its own.
- **Disclosure rules.** US Securities and Exchange Commission rules requiring listed companies to disclose material cyber incidents took effect in December 2023.
- **Counting method.** ITRC counts each event by the date it was entered into its database, not the date it happened.
- **Missing detail.** Breach notices increasingly leave out how the breach happened. ITRC reports that almost all notices included a root cause in 2020, compared with about 30% in 2025. That makes it hard to test from public data whether AI-assisted methods such as phishing are behind the increase.

---

## 4. Reported vs. actual: how big is the gap?

Cybersecurity researchers treat publicly reported figures as the visible minority of what actually happens. The evidence comes from several directions.

**Academic research.** Studies describe under-reporting of cyber incidents as a well-established problem. Organisations have reputational and financial reasons not to go public, especially when no protected personal data was involved.

**Surveys of organisations.** The UK government's *Cyber Security Breaches Survey 2025* found that 43% of UK businesses (about 612,000) identified a breach or attack in the previous 12 months, mostly phishing. In a 2023 Keeper Security survey of IT and security leaders, nearly half said incidents had been kept from the appropriate authorities, mainly out of fear of repercussions or damage to the brand.

**Ransomware leak sites.** Ransomware groups often post the names of victims on dark-web "leak sites" to pressure them into paying. Comparing those listings with public disclosures gives a lower-bound estimate of how much goes unreported.

### Ransomware: disclosed attacks vs. victims named on leak sites (worldwide)

| Year | Publicly disclosed attacks (BlackFog) | Victims named on leak sites (Ransomware.live) | Leak-site victims per disclosed attack |
|---|---:|---:|---:|
| 2021 | n/a | 1,775 | — |
| 2022 | 375† | 2,837 | 7.6× |
| 2023 | 630 | 5,336 | 8.5× |
| 2024 | 789 | 6,129 | 7.8× |
| 2025 | 1,174 | 8,159 | 6.9× |

† Worked out from BlackFog's statement that 2023's total was 68% higher than 2022's.

### Ransomware: share of attacks publicly disclosed (BlackFog, same method for both columns)

| Year | Disclosed | Undisclosed (leak sites only) | % disclosed |
|---|---:|---:|---:|
| 2023 | 630 | 4,094‡ | 13% |
| 2024 | 789 | 5,159 | 13% |
| 2025 | 1,174 | 7,079 | 14% |

‡ Worked out from BlackFog's statement that 2024's total was 26% higher than 2023's.

### The iceberg: different ways of counting (2025)

| Measure | Count | Scope |
|---|---:|---|
| Publicly disclosed ransomware attacks | 1,174 | Worldwide; reported in news or official disclosures |
| Publicly reported US data compromises | 3,322 | US; legally required and voluntary breach notices |
| Ransomware victims named on leak sites | 8,159 | Worldwide; claimed by criminal groups, not verified |
| UK businesses that identified a breach or attack | ~612,000 | UK; survey estimate, includes phishing attempts |

These measures cover different countries and different things, so they can't be compared one-to-one. What they show is the shape: each wider way of counting picks up many times more incidents.

Leak-site figures are themselves incomplete and unreliable. Many victims restore their systems quietly and never get listed, and some ransomware groups don't run a leak site at all. Others exaggerate, reuse old data or rename themselves. Treat leak-site counts as a rough lower bound, not a verified total.

---

## 5. What the gap means for the before-and-after comparison

- **A gap that stays the same doesn't break the comparison.** If roughly the same share of attacks were disclosed every year, a jump in reported attacks would reflect a real jump in attacks. For ransomware, the disclosed share held at about 13–14% from 2023 to 2025.
- **A gap that changes over time does break it.** New disclosure rules, changes in how breaches are reported, or shifts in how trackers count can move reported totals with no change in actual attacks.
- **There is no "before" figure for the disclosure gap.** BlackFog began tracking undisclosed attacks only in 2023, so it is unknown whether the gap was the same in 2021–2022.

**Overall:** public data supports a real, lasting increase in attacks beginning in 2023 that outage counts and IoT growth don't explain. Public data alone can't attribute that increase to AI. A stronger test would need data that doesn't depend on disclosure, such as incident-response or insurance-claim records, or breach notices that identify how each attack was carried out.

---

## 6. Caveats

1. **Different coverage.** Breach counts are US-only; outage, IoT and leak-site figures are worldwide. Treat comparisons as matching trend shapes, not as estimates of cause and effect.
2. **Major outages only.** Uptime's series counts major, publicly reported outages. Uptime says the figures don't necessarily represent the underlying number of outages, and they mostly exclude cyber breaches unless a service was fully interrupted.
3. **Revised figures.** ITRC has revised several totals: 2021 from 1,862 to 1,860, 2022 from 1,802 to 1,801, 2023 to 3,203 in a later report, and 2024 from 3,158 to 3,152. This article uses the audited or most recent figures.
4. **Estimates, not counts.** IoT device numbers are industry estimates that change with each edition; 2025 is a forecast.
5. **Worked-out values.** Two ransomware values (2022 disclosed, 2023 undisclosed) were calculated from the year-on-year percentages BlackFog published. BlackFog's 2021 disclosed total was not found.
6. **Outage data considered but not used.** ThousandEyes publishes weekly counts of network outages but no consistent annual totals, so it was not used.

---

## Sources

**Data compromises (ITRC)**
- ITRC, *2023 Annual Data Breach Report* (audited 2021–2023 figures): https://www.idtheftcenter.org/wp-content/uploads/2024/01/ITRC_2023-Annual-Data-Breach-Report.pdf
- ITRC, *2025 Annual Data Breach Report*, as reported by eDiscovery Today (2024 and 2025 figures; +79% over five years): https://ediscoverytoday.com/2026/01/29/79-percent-jump-in-data-compromises-over-five-years-reports-itrc-cybersecurity-trends/
- Root-cause reporting trend (HIPAA Journal, citing ITRC): https://www.hipaajournal.com/?p=53646

**Outages (Uptime Institute)**
- Uptime Institute, *Annual Outage Analysis 2026*, Table 3: https://datacenter.uptimeinstitute.com/rs/711-RIA-145/images/2026.AnnualOutageAnalysis.pdf

**IoT devices (IoT Analytics)**
- 2021: https://iot-analytics.com/number-connected-iot-devices-2022/
- 2022: https://iot-analytics.com/number-connected-iot-devices-2023
- 2023: https://iot-analytics.com/number-of-connected-iot-devices/
- 2024–2025: https://iot-analytics.com/number-connected-iot-devices/

**Under-reporting and the disclosure gap**
- BlackFog, *2023 State of Ransomware Report*: https://www.blackfog.com/2023-ransomware-attack-report/
- BlackFog, *2024 State of Ransomware Annual Report*: https://privacy.blackfog.com/wp-content/uploads/2025/02/2024-State-of-Ransomware-Annual-Report_v1.pdf
- BlackFog, *2025 State of Ransomware Annual Report*: https://privacy.blackfog.com/wp-content/uploads/2026/02/2025-State-of-Ransomware-Annual-Report.pdf
- Ransomware.live, 2021 statistics: https://www.ransomware.live/stats/2021
- Ransomware.live, 2022 statistics: https://www.ransomware.live/stats/2022
- Emsisoft, *The State of Ransomware in the U.S.: Report and Statistics 2025* (leak-site victim counts for 2023–2025 from Ransomware.live): https://www.emsisoft.com/en/blog/?p=47215
- UK Department for Science, Innovation and Technology, *Cyber Security Breaches Survey 2025*: https://www.gov.uk/government/statistics/cyber-security-breaches-survey-2025/cyber-security-breaches-survey-2025
- Sangari, Dallal & Whitman, "Modeling Under-Reporting in Cyber Incidents," *Risks* 10(11), 2022: https://doi.org/10.3390/risks10110200
- Keeper Security survey on incident reporting, via Infosecurity Magazine: https://www.infosecurity-magazine.com/news/half-cyberattacks-go-unreported/
- Leak-site data caveats (GovInfoSecurity): https://www.govinfosecurity.com/ransomware-no-decline-in-victims-posted-to-data-leak-sites-a-17719

---

*Companion workbook: `Attacks_Outages_IoT_2021-2025.xlsx` contains the data above as formulas, the charts, and notes on revised and worked-out figures.*

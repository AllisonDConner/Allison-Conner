# Attacks, outages and IoT devices, 2021–2025: data, figures and sources

Data behind the figures in *Cheap Attacks, Endless Targets: AI, the Internet of Things, and the Case for Air-Gapping Critical Controls*. Exported from the workbook `Attacks_Outages_IoT_2021-2025 with paper figures.xlsx`; the workbook holds the live formulas and editable charts.

**Contents:** [1. Attacks vs. outages vs. IoT devices](#1-disclosed-attacks-vs-reported-outages-vs-iot-devices-20212025-figure-2) · [2. Disclosure gap](#2-the-disclosure-gap-figure-4) · [3. IoT attacks (SonicWall)](#3-iot-attacks-vs-connected-iot-devices-figure-3) · [4. Supply model](#4-the-market-for-cyberattacks-on-connected-devices-figure-1) · [5. Sources](#5-sources) · [6. Caveats](#6-caveats)

## 1. Disclosed attacks vs. reported outages vs. IoT devices, 2021–2025 (Figure 2)

ChatGPT was released 30 Nov 2022, so 2021–2022 are 'before' years and 2023–2025 are 'after' years (shaded).

![Figure 2. Disclosed attacks vs. reported outages vs. IoT devices, 2021–2025](figures/figure2-attacks-outages-iot.png)

### Raw annual figures

| Year | Period | Publicly reported data compromises (US, ITRC) | Publicly reported major IT outages (global, Uptime) | Connected IoT devices (global, billions, IoT Analytics) |
|---|---|---|---|---|
| 2021 | Pre-ChatGPT | 1,860 | 109 | 12.2 |
| 2022 | Pre-ChatGPT | 1,801 | 111 | 14.3 |
| 2023 | Post-ChatGPT | 3,205 | 110 | 16.6 |
| 2024 | Post-ChatGPT | 3,152 | 119 | 18.5 |
| 2025 | Post-ChatGPT | 3,322 | 122 | 21.1 |

### Indexed (2021 = 100)

| Year | Period | Data compromises | Major outages | IoT devices |
|---|---|---|---|---|
| 2021 | Pre-ChatGPT | 100 | 100 | 100 |
| 2022 | Pre-ChatGPT | 97 | 102 | 117 |
| 2023 | Post-ChatGPT | 172 | 101 | 136 |
| 2024 | Post-ChatGPT | 169 | 109 | 152 |
| 2025 | Post-ChatGPT | 179 | 112 | 173 |

### Before vs. after: average annual growth

| Measure | Data compromises | Major outages | IoT devices |
|---|---|---|---|
| Pre: 2021→2022 change | -3.2% | 1.8% | 17.2% |
| Post: 2022→2025 CAGR | 22.6% | 3.2% | 13.8% |
| Whole period: 2021→2025 total change | 78.6% | 11.9% | 73.0% |

*Note: the 2022→2023 jump in data compromises (+78%) is a single-year step, not a smooth trend; the CAGR spreads it across three years.*

## 2. The disclosure gap (Figure 4)

Ransomware is the one attack type where researchers can see beyond public disclosures: criminal groups name victims on dark-web 'leak sites' to pressure them to pay. Comparing leak-site listings with public disclosures gives a lower-bound estimate of the gap.

![Figure 4. The disclosure gap](figures/figure4-disclosure-gap.png)

### A. Publicly disclosed ransomware attacks vs. victims named on leak sites (global)

| Year | Publicly disclosed attacks (BlackFog) | Victims named on leak sites (Ransomware.live) | Leak-site victims per disclosed attack |
|---|---|---|---|
| 2021 | n/a | 1,775 |  |
| 2022 | 375 | 2,837 | 7.6x |
| 2023 | 630 | 5,336 | 8.5x |
| 2024 | 789 | 6,129 | 7.8x |
| 2025 | 1,174 | 8,159 | 6.9x |

### B. Share of ransomware attacks publicly disclosed

| Year | Disclosed | Undisclosed (leak sites only) | Total | % disclosed | % undisclosed |
|---|---|---|---|---|---|
| 2023 | 630 | 4,094 | 4,724 | 13% | 87% |
| 2024 | 789 | 5,159 | 5,948 | 13% | 87% |
| 2025 | 1,174 | 7,079 | 8,253 | 14% | 86% |

### C. The iceberg: different ways of counting attacks

| Measure | Count | Scope / what it counts |
|---|---|---|
| Publicly disclosed ransomware attacks, 2025 | 1,174 | Global; attacks reported in news or official disclosures (BlackFog) |
| US data compromises publicly reported, 2025 | 3,322 | US; legally mandated & voluntary breach notices (ITRC); the series in section 1 |
| Ransomware victims named on leak sites, 2025 | 8,159 | Global; claimed by criminal groups, unverified (Ransomware.live) |
| UK businesses that identified a breach or attack in the past year | 612,000 | UK only; survey-based estimate, includes phishing attempts (UK Cyber Security Breaches Survey 2025) |

*These measures cover different places and different things, so they are not directly comparable; the chart uses a log scale to show orders of magnitude. The point is the shape: each wider net catches many times more.*

## 3. IoT attacks vs. connected IoT devices (Figure 3)

SonicWall changed its counting method between annual reports, so its raw totals are not comparable across years. The attack index chains the year-over-year changes SonicWall reported in each report (each like-for-like within that report).

![Figure 3. IoT attacks vs. connected IoT devices, 2021–2025](figures/figure3-iot-attacks-sonicwall.png)

### Inputs

| Year | Period | IoT attacks: change vs. prior year (SonicWall) | IoT attack count as reported that year (millions, SonicWall) | Connected IoT devices (billions, IoT Analytics) |
|---|---|---|---|---|
| 2021 | Pre-ChatGPT | 6% | 60.1 | 12.2 |
| 2022 | Pre-ChatGPT | 87% | 112.3 | 14.3 |
| 2023 | Post-ChatGPT | 15% | n/a | 16.6 |
| 2024 | Post-ChatGPT | 124% | n/a | 18.5 |
| 2025 | Post-ChatGPT | 11% | 609.9 | 21.1 |

Notes: SonicWall's 2024 report labels the 2023 category "IoT exploit." The 2025 count (609.9 million) comes from SonicWall's 2026 report and implies a 2024 base of about 549 million under its newer method, which is why the index uses reported percentage changes rather than raw counts.

### Indexed (2021 = 100) and annual growth

| Year | Period | IoT attacks index | IoT devices index | Attacks per device index | IoT attacks growth | IoT devices growth |
|---|---|---|---|---|---|---|
| 2021 | Pre-ChatGPT | 100 | 100 | 100 | 6% | 8% |
| 2022 | Pre-ChatGPT | 187 | 117 | 160 | 87% | 17% |
| 2023 | Post-ChatGPT | 215 | 136 | 158 | 15% | 16% |
| 2024 | Post-ChatGPT | 482 | 152 | 318 | 124% | 11% |
| 2025 | Post-ChatGPT | 535 | 173 | 309 | 11% | 14% |

*Reading: attacks rose about 435% while devices rose about 73%, so attacks per device roughly tripled. The largest jumps came in 2022 (before ChatGPT) and 2024; in 2025 attack growth fell below device growth.*

## 4. The market for cyberattacks on connected devices (Figure 1)

Conceptual model, not data. Curves are illustrative functions chosen to show shape; in the workbook, change the parameters to see how the number of attacks shifts with the reachable-device limit.

![Figure 1. The market for cyberattacks on connected devices](figures/figure1-supply-model.png)

### Parameters (illustrative)

| Parameter | Value | Meaning |
|---|---|---|
| Payoff scale | 9.50 | Expected payoff per target at Q = 0, before the floor |
| Payoff decay | 0.28 | How fast payoff falls as attackers move to lower-value targets |
| Payoff floor | 0.20 | Minimum payoff per target |
| Pre-AI cost intercept | 1.00 | Marginal cost of the first attack before AI |
| Pre-AI cost slope | 0.75 | How fast marginal cost rose with each extra target |
| Pre-AI cost curvature | 1.60 | Exponent on Q for pre-AI marginal cost |
| AI-era marginal cost | 0.45 | Near-zero, roughly constant cost per extra target |
| Reachable devices: air gap | 4.00 | N_gap |
| Reachable devices: today | 6.20 | N_today |
| Reachable devices: future IoT growth | 8.80 | N_future |

### Curves (every second point shown)

| Q (attacks) | Expected payoff per target | Marginal cost before AI |
|---|---|---|
| 0.00 | 9.70 | 1.00 |
| 0.50 | 8.46 | 1.25 |
| 1.00 | 7.38 | 1.75 |
| 1.50 | 6.44 | 2.43 |
| 2.00 | 5.63 | 3.27 |
| 2.50 | 4.92 | 4.25 |
| 3.00 | 4.30 | 5.35 |
| 3.50 | 3.77 | 6.57 |
| 4.00 | 3.30 | 7.89 |
| 4.50 | 2.89 | 9.32 |
| 5.00 | 2.54 |  |
| 5.50 | 2.24 |  |
| 6.00 | 1.97 |  |
| 6.50 | 1.74 |  |
| 7.00 | 1.54 |  |
| 7.50 | 1.36 |  |
| 8.00 | 1.21 |  |
| 8.50 | 1.08 |  |
| 9.00 | 0.96 |  |
| 9.50 | 0.86 |  |
| 10.00 | 0.78 |  |

Marginal cost before AI is shown only up to Q = 4.5, where it leaves the chart.

### Supply with AI: flat near-zero cost up to the reachable-device limit, then vertical

| Q: today | Cost: today | Q: future IoT | Cost: future IoT | Q: air gap | Cost: air gap |
|---|---|---|---|---|---|
| 0.00 | 0.45 | 0.00 | 0.45 | 0.00 | 0.45 |
| 6.20 | 0.45 | 8.80 | 0.45 | 4.00 | 0.45 |
| 6.20 | 10.00 | 8.80 | 10.00 | 4.00 | 10.00 |

### Equilibrium number of attacks

| Case | Q* | Note |
|---|---|---|
| With AI, today | 6.2 | Payoff at N_today exceeds the near-zero cost, so the device limit binds |
| With AI, future IoT growth | 8.8 | Limit moves right; more attacks |
| With AI, air-gapped controls | 4.0 | Limit moves left; fewer attacks even though cost stays near zero |

Check: payoff at N_today minus AI-era cost = 1.42 (must be above zero for the device limit to bind).

## 5. Sources

### Figures 2 and 4

| Measure | Source | What it counts |
|---|---|---|
| Data compromises 2021–2023 | [ITRC, 2023 Annual Data Breach Report (audited figures: 2021 = 1,860; 2022 = 1,801; 2023 = 3,205)](https://www.idtheftcenter.org/wp-content/uploads/2024/01/ITRC_2023-Annual-Data-Breach-Report.pdf) | Publicly reported US data compromises (breaches, exposures, leaks); most are cyberattacks |
| Data compromises 2024–2025 | [ITRC, 2025 Annual Data Breach Report (2024 = 3,152; 2025 = 3,322), as reported by eDiscovery Today, Jan 2026](https://ediscoverytoday.com/2026/01/29/79-percent-jump-in-data-compromises-over-five-years-reports-itrc-cybersecurity-trends/) | As above |
| Major outages 2021–2025 | [Uptime Institute, Annual Outage Analysis 2026, Table 3 (publicly reported outages tracked by Uptime)](https://datacenter.uptimeinstitute.com/rs/711-RIA-145/images/2026.AnnualOutageAnalysis.pdf) | Global IT/data-center outages reported publicly that caused significant monetary loss, disruption or reputational damage |
| IoT devices 2021 | [IoT Analytics, State of IoT (May 2022)](https://iot-analytics.com/number-connected-iot-devices-2022/) | Active connected IoT endpoints, global |
| IoT devices 2022 | [IoT Analytics, State of IoT Spring 2023](https://iot-analytics.com/number-connected-iot-devices-2023) | As above |
| IoT devices 2023 | [IoT Analytics, State of IoT Summer 2024](https://iot-analytics.com/number-of-connected-iot-devices/) | As above |
| IoT devices 2024–2025 | [IoT Analytics, State of IoT Fall 2025 (2025 is a forecast)](https://iot-analytics.com/number-connected-iot-devices/) | As above |
| Cross-check, 2021–2024 compromises | [Statista series from ITRC (pre-audit: 1,862 / 1,802 / 3,205 / 3,158)](https://www.statista.com/statistics/273550/data-breaches-recorded-in-the-united-states-by-number-of-breaches-and-records-exposed/) | — |
| Disclosed ransomware 2023 | [BlackFog, 2023 State of Ransomware Report (630 disclosed; +68% vs 2022)](https://www.blackfog.com/2023-ransomware-attack-report/) | Publicly disclosed ransomware attacks, global |
| Disclosed/undisclosed ransomware 2024 | [BlackFog, 2024 State of Ransomware Annual Report (789 disclosed; 5,159 undisclosed; +25% / +26% YoY)](https://privacy.blackfog.com/wp-content/uploads/2025/02/2024-State-of-Ransomware-Annual-Report_v1.pdf) | Undisclosed = victims named on leak sites with no public disclosure |
| Disclosed/undisclosed ransomware 2025 | [BlackFog, 2025 State of Ransomware Annual Report (1,174 disclosed; 7,079 undisclosed; 86% undisclosed)](https://privacy.blackfog.com/wp-content/uploads/2026/02/2025-State-of-Ransomware-Annual-Report.pdf) | As above |
| Leak-site victims 2021, 2022 | [Ransomware.live yearly statistics (1,775; 2,837)](https://www.ransomware.live/stats/2022) | Victims claimed on ransomware leak sites, global |
| Leak-site victims 2023–2025 | [Emsisoft, State of Ransomware 2025, citing Ransomware.live (5,336; 6,129; 8,159)](https://www.emsisoft.com/en/blog/?p=47215) | As above |
| UK breach prevalence | [DSIT, Cyber Security Breaches Survey 2025 (43% of businesses ≈ 612,000)](https://www.gov.uk/government/statistics/cyber-security-breaches-survey-2025/cyber-security-breaches-survey-2025) | UK survey estimate of businesses identifying any breach or attack |

### Figures 1 and 3, and paper text

| Measure | Source | What it counts |
|---|---|---|
| IoT attacks 2021 | [SonicWall, 2022 Cyber Threat Report press release, Feb 17, 2022 (IoT malware +6% to 60.1 million)](https://www.sonicwall.com/news/sonicwall-threat-intelligence-confirms-alarming-surge-in-ransomware-malicious-cyberattacks-as-threats-double-in-2021/) | IoT malware attacks recorded by SonicWall sensors, global |
| IoT attacks 2022 | [SonicWall, 2023 Cyber Threat Report press release, Feb 28, 2023 (IoT malware +87% to 112.3 million)](https://www.sonicwall.com/news/2023-sonicwall-cyber-threat-report-casts-new-light-on-shifting-front-lines-threat-actor-behavior/) | As above |
| IoT attacks 2023 | [SonicWall, 2024 Cyber Threat Report press release, Feb 21, 2024 (IoT exploit +15%)](https://www.sonicwall.com/news/sonicwall-threat-data-exposes-depths-of-cyberattacks-propels-the-need-for-managed-service-providers-msps) | As above; category labeled "IoT exploit" in this report |
| IoT attacks 2024 | [SonicWall, 2025 Cyber Threat Report press release, Feb 25, 2025 (IoT attacks +124%)](https://www.sonicwall.com/news/threat-actors-are-moving-faster-than-ever-sonicwall-warns-smbs-and-highlights-the-importance-of-not-fighting-alone) | As above |
| IoT attacks 2025 | [SonicWall, 2026 Cyber Protect Report, as summarized on SonicWall blog (609.9 million, +11%)](https://www.sonicwall.com/blog/from-threat-report-to-protect-report-what-the-2026-sonicwall-cyber-protect-report-means-for-smbs-and-the-partners-who-protect-them) | As above; counting method differs from earlier reports |
| IoT device growth 2021 | [IoT Analytics, State of IoT (May 2022): connections grew 8% in 2021 to 12.2 billion](https://iot-analytics.com/number-connected-iot-devices-2022/) | Used only for the 2021 growth bar |
| Supply Model curves | No external data. Illustrative functions built for the paper’s argument | Conceptual: shape of supply and payoff curves, not measured values |
| Short-range IoT devices (paper text) | [Statista, from DataReportal / We Are Social / Meltwater (17.4 billion as of Oct 2025)](https://www.statista.com/statistics/1559435/connected-devices-worldwide) | Cited in the paper’s Economics section, not charted |

## 6. Caveats

1. Different scopes: compromises are US-only; outages and IoT are global. Treat the comparison as trend shape, not a causal estimate.

2. Uptime's series counts only major, publicly reported outages and, per Uptime, does not necessarily represent the underlying number of outages. It also mostly excludes cyber breaches unless they cause a full service interruption.

3. ITRC counts events by the date they were entered in its database, not when they occurred. Reporting rules and disclosure behaviour (e.g. SEC cyber-disclosure rules from Dec 2023) also shift counts.

4. IoT counts are vendor estimates, revised in each edition; the figures shown are the ones published for each year. 2025 is a forecast.

5. The jump in data compromises lands in 2023, the first full year after ChatGPT, but outages stayed nearly flat and IoT kept growing steadily. That timing fits a post-2022 shift in attacks, but on its own it can't separate AI from other drivers, such as the 2023 MOVEit mass-exploitation campaign.

6. Disclosure gap (section 2): leak-site counts are claims by criminals. Some are exaggerated, recycled or rebranded, and many victims never appear on one at all. Treat them as a rough lower bound on actual attacks, not a verified count.

7. ThousandEyes weekly network-outage counts were considered but not used: it does not publish consistent annual totals.

8. IoT attacks (section 3): SonicWall changed its counting method between reports, so only its reported year-over-year changes are used, chained into an index. Raw counts are shown for reference only.

9. Supply model (section 4): a teaching diagram. Its numbers are illustrative and should not be cited as measurements.

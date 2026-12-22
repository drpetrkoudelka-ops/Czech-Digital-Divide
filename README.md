# Czech Digital Divide

**Internet performance and economic prosperity across eight Czech NUTS 2 regions, 2022–2024**  
Power BI project for the ENGETO Data Academy

[Download the Power BI report with data](https://github.com/drpetrkoudelka-ops/Czech-Digital-Divide/raw/refs/heads/main/Czech-Digital-Divide.pbix) · [Power BI source project](Digital.zip) · [Data preparation and analysis scripts](Scripts.zip)

Do regions with higher incomes, greater economic output or higher employment also record faster internet speeds? The report focuses on tests whose reported location is **within 15 metres of a registered address point**. It compares LAN / Ethernet and mobile tests. The results describe this sample only.

[Build the five pages manually in Power BI Desktop](BUILD.md) · [Download the eight aggregate CSV tables](Tables.zip)

## Quarterly findings

**Download speed peaked in Q4 2024 at 45.39 Mbps.** After falling from 39.75 Mbps in Q1 to 37.26 Mbps in Q3, it rose by 8.13 Mbps (21.8%) in Q4. Compared with Q4 2023, download rose by 31.4% and upload rose from 16.15 to 19.87 Mbps. Latency increased slightly from 20.00 to 20.55 ms. Faster transfers did not coincide with a shorter delay in this comparison.

| Quarter | Tests | Download (Mbps) | Upload (Mbps) | Latency (ms) | LAN download (Mbps) | Mobile download (Mbps) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2022 Q1 | 34,689 | 27.63 | 11.24 | 16.10 | 27.63 | — |
| 2022 Q2 | 24,139 | 30.58 | 12.05 | 16.85 | 30.58 | — |
| 2022 Q3 | 23,330 | 27.25 | 11.15 | 17.35 | 27.25 | — |
| 2022 Q4 | 36,353 | 30.19 | 11.86 | 20.60 | 31.33 | 20.41 |
| 2023 Q1 | 41,964 | 34.38 | 14.47 | 20.40 | 35.33 | 23.85 |
| 2023 Q2 | 33,190 | 35.04 | 14.27 | 20.45 | 35.55 | 25.25 |
| 2023 Q3 | 34,009 | 36.75 | 14.10 | 21.10 | 38.61 | 29.35 |
| 2023 Q4 | 38,070 | 34.54 | 16.15 | 20.00 | 35.48 | 30.03 |
| 2024 Q1 | 43,598 | 39.75 | 17.98 | 19.70 | 42.65 | 26.74 |
| 2024 Q2 | 35,890 | 38.99 | 16.70 | 20.55 | 41.38 | 29.18 |
| 2024 Q3 | 37,962 | 37.26 | 17.89 | 20.55 | 40.31 | 23.69 |
| 2024 Q4 | 45,606 | 45.39 | 19.87 | 20.55 | 46.87 | 34.18 |

The table uses the **median of eight regional medians** for each metric and the sum of eligible tests for counts. Within each region, quarterly medians come directly from individual tests in the three calendar months. Combined results pool LAN and mobile tests before taking the regional median. The final two columns separate the connections. A dash means no eligible tests.

Both connection types rebounded in Q4 2024. From Q3 to Q4, mobile download rose from 23.69 to 34.18 Mbps, while LAN rose from 40.31 to 46.87 Mbps. The sample also grew from 37,962 to 45,606 tests. Voluntary participation and the mix of locations and devices can change. One strong quarter cannot establish a lasting improvement or a seasonal pattern. Mobile results for Q4 2022 come almost entirely from December (9,258 of 9,259 tests). Use 2023 onward for full-quarter mobile comparisons.

### Which regions improved in Q4?

Seven of the eight NUTS 2 regions recorded a higher median download speed in Q4 2024 than in Q4 2023. Central Moravia was the exception. Moravia-Silesia and Northwest ranked second and third in Q4 2024, while Central Bohemia ranked sixth despite its high disposable income.

| Region | Q4 2023 (Mbps) | Q4 2024 (Mbps) | Year-on-year change |
| --- | ---: | ---: | ---: |
| Prague | 55.20 | 88.04 | +59.5% |
| Moravia-Silesia | 48.40 | 60.82 | +25.7% |
| Northwest | 33.73 | 50.09 | +48.5% |
| Southeast | 35.35 | 48.33 | +36.7% |
| Northeast | 28.86 | 42.45 | +47.1% |
| Central Bohemia | 27.27 | 36.09 | +32.3% |
| Central Moravia | 42.12 | 34.39 | -18.4% |
| Southwest | 28.20 | 32.47 | +15.1% |

### Does the link with prosperity hold in every quarter?

**Prague changes the sign of the GDP correlation in all 12 quarters.** Across eight regions the association was consistently positive. Among the seven regions outside Prague, it was consistently negative. Disposable income followed the same pattern. Employment outside Prague had a positive correlation only in Q2 2023, and it was close to zero (+0.04).

Each cell is a Pearson correlation across regions. Each region’s quarterly median download speed (LAN and mobile combined) is paired with its **annual** GDP per capita, household disposable income per capita in PPS, or employment rate for ages 20–64. The columns marked 8 include Prague and those marked 7 exclude it. Each region has equal weight.

| Quarter | GDP · 8 | GDP · 7 | Income · 8 | Income · 7 | Employment · 8 | Employment · 7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2022 Q1 | +0.92 | -0.40 | +0.74 | -0.60 | +0.39 | -0.78 |
| 2022 Q2 | +0.44 | -0.78 | +0.25 | -0.54 | +0.14 | -0.29 |
| 2022 Q3 | +0.86 | -0.64 | +0.68 | -0.57 | +0.41 | -0.45 |
| 2022 Q4 | +0.87 | -0.58 | +0.67 | -0.64 | +0.44 | -0.40 |
| 2023 Q1 | +0.71 | -0.13 | +0.50 | -0.44 | +0.27 | -0.51 |
| 2023 Q2 | +0.94 | -0.12 | +0.78 | -0.40 | +0.68 | +0.04 |
| 2023 Q3 | +0.81 | -0.44 | +0.59 | -0.64 | +0.38 | -0.58 |
| 2023 Q4 | +0.66 | -0.31 | +0.43 | -0.53 | +0.08 | -0.81 |
| 2024 Q1 | +0.90 | -0.30 | +0.75 | -0.55 | +0.46 | -0.50 |
| 2024 Q2 | +0.92 | -0.42 | +0.78 | -0.58 | +0.47 | -0.60 |
| 2024 Q3 | +0.87 | -0.15 | +0.71 | -0.50 | +0.39 | -0.52 |
| 2024 Q4 | +0.81 | -0.37 | +0.66 | -0.49 | +0.26 | -0.73 |

The same annual economic observation appears in four comparisons. The 12 quarters reuse the same regions and are statistically dependent. These results describe how the regional ranking of speeds relates to economic levels. They cannot establish that faster connections raise GDP, that lower income improves speeds, or that subsidies caused the observed changes. Run `python scripts/quarterly.py` after data preparation to reproduce both quarterly tables of metrics and correlations. The Relationships page retains annual comparisons.

### Could public broadband investment help explain the pattern?

The Czech Ministry of Industry and Trade (MPO) targeted underserved locations, including sparsely populated areas where commercial investment was less attractive. Its [second OP PIK high-speed internet call](https://mpo.gov.cz/cz/podnikani/dotace-a-podpora-podnikani/oppik-2014-2020/aktualni-informace/vyhlaseni-ii--vyzvy-programu-podpory-vysokorychlostni-internet--243493/) identified eligible areas and addresses after public consultation. Subsidised next-generation access (NGA) networks could therefore improve speeds in some lower-income areas. Investment locations cannot be inferred from regional income alone.

- Open the [BCO Czech Republic funding map](https://bcocz.maps.arcgis.com/apps/instant/sidebar/index.html?appid=b0a9566bbc624f2f873532176c5b9bf6). Inspect fixed-network projects and supported addresses separately from mobile projects, eligible areas and unrealised projects. Check the project status before interpreting the map.
- The [BCO project register](https://www.bconetwork.cz/cz/dotacni-projekty/259/) covers OP PIK, NPO and OP TAK. Its [workbook dated 13 October 2026](https://www.bconetwork.cz/ke-stazeni/VO/VO-nabidka-za-projekty_stav%20k%20202610.xlsx) includes RÚIAN address IDs, settlement unit codes, project IDs, technologies and dates. Some dates are forecasts or cover only part of a settlement unit. The register postdates the study period.

For the OP PIK calls II and IV, the workbook lists **18,251 distinct address IDs with a 2023 date**. Most entries during the study period fall in that year. The dates do not establish when individual households connected.

| Year in the BCO register | Address rows | Distinct address IDs | Distinct project IDs |
| --- | ---: | ---: | ---: |
| 2022 | 157 | 157 | 2 |
| 2023 | 18,251 | 18,251 | 43 |
| 2024 | 78 | 73 | 2 |

To reproduce the counts, use the workbook's second sheet. Filter column D to OP PIK calls II and IV, group column H by calendar year and restrict it to 2022–2024. Count rows and distinct values in columns A (address) and E (project) within each year. An ID may appear in multiple years. The 2024 total illustrates why counting rows can overstate the number of addresses. The Q4 2024 increase cannot be attributed to these projects on the basis of register dates alone.

### NPO case study — Central Moravia, Q4 2024

**The network went live during the study period. It is not possible to determine from the available tests whether the rollout affected local speeds or by how much.** The Czech National Recovery Plan (NPO) funded a very high capacity network (VHCN) in intervention area NIO13. [Sprintel's project information](https://sprintel.cz/sprintel-cz/internet/dotace-2023-2025/ostatni-informace/) identifies project `CZ.31.1.0/0.0/0.0/22_011/0004147`. Its [completion record](https://sprintel.cz/sprintel-cz/internet/dotace-2023-2025/stav-realizaceprojektu/) confirms two launch dates. The figures below describe addresses listed for connection. Household subscription counts are unknown.

| Launch date | Localities and listed addresses | Total |
| --- | --- | ---: |
| 1 November 2024 | Čechůvky (55), Kraličky (39), Klopotovice (102), Ivaň (1), Lobodice (257) | 454 |
| 1 December 2024 | Ondratice (161), Sněhotice and nearby Brodek u Prostějova (58) | 219 |
| Both phases | NIO13 | **673** |

**Why the address counts differ.** The [operator's separate inventory](https://sprintel.cz/adresy_dotace.xls) has 768 NIO13 rows, including 63 without a RÚIAN ID. A match was found for 703 of the 705 unique numeric IDs in the December 2024 RÚIAN snapshot. Of those, 700 also appeared under the same project in the BCO workbook. From the later records alone, it is not possible to reconstruct the exact list of addresses where service was available on each launch date. The total of 673 comes from the operator’s figures for the two rollout phases. The matched address points serve only for the proximity check. No address IDs or coordinates are included in this repository.

**Local check.** Each eligible 2024 NetTest observation was matched to the nearest of the 703 listed points. Only matches within 15 m of a point also listed by BCO were retained. The assigned launch month was December for Ondratice and Brodek u Prostějova (including Sněhotice) and November elsewhere. There were 67 nearby tests, including 30 LAN / Ethernet tests. The comparison includes only LAN tests to limit the influence of mobile networks. These are medians of local tests, distinct from the regional summaries. The test location does not identify a subscriber or prove use of the funded network.

| LAN comparison | Earlier tests | Later tests | Earlier median (Mbps) | Later median (Mbps) | Address points in both periods |
| --- | ---: | ---: | ---: | ---: | ---: |
| January through the month before launch vs launch through December | 24 | 6 | 20.52 | 37.19 | 2 |
| Month before launch vs launch month only | 6 | 6 | 77.36 | 37.19 | 0 |

The median download speed rose in the full-period comparison and fell in the one-month comparison. The two samples cover different locations and the study ends only one or two months after launch. **Neither comparison supports a causal claim.** Longer follow-up, confirmed service use and similar untreated locations would be needed. For Central Moravia as a whole, combined median download fell from 42.12 to 34.39 Mbps year on year in Q4 (−18.4%). The regional result covers 4,556 tests in Q4 2024, including mobile tests, across a much larger area. The local impact of the project cannot be inferred from this regional figure.

The funding programmes have different timelines. The OP PIK table above uses register dates. The NPO case uses confirmed operator launch dates. For [OP TAK call I](https://optak.gov.cz/vysokorychlostni-internet-vyzva-i/a-339/) the earliest populated expected service year in column L of the BCO workbook's first sheet was 2027. No launch under that call could be verified for 2022–2024 from the records reviewed.

## Explore the report

Open `Czech-Digital-Divide.pbix` in a recent version of Power BI Desktop. The file includes the aggregated data. To check the results, select **2024** and **Prague** on the Overview page and leave the **Test connection** filter at **All**. The cards should show **20,501 tests** and **77.8 Mbps**.

| Page | What to explore |
| --- | --- |
| Overview | Compare regional download speeds and disposable income for one year. |
| Internet | Start at quarters. Drill up to years or expand down to months on each of the three charts. Compare LAN / Ethernet and Mobile. |
| Economy | Compare GDP, household income and employment. Use the group filter to isolate Prague or the other seven regions. |
| Relationships | Select one year and compare the scatter plots before and after excluding Prague. The fixed note summarizes all 12 quarterly comparisons. |
| Regional profile | Select one region to see its annual results and download speed gap relative to all eight regions. The fixed NPO case study below the table stays on Central Moravia. |

Use the navigation bar at the bottom of each page. Filters apply to interactive visuals on the current page. Fixed research notes are independent of slicers. The **Test connection** filter affects internet metrics only.

## Why exclude Wi-Fi and separate mobile tests?

**Wi-Fi can be the bottleneck.** A test measures the entire path from a device to a server. Router placement, walls, interference and device limits can slow the local wireless link even when the broadband line is fast. The report excludes Wi-Fi from every chart, card, table and calculation, including **All**. See [Ofcom’s guidance on Wi-Fi and broadband speeds](https://www.ofcom.org.uk/phones-and-broadband/service-quality/broadband-wifi-help).

**Mobile performance varies by location and time.** Local 4G and 5G availability, signal strength, network congestion and device capabilities can all affect speed. Regional differences in the share of mobile tests can therefore change the combined median. These data do not establish uniform mobile quality across Czechia. See [Ofcom’s explanation of mobile coverage and performance](https://www.ofcom.org.uk/mobile-coverage-checker?language=en).

Use **Test connection** to compare samples on the same basis.

- **LAN / Ethernet** excludes direct mobile tests. It is the closest available proxy for a wired connection to the router. A mobile or fixed wireless service can still supply that router. NetTest does not reliably identify the underlying last-mile technology in these records.
- **Mobile** includes cellular tests, including mixed or unspecified generations. The effect of 5G deployment cannot be isolated within this category.
- **All** pools the individual LAN / Ethernet and mobile tests before calculating each regional median. Unclassified connections are excluded.

## What does the address filter change?

For every eligible test, the analysis finds the nearest address point in the Czech Register of Territorial Identification, Addresses and Real Estate (RÚIAN). It retains tests at a distance of **15 metres or less**, including the boundary. The filter applies to every speed, latency and test count in the report.

| Connection | Before filter | Within 15 m | Retained | Within 30 m | Within 50 m |
| --- | ---: | ---: | ---: | ---: | ---: |
| All | 690,581 | 428,800 | 62.1% | 584,981 | 632,352 |
| LAN / Ethernet | 531,286 | 344,313 | 64.8% | 465,552 | 498,090 |
| Mobile | 159,295 | 84,487 | 53.0% | 119,429 | 134,262 |

**This is a location screen, not a fraud detector.** It removes tests far from registered addresses, including many outdoor or moving tests. A genuine measurement may fall outside the radius in a large building, on a campus or in a rural area. An address point may represent an entrance rather than the device location. It is not possible to verify the identity of the tester or the accuracy of the reported location from proximity alone.

The 15 m cutoff applies to distance, independently of the reported location accuracy. Of the 428,800 retained tests, 206,604 report a location uncertainty above 15 m. Requiring both distance and reported uncertainty to be at most 15 m would retain 222,196 tests. The 30 m and 50 m columns illustrate sensitivity to the radius. Only the 15 m sample enters Power BI.

## How large are the regional differences?

In 2024 the median of regional median download speeds changed from 41.86 to 39.33 Mbps after the address filter. This reflects a different mix of observations, not a change in network performance over time.

| Region | Combined (Mbps) | LAN / Ethernet (Mbps) | Mobile (Mbps) | GDP per capita (EUR) | Income per capita (PPS) | Employment, ages 20–64 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Prague | 77.80 | 81.17 | 65.01 | 62,400 | 23,800 | 85.1% |
| Moravia-Silesia | 47.76 | 45.58 | 56.11 | 23,100 | 16,000 | 79.7% |
| Southeast | 45.22 | 45.34 | 44.18 | 27,300 | 17,600 | 82.8% |
| Northwest | 42.94 | 45.10 | 33.06 | 19,900 | 15,700 | 79.8% |
| Northeast | 35.73 | 39.55 | 21.21 | 24,300 | 16,800 | 81.4% |
| Central Moravia | 35.70 | 38.47 | 25.02 | 24,100 | 16,300 | 81.4% |
| Southwest | 32.69 | 36.21 | 21.74 | 24,500 | 17,300 | 83.4% |
| Central Bohemia | 31.46 | 33.16 | 23.86 | 27,200 | 19,400 | 83.4% |

The gap between Prague and Central Bohemia was 46.33 Mbps. The connection types cover different users and devices.

## Annual context

| Year | Included tests | Combined (Mbps) | LAN / Ethernet (Mbps) | Mobile (Mbps) |
| --- | ---: | ---: | ---: | ---: |
| 2022 | 118,511 | 27.73 | 28.21 | 20.41 |
| 2023 | 147,233 | 34.80 | 37.62 | 29.16 |
| 2024 | 163,056 | 39.33 | 42.32 | 29.04 |

Each value is the median of regional medians. Almost all tests from January through November 2022 used LAN / Ethernet. The 2022 mobile sample mainly represents December.

## Annual economic comparisons

The economic series in the model are annual. The annual comparisons below and the interactive scatter plots use full-year speeds. The separate quarterly check above varies only the speed window within each year. Quarterly changes in economic conditions cannot be inferred from annual figures.

Pearson correlations for 2024 give one observation to each region. Positive values indicate that higher download speeds and economic values tend to occur together. Negative values indicate the opposite pattern.

| Connection | Regions | GDP per capita | Net household disposable income per capita | Employment rate |
| --- | --- | ---: | ---: | ---: |
| All | All eight | +0.88 | +0.73 | +0.38 |
| LAN / Ethernet | All eight | +0.92 | +0.77 | +0.44 |
| Mobile | All eight | +0.66 | +0.51 | +0.16 |
| All | Excluding Prague | -0.32 | -0.56 | -0.65 |
| LAN / Ethernet | Excluding Prague | -0.45 | -0.68 | -0.69 |
| Mobile | Excluding Prague | -0.11 | -0.34 | -0.50 |

**The association depends strongly on Prague.** Across all eight regions in 2024, the combined correlation with GDP per capita was +0.88. Excluding Prague changed it to −0.32. Central Bohemia ranked second for disposable income but last for combined download speed. Moravia-Silesia had the lowest employment rate and the second-fastest combined downloads. With seven or eight observations, these comparisons cannot establish causation.

### How sensitive are the findings to the radius?

The following comparison holds the year (2024), the eight regions and the connection definitions constant. The speed statistic is the median of regional median downloads in Mbps. The first row shows the same eligible sample before applying the address screen.

| Radius | Tests | Combined | LAN / Ethernet | Mobile | GDP correlation | GDP correlation without Prague |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| No distance limit | 268,877 | 41.86 | 43.06 | 34.15 | +0.89 | −0.36 |
| **15 m** | **163,056** | **39.33** | **42.32** | **29.04** | **+0.88** | **−0.32** |
| 30 m | 223,164 | 41.02 | 42.65 | 32.40 | +0.89 | −0.36 |
| 50 m | 241,603 | 41.85 | 42.96 | 34.07 | +0.89 | −0.38 |

The 15 m rule removes 39.4% of eligible tests in 2024. The mobile speed statistic falls by 5.11 Mbps, compared with 0.73 Mbps for LAN / Ethernet. The direction of the GDP correlation remains the same at each radius for a given set of regions. The screen affects which tests are represented and cannot identify deliberate manipulation.

## Why does the comparison end in 2024?

On 21 December 2026, all twelve monthly NetTest archives for 2025 were available, as were employment rates for all eight regions. The selected Eurostat series for regional GDP and net household disposable income returned no 2025 observations for any Czech NUTS 2 region. **2024 was the latest common year** across all four sources. The report uses three full years without carrying economic values forward.

## Data quality and interpretation

Of 3,173,529 test records, **690,581 (21.8%)** passed the initial quality, geography and connection filters. The filters excluded 75 invalid tests, 1,918,058 records with missing or insufficiently precise location data and 30,697 points outside the selected polygons. The next step excluded 533,807 Wi-Fi tests (including two IWLAN records labelled 4G) and 311 unclassified tests. The 15 m screen then removed 261,781 tests and retained 428,800. Tests without usable locations may differ from those included.

- Each test is an observation. One person may run multiple tests. Voluntary tests cannot establish household coverage or represent every connection in a region.
- Download and upload speeds are in Mbps, converted from kbit/s by dividing by 1,000. Latency is in milliseconds. Lower latency means less delay. LAN describes the test connection and does not establish the underlying access technology.
- Regional medians are calculated from individual tests for each year and month separately. The **All** category uses the original observations across network types. Adding its count to the separate network counts would double-count tests.
- For multiple regions or years, the report takes the median of regional annual medians and the unweighted mean of economic indicators. The Internet charts switch between annual, quarterly and monthly regional medians. Internet cards summarize the selected region-quarter rows and stay quarterly when drilling. These summaries give equal weight to each regional period and differ from national population-weighted statistics.
- GDP per capita in current euros reflects price and exchange rate movements. Net household disposable income per person in purchasing power standards (PPS) uses national price adjustments and cannot capture differences in living costs within Czechia. Employment covers people aged 20–64 of both sexes.

## Sources and processing

- [Czech Office for Surveying, Mapping and Cadastre (ČÚZK), RÚIAN address points](https://atom.cuzk.gov.cz/RUIAN-CSV-ADR-ST/RUIAN-CSV-ADR-ST.xml). The [2022](https://vdp.cuzk.gov.cz/vymenny_format/csv/20221231_OB_ADR_csv.zip), [2023](https://vdp.cuzk.gov.cz/vymenny_format/csv/20231231_OB_ADR_csv.zip) and [2024](https://vdp.cuzk.gov.cz/vymenny_format/csv/20241231_OB_ADR_csv.zip) snapshots are dated 31 December of each test year. Addresses may have changed between the test and year-end. S-JTSK coordinates are transformed to WGS84. A spatial index finds the nearest address candidate, then an ellipsoidal distance is calculated in metres. Only points with coordinates are usable.

- [ČTÚ-NetTest open data](https://nettest.ctu.gov.cz/cs/Opendata) · Czech Telecommunication Office · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Monthly CSV files in UTC. The project excludes implausible tests, missing metrics, nonpositive speeds and negative latency. Location accuracy must be greater than zero and at most 1,000 metres. The connection filter uses cat_technology (LAN, Ethernet, cellular generations or MOBILE) and excludes WLAN and IWLAN records. The project assigns tests to regions and aggregates the results.
- [Eurostat GISCO, NUTS 2021](https://gisco-services.ec.europa.eu/distribution/v2/nuts/) · © EuroGeographics for the administrative boundaries · 1:1,000,000 scale, EPSG 4326. Point-in-polygon assignment can misclassify observations near borders. Boundary files and individual test records are excluded from this repository.
- Eurostat [regional GDP](https://ec.europa.eu/eurostat/databrowser/view/nama_10r_2gdp/default/table?lang=en) (EUR_HAB), [household income](https://ec.europa.eu/eurostat/databrowser/view/nama_10r_2hhinc/default/table?lang=en) (B6N, BAL, PPS_EU27_2020_HAB) and [employment](https://ec.europa.eu/eurostat/databrowser/view/lfst_r_lfe2emprt/default/table?lang=en) (Y20-64, T, PC). Source data may be revised.

## Power BI model and reproducibility

Region and Year filter Internet, Quarterly, Monthly and Economy through eight one-to-many relationships. Year also filters Timeline. The Year → Quarter → Month hierarchy controls the Internet charts. ISINSCOPE selects the period and TREATAS applies its keys to the corresponding table. The disconnected Selection table controls network measures through SELECTEDVALUE. The calculated Group column separates Prague from the other regions and forms the first level of the Group → Region hierarchy.

To edit the source project, extract [Digital.zip](Digital.zip), open `PowerBI/Digital.pbip` in Power BI Desktop with PBIR support and select **Refresh**. The aggregate tables are embedded in Power Query. No external database connection or local data path is required.

To reproduce the analysis from public sources, extract [Scripts.zip](Scripts.zip) in a separate folder. Run these commands from that folder with Python 3.10 or later.

```bash
python -m pip install -r requirements.txt
python scripts/download.py
python scripts/prepare.py
python scripts/addresses.py
python scripts/locations.py
python scripts/filter_addresses.py
python scripts/report.py
python scripts/check.py
python scripts/analysis.py
python scripts/quarterly.py
```

For the optional NPO check, run `python scripts/npo.py` from the same directory after processing the data. It checks the source file hashes and stops if the publishers replace their files. The script prints only aggregates. The published case study is a fixed annotation. Review it manually if the source editions change.

Keep the local `.cache` directory private. It contains individual locations. Use a fresh folder when changing source files or processing rules. The scripts generate the aggregate tables, the regional sensitivity table in `data/AddressImpact.csv`, the monthly exclusion log in `data/Audit.csv`, the Power BI source project and the correlation results. The checks verify counts, visual boundaries and model field references.

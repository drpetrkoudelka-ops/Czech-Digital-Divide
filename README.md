# Czech Digital Divide

**Internet performance and economic prosperity across eight Czech NUTS 2 regions, 2022–2024**  
Power BI project for the ENGETO Data Academy

[Download the Power BI report with data](https://github.com/drpetrkoudelka-ops/Czech-Digital-Divide/raw/refs/heads/main/Czech-Digital-Divide.pbix) · [Power BI source project](Digital.zip) · [Data preparation and analysis scripts](Scripts.zip)

Do regions with higher incomes, greater economic output or higher employment also record faster internet speeds? Prague leads on all four measures in 2024. **Excluding Prague reverses the direction of all three correlations.** With only eight regions and a self-selected sample of tests, the evidence is too limited to establish a causal relationship.

## Explore the report

Open `Czech-Digital-Divide.pbix` in a recent version of Power BI Desktop. The file includes the aggregated data. To check the results, select **2024** and **Prague** on the Overview page and leave the **Test connection** filter at **All**. The cards should show **42,403 tests** and **79.4 Mbps**.

| Page | What to explore |
| --- | --- |
| Overview | Compare regional download speeds and disposable income for one year. |
| Internet | Select LAN / Ethernet or Mobile to compare monthly speeds, latency and test counts over time. |
| Economy | Compare GDP, household income and employment. Use the group filter to isolate Prague or the other seven regions. |
| Relationships | Select one year and compare the scatter plots before and after excluding Prague. |
| Regional profile | Select one region to see its annual results and download speed gap relative to all eight regions. |

Use the navigation bar at the bottom of each page. Filters apply to the current page. The **Test connection** filter affects internet metrics only.

## Why exclude Wi-Fi and separate mobile tests?

**Wi-Fi can be the bottleneck.** A test measures the entire path from a device to a server. Router placement, walls, interference and device limits can slow the local wireless link even when the broadband line is fast. The report excludes Wi-Fi from every chart, card, table and calculation, including **All**. See [Ofcom’s guidance on Wi-Fi and broadband speeds](https://www.ofcom.org.uk/phones-and-broadband/service-quality/broadband-wifi-help).

**Mobile performance varies by location and time.** Local 4G and 5G availability, signal strength, network congestion and device capabilities can all affect speed. Regional differences in the share of mobile tests can therefore change the combined median. These data do not establish uniform mobile quality across Czechia. See [Ofcom’s explanation of mobile coverage and performance](https://www.ofcom.org.uk/mobile-coverage-checker?language=en).

Use **Test connection** to compare samples on the same basis.

- **LAN / Ethernet** excludes direct mobile tests. It is the closest available proxy for a wired connection to the router. A mobile or fixed wireless service can still supply that router. NetTest does not reliably identify the underlying last-mile technology in these records.
- **Mobile** includes cellular tests, including mixed or unspecified generations. It cannot isolate the effect of 5G deployment.
- **All** pools the individual LAN / Ethernet and mobile tests before calculating each regional median. Unclassified connections are excluded.

## How large are the regional differences?

In 2024, Prague recorded the highest combined median download speed at 79.42 Mbps and Central Bohemia the lowest at 34.42 Mbps. The gap was **45.00 Mbps**. Excluding Prague reduced the gap to 15.00 Mbps. All speed columns below show regional medians in Mbps.

| Region | Combined | LAN / Ethernet | Mobile | GDP per capita (EUR) | Income per capita (PPS) | Employment, ages 20–64 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Prague | 79.42 | 82.01 | 69.66 | 62,400 | 23,800 | 85.1% |
| Moravia-Silesia | 49.42 | 48.21 | 54.21 | 23,100 | 16,000 | 79.7% |
| Southeast | 45.68 | 45.70 | 45.60 | 27,300 | 17,600 | 82.8% |
| Northwest | 44.64 | 47.23 | 33.89 | 19,900 | 15,700 | 79.8% |
| Central Moravia | 39.07 | 40.41 | 34.41 | 24,100 | 16,300 | 81.4% |
| Northeast | 36.16 | 40.18 | 23.18 | 24,300 | 16,800 | 81.4% |
| Southwest | 35.39 | 38.32 | 25.57 | 24,500 | 17,300 | 83.4% |
| Central Bohemia | 34.42 | 36.60 | 26.11 | 27,200 | 19,400 | 83.4% |

Moravia-Silesia was the only region where mobile downloads were faster than LAN / Ethernet in 2024. The difference was 6.00 Mbps. The largest gap in the other direction was in the Northeast, where LAN / Ethernet was 17.00 Mbps faster. The two samples involve different users and devices.

## How did speeds change?

| Year | Included tests | Combined (Mbps) | LAN / Ethernet (Mbps) | Mobile (Mbps) |
| --- | ---: | ---: | ---: | ---: |
| 2022 | 178,826 | 29.29 | 29.66 | 21.98 |
| 2023 | 242,878 | 37.35 | 38.32 | 33.65 |
| 2024 | 268,877 | 41.86 | 43.06 | 34.15 |

Each value is the median of eight regional medians. From 2023 to 2024, combined speeds rose in seven regions. Central Moravia slipped from 39.40 to 39.07 Mbps. Almost all included tests from January through November 2022 used LAN / Ethernet. The 2022 mobile sample mainly represents December.

## Does excluding mobile tests change the economic picture?

The values below are Pearson correlations for 2024. Each region contributes one observation. Positive values indicate that higher download speeds and higher economic values tend to occur together. Negative values indicate the opposite pattern.

| Test connection | Regions | GDP per capita | Net household disposable income per capita | Employment rate |
| --- | --- | ---: | ---: | ---: |
| Combined | All eight | +0.89 | +0.74 | +0.40 |
| LAN / Ethernet | All eight | +0.92 | +0.78 | +0.44 |
| Mobile | All eight | +0.74 | +0.57 | +0.24 |
| Combined | Excluding Prague | −0.36 | −0.58 | −0.67 |
| LAN / Ethernet | Excluding Prague | −0.51 | −0.68 | −0.75 |
| Mobile | Excluding Prague | −0.08 | −0.38 | −0.48 |

**Excluding mobile tests strengthens all three associations in absolute terms.** The GDP correlation changes most outside Prague, moving from −0.36 for both connection types combined to −0.51 for LAN / Ethernet alone. For mobile tests alone it is close to zero (−0.08).

- **Economic output.** Prague led on both GDP and download speed. The Northwest ranked last for GDP but fourth for combined speed.
- **Purchasing power.** Central Bohemia ranked second for income and last for combined download speed. Its median was 15.00 Mbps lower than in Moravia-Silesia, where income was 3,400 PPS lower per person.
- **Employment.** Moravia-Silesia had the lowest employment rate and the second-fastest combined downloads.

Excluding Prague reversed the signs of all three combined correlations in each of the three years. Seven or eight observations cannot establish causation. To investigate further, compare municipalities using independent data on fixed-line availability, mobile coverage and local population density.

## Why does the comparison end in 2024?

On 21 December 2026, all twelve monthly NetTest archives for 2025 were available, as were employment rates for all eight regions. The selected Eurostat series for regional GDP and net household disposable income returned no 2025 observations for any Czech NUTS 2 region. **2024 was the latest common year** across all four sources. The report uses three full years without carrying economic values forward.

## Data quality and interpretation

Of 3,173,529 test records, **690,581 (21.8%)** met the inclusion criteria. The filters excluded 75 invalid tests, 1,918,058 records with missing or insufficiently precise location data and 30,697 points outside the selected polygons. We then excluded 533,807 Wi-Fi tests (including two IWLAN records labelled 4G) and 311 unclassified tests. Tests without usable locations may differ from those included.

- Each test is an observation. One person may run multiple tests. Voluntary tests cannot establish household coverage or represent every connection in a region.
- Download and upload speeds are in Mbps, converted from kbit/s by dividing by 1,000. Latency is in milliseconds. Lower latency means less delay. LAN describes the test connection and does not establish the underlying access technology.
- Regional medians are calculated from individual tests for each year and month separately. The **All** category uses the original observations across network types. Adding its count to the separate network counts would double-count tests.
- For multiple regions or years, the report takes the median of regional annual medians and the unweighted mean of economic indicators. Monthly charts use regional monthly medians. These summaries give equal weight to each regional period and differ from national population-weighted statistics.
- GDP per capita in current euros reflects price and exchange rate movements. Net household disposable income per person in purchasing power standards (PPS) uses national price adjustments and cannot capture differences in living costs within Czechia. Employment covers people aged 20–64 of both sexes.

## Sources and processing

- [ČTÚ-NetTest open data](https://nettest.ctu.gov.cz/cs/Opendata) · Czech Telecommunication Office · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Monthly CSV files in UTC. The project excludes implausible tests, missing metrics, nonpositive speeds and negative latency. Location accuracy must be greater than zero and at most 1,000 metres. The connection filter uses cat_technology (LAN, Ethernet, cellular generations or MOBILE) and excludes WLAN and IWLAN records. The project assigns tests to regions and aggregates the results.
- [Eurostat GISCO, NUTS 2021](https://gisco-services.ec.europa.eu/distribution/v2/nuts/) · © EuroGeographics for the administrative boundaries · 1:1,000,000 scale, EPSG 4326. Point-in-polygon assignment can misclassify observations near borders. Boundary files and individual test records are excluded from this repository.
- Eurostat [regional GDP](https://ec.europa.eu/eurostat/databrowser/view/nama_10r_2gdp/default/table?lang=en) (EUR_HAB), [household income](https://ec.europa.eu/eurostat/databrowser/view/nama_10r_2hhinc/default/table?lang=en) (B6N, BAL, PPS_EU27_2020_HAB) and [employment](https://ec.europa.eu/eurostat/databrowser/view/lfst_r_lfe2emprt/default/table?lang=en) (Y20-64, T, PC). Source data may be revised.

## Power BI model and reproducibility

The Region and Year dimensions filter Internet, Monthly and Economy through six one-to-many relationships. The disconnected Selection table controls network measures through SELECTEDVALUE. The calculated Group column separates Prague from the other regions and forms the first level of the Group → Region hierarchy.

To edit the source project, extract [Digital.zip](Digital.zip), open `PowerBI/Digital.pbip` in Power BI Desktop with PBIR support and select **Refresh**. The aggregate tables are embedded in Power Query. No external database connection or local data path is required.

To reproduce the analysis from public sources, extract [Scripts.zip](Scripts.zip) in a separate folder. Run these commands from that folder with Python 3.10 or later.

```bash
python -m pip install -r requirements.txt
python scripts/download.py
python scripts/prepare.py
python scripts/report.py
python scripts/check.py
python scripts/analysis.py
```

The scripts generate the aggregate tables, the monthly exclusion log in `data/Audit.csv`, the Power BI source project and the correlation results. The checks verify counts, visual boundaries and model field references.

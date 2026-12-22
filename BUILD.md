# Build Czech Digital Divide in Power BI Desktop

This guide starts with a blank report in Power BI Desktop for Windows. Download and extract [Tables.zip](Tables.zip). The eight CSVs contain the same aggregate data as the report. You can build every page without running Python. For source cleaning, the 15 m address check and the original measurements, see [the methodology and scripts](README.md#sources-and-processing).

If you only want to explore the results, open [the completed report](Czech-Digital-Divide.pbix) or use the existing report in Power BI Service. For the editable project, follow [the PBIP instructions](README.md#power-bi-model-and-reproducibility).

## 1. Load and type the data

1. Create a blank report. Choose **Home → Get data → Text/CSV**. Open Region.csv, use UTF-8 and a comma delimiter, then choose **Transform Data**. In Power Query, repeat **Home → New Source → Text/CSV** for the other seven files.
2. Name each query after its file without the extension. Promote the first row to headers if needed. Remove any automatic Changed Type step that converted period labels to dates. For decimals with a dot, use **Change Type → Using Locale → Decimal Number → English (United States)**.
3. Apply the types below. A field named Month has different meanings in Monthly and Timeline. Keep the leading zero in text such as `2024-03`.
4. Choose **Close & Apply**. Verify the counts before creating relationships.

| Table | Rows | Whole number | Decimal number | Text |
| --- | ---: | --- | --- | --- |
| Region | 8 | | | Code, Region |
| Year | 3 | Year | | |
| Selection | 3 | | | Technology |
| Timeline | 36 | Year | | Quarter, Month |
| Economy | 24 | Year, GDP, Income | EmploymentRate | Code |
| Internet | 72 | Year, TestCount | Download, Upload, Ping | Code, Network |
| Quarterly | 264 | Year, TestCount | Download, Upload, Ping | Code, Network, Quarter |
| Monthly | 777 | Year, Month, TestCount | Download, Upload, Ping | Code, Network, Period |

Use **Don't summarize** for year and month numbers. EmploymentRate already contains fractions. Format it as a percentage with one decimal place. The CSV version refreshes from your local files. Keep them in place or change the source paths after moving them. The downloadable finished report embeds these aggregates.

## 2. Connect the tables

In **Model view → Manage relationships**, check automatically created links. In this blank project keep only the nine links below. Choose **New relationship** for each missing pair. Use active, one-to-many relationships with a single filter direction from the left to the right.

| One | Many (one link per table) |
| --- | --- |
| Region[Code] | Internet[Code], Quarterly[Code], Monthly[Code], Economy[Code] |
| Year[Year] | Internet[Year], Quarterly[Year], Monthly[Year], Economy[Year], Timeline[Year] |

Leave Selection disconnected. Each network measure reads its selected value. Direct links between the aggregate tables can introduce ambiguous filters.

## 3. Create the calculated column and hierarchies

Select Region, choose **New column**, and enter the following expression.

```dax
Group = IF('Region'[Code]="CZ01","Prague","Other regions")
```

Right-click Group, choose **Create hierarchy**, rename it **Regional hierarchy** and add Region[Region] below Group. Repeat in Timeline using Year as the first level. Name this hierarchy **Time hierarchy** and add Quarter and Month in that order. The labels include the year so that Q1 of different years stays separate.

## 4. Add the measures

Select the indicated table and choose **New measure** for each expression in the [formula list below](#complete-dax-list). Paste one definition at a time. Use the specified custom format in the measure properties. If your installation uses localized DAX separators, switch to standard separators or adapt the argument separators.

The yearly, quarterly and monthly measures select one network series. The All rows already include both connection types. Summing all three series would double-count the tests. The four trend measures use ISINSCOPE to pick the correct table at each level. TREATAS passes period labels to that table. Averaging three monthly medians would lose the distribution of individual tests within a quarter.

## 5. Set up the page template

1. In **Format page → Canvas settings**, select Custom and use 1440 × 900 pixels. Use a light background (#F0F5F9), white visuals, navy titles (#102E4B), teal (#116F83) for the first series and orange (#B55724) for the second.
2. Name the first page **Overview**. Add a heading and a short subtitle in the top 100 pixels. Under them insert four dropdown slicers using Year[Year], Region[Region], Region[Group] and Selection[Technology]. Title them **Year**, **NUTS 2 region**, **Prague / other regions** and **Test connection**. Enable single selection for Test connection and choose All. Leave other slicers cleared.
3. Add **Insert → Buttons → Navigator → Page navigator** along the bottom. Duplicate this template four times. Rename and order the pages as shown below. Leave filters independent across pages. Remove the connection slicer on Economy.
4. Use **Format → Edit interactions** to check that each applicable slicer filters the charts. Set card display units to None to preserve measure formats. Keep a 12 px gap between visual containers. Use the remaining area above the navigator for a short interpretation note.

## 6. Assemble the five pages

Fields in brackets are measures. Use Region[Region] for regional axes and Year[Year] for annual axes outside the Internet page.

### Overview

- Add four cards in one row for [Tests], [Download speed], [GDP per capita] and [Employment].
- Below them place two clustered bar charts. Use region on Y and [Download speed] or [Income per capita] on X. Label the units Mbps and PPS. Mention the 15 m address rule and Wi-Fi exclusion in the subtitle.

### Internet

1. Add four cards for [Download speed quarterly], [Upload speed quarterly], [Latency quarterly] and [Tests quarterly]. These cards summarize selected region-quarter rows. Drilling one chart changes that chart's level.
2. Add a full-width line chart with **Timeline → Time hierarchy** on X and [Download speed trend] plus [Upload speed trend] on Y. Choose a categorical axis and ascending time order.
3. Below it add a line chart for [Latency trend] in ms and a clustered column chart for [Tests trend]. Put the same hierarchy on both X axes. Keep visual header drill controls available.
4. On each chart start at Year and click **Expand all down one level** once. Save at Quarter. Use **Drill up** to see years and expand again from quarters to see months. The three charts drill independently. For a single branch, enable drill mode and click a year or quarter. See [Microsoft's drill controls](https://learn.microsoft.com/en-us/power-bi/consumer/end-user-drill).
5. If the time axis is flat, drag Timeline[Year], Timeline[Quarter] and Timeline[Month] into X in that order. Use the trend measures even when the displayed level is Quarter.

### Economy

Use two clustered regional bar charts with [GDP per capita] and [Income per capita]. Below them place an annual line chart of [Employment] and a table with region and the three economic measures. Use EUR, PPS and percent respectively. Turn off totals in the table.

### Relationships

Create three scatter charts. Assign Region[Region] to the field that separates points (Legend), [Download speed] to Y and [Tests] to Tooltips. Set X to [GDP per capita], [Income per capita] and [Employment] respectively. Underneath, add a clustered column chart with region on X and [Tests] on Y. Select 2024 and compare all eight points with the seven remaining after choosing Other regions. Keep the economic comparisons annual. Add a fixed text box beneath the count chart. Summarize the [quarterly evidence](README.md#does-the-link-with-prosperity-hold-in-every-quarter) for All connections. The GDP and income correlations were positive in all 12 quarters and negative in all 12 without Prague. Employment was positive only once without Prague. Label this note as independent of slicers.

### Regional profile

Add cards for [Download speed], [Download gap], [Income per capita] and [Tests]. Create a clustered column chart for annual download and upload, plus a line chart for annual GDP per capita. Add a table with year, tests, download, upload, latency, GDP per capita, income per capita and employment. Disable totals. Select one region to interpret the gap against all regions.

### Add the NPO case study to Regional profile

Keep the report at five pages. On Regional profile set the two middle charts to Y = 339 and height = 172 px. Set the annual table to Y = 520 and height = 160 px. Use **Insert → Text box** to create a fixed heading at Y = 690 and three text blocks at Y = 727 above the navigator. Use 15 pt navy for the heading and 12 pt for the blocks.

- Heading — NPO · Central Moravia / Sprintel NIO13, Q4 2024 / Fixed case study, independent of filters.
- Left — 673 addresses listed for connection. 454 on 1 November and 219 on 1 December. Active subscriptions unknown.
- Centre — LAN tests within 15 m of listed sites. 24 before launch and 6 from launch onward. Only two address points appeared in both periods.
- Right — Regional download fell 18.4% year on year. Too few local tests to attribute a change to the rollout. Refer to the [case study](README.md#npo-case-study--central-moravia-q4-2024).

These are static research notes. Leave the eight model tables unchanged. Switch the region slicer to Prague and check that the annual table changes while the labelled Central Moravia note stays fixed.

## 7. Check and save

- Clear the filters and select All. Overview should show 428,800 tests. Selecting Prague and 2024 should give 20,501 tests and 77.8 Mbps.
- On Internet choose all regions and 2024. The annual point represents 163,056 tests. Expand to quarters and check 43,598, 35,890, 37,962 and 45,606. Q4 download should round to 45.4 Mbps. Expand to Month and verify that the last three counts sum to 45,606.
- Select Mobile. Blank quarters in Q1–Q3 2022 are expected. Reset the slicers and return each Internet chart to Quarter. Check all navigation buttons with Ctrl+click in Desktop.
- Save the file as a PBIX. To use it online, choose **Home → Publish** and select your intended workspace. Check the destination before sharing.

## Complete DAX list

### Internet

**Download speed** · Format `0.0 "Mbps"`

```dax
Download speed = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(MEDIAN('Internet'[Download]), 'Internet'[Network] = networkChoice)
```

**Upload speed** · Format `0.0 "Mbps"`

```dax
Upload speed = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(MEDIAN('Internet'[Upload]), 'Internet'[Network] = networkChoice)
```

**Latency** · Format `0.0 "ms"`

```dax
Latency = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(MEDIAN('Internet'[Ping]), 'Internet'[Network] = networkChoice)
```

**Tests** · Format `#,0`

```dax
Tests = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(SUM('Internet'[TestCount]), 'Internet'[Network] = networkChoice)
```

### Quarterly

**Download speed quarterly** · Format `0.0 "Mbps"`

```dax
Download speed quarterly = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(MEDIAN('Quarterly'[Download]), 'Quarterly'[Network] = networkChoice)
```

**Upload speed quarterly** · Format `0.0 "Mbps"`

```dax
Upload speed quarterly = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(MEDIAN('Quarterly'[Upload]), 'Quarterly'[Network] = networkChoice)
```

**Latency quarterly** · Format `0.0 "ms"`

```dax
Latency quarterly = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(MEDIAN('Quarterly'[Ping]), 'Quarterly'[Network] = networkChoice)
```

**Tests quarterly** · Format `#,0`

```dax
Tests quarterly = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(SUM('Quarterly'[TestCount]), 'Quarterly'[Network] = networkChoice)
```

### Monthly

**Download speed monthly** · Format `0.0 "Mbps"`

```dax
Download speed monthly = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(MEDIAN('Monthly'[Download]), 'Monthly'[Network] = networkChoice)
```

**Upload speed monthly** · Format `0.0 "Mbps"`

```dax
Upload speed monthly = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(MEDIAN('Monthly'[Upload]), 'Monthly'[Network] = networkChoice)
```

**Latency monthly** · Format `0.0 "ms"`

```dax
Latency monthly = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(MEDIAN('Monthly'[Ping]), 'Monthly'[Network] = networkChoice)
```

**Tests monthly** · Format `#,0`

```dax
Tests monthly = VAR networkChoice = SELECTEDVALUE('Selection'[Technology], "All")
RETURN CALCULATE(SUM('Monthly'[TestCount]), 'Monthly'[Network] = networkChoice)
```

### Economy

**GDP per capita** · Format `#,0 "€"`

```dax
GDP per capita = AVERAGE(Economy[GDP])
```

**Income per capita** · Format `#,0 "PPS"`

```dax
Income per capita = AVERAGE(Economy[Income])
```

**Employment** · Format `0.0%`

```dax
Employment = AVERAGE(Economy[EmploymentRate])
```

**Download gap** · Format `+0.0 "Mbps";-0.0 "Mbps";0.0 "Mbps"`

```dax
Download gap = [Download speed] - CALCULATE([Download speed], REMOVEFILTERS('Region'))
```

### Timeline

**Download speed trend** · Format `0.0 "Mbps"`

```dax
Download speed trend = SWITCH(
    TRUE(),
    ISINSCOPE('Timeline'[Month]), CALCULATE([Download speed monthly], TREATAS(VALUES('Timeline'[Month]), 'Monthly'[Period])),
    ISINSCOPE('Timeline'[Quarter]), CALCULATE([Download speed quarterly], TREATAS(VALUES('Timeline'[Quarter]), 'Quarterly'[Quarter])),
    CALCULATE([Download speed], TREATAS(VALUES('Timeline'[Year]), 'Year'[Year]))
)
```

**Upload speed trend** · Format `0.0 "Mbps"`

```dax
Upload speed trend = SWITCH(
    TRUE(),
    ISINSCOPE('Timeline'[Month]), CALCULATE([Upload speed monthly], TREATAS(VALUES('Timeline'[Month]), 'Monthly'[Period])),
    ISINSCOPE('Timeline'[Quarter]), CALCULATE([Upload speed quarterly], TREATAS(VALUES('Timeline'[Quarter]), 'Quarterly'[Quarter])),
    CALCULATE([Upload speed], TREATAS(VALUES('Timeline'[Year]), 'Year'[Year]))
)
```

**Latency trend** · Format `0.0 "ms"`

```dax
Latency trend = SWITCH(
    TRUE(),
    ISINSCOPE('Timeline'[Month]), CALCULATE([Latency monthly], TREATAS(VALUES('Timeline'[Month]), 'Monthly'[Period])),
    ISINSCOPE('Timeline'[Quarter]), CALCULATE([Latency quarterly], TREATAS(VALUES('Timeline'[Quarter]), 'Quarterly'[Quarter])),
    CALCULATE([Latency], TREATAS(VALUES('Timeline'[Year]), 'Year'[Year]))
)
```

**Tests trend** · Format `#,0`

```dax
Tests trend = SWITCH(
    TRUE(),
    ISINSCOPE('Timeline'[Month]), CALCULATE([Tests monthly], TREATAS(VALUES('Timeline'[Month]), 'Monthly'[Period])),
    ISINSCOPE('Timeline'[Quarter]), CALCULATE([Tests quarterly], TREATAS(VALUES('Timeline'[Quarter]), 'Quarterly'[Quarter])),
    CALCULATE([Tests], TREATAS(VALUES('Timeline'[Year]), 'Year'[Year]))
)
```

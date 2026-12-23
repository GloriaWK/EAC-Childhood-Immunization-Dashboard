# EAC-Childhood-Immunization-Dashboard
Interactive Excel dashboard analyzing DTP3 and measles vaccine coverage in eight East African Community countries,2015-2025,using WHO/UNICEF estimates
## Data source
WHO/UNICEF Estimates of National Immunization Coverage (WUENIC), 2025 revision.
Download: https://data.unicef.org/resources/dataset/immunization
File used: "Immunization coverage by antigen (country, regional, and global trends)", sheet `country`.
Downloaded: 21 December 2026.

## Reproduce this project
1. Open data/EA_Immunization_raw.xlsx and go to the `country` sheet.
2. Filter iso3c to BDI, COD, KEN, RWA, SOM, SSD, TZA, UGA; vaccine to dtp1, dtp3, mcv1; year to 2015-2025.
3. Copy the 264 rows into a new workbook and pivot vaccines into columns (88 rows).
4. Add the dropout, change, gap and status formulas.
5. Build the Ranking and Trend PivotCharts, then the Dashboard.
   
# Childhood Immunization in the East African Community

An Excel dashboard that asks: which East African Community countries have the lowest childhood vaccine coverage, and have they recovered since 2019?

## Data
WHO/UNICEF Estimates of National Immunization Coverage, 2025 revision (UNICEF Data). Countries: Burundi, DRC, Kenya, Rwanda, Somalia, South Sudan, Tanzania and Uganda. Years: 2015–2025. Vaccines: DTP1, DTP3 and MCV1.

## Method
- Filtered the raw data and reshaped it with a PivotTable
- Calculated DTP1-to-DTP3 dropout, change since 2019 and gap to the 90% target with formulas
- Built a ranking chart, a trend chart and a country selector dashboard

## Key findings (2025)
- The DRC had the lowest DTP3 coverage (65%), and Uganda the highest (97%).
- Only Uganda and Rwanda met the 90% target.
- Somalia (+15 points) and South Sudan (+12) improved most since 2019.
- The DRC, Tanzania, Kenya, Burundi and Rwanda were all below their 2019 levels.

## Limitations
These are modelled national estimates, so they can hide differences within countries. The data gives percentages, not numbers of children, and past estimates are revised each year.



## Files
- EAC_Immunization_Project.xlsx: the workbook
- Dashboard.pdf: a printable copy of the dashboard

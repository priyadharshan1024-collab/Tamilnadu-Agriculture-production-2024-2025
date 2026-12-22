# Tamil Nadu Agriculture Dashboard (2024-25)

An interactive Power BI dashboard for exploring district-wise agriculture data across Tamil Nadu.

## Overview
The dataset has 12,558 rows covering 38 districts and 52 crop categories in seven groups: cereals, pulses, oilseeds, fruits, vegetables and tubers, spices and cash crops.

## Features
- Crop selector
- District filter
- District-wise comparison chart
- Summary cards for report year, crop group, value and unit

## Key figures
| Crop | Production (lakh tonnes) | Top district |
|---|---|---|
| Sugarcane | 133.4 | Kallakurichi |
| Rice | 70.9 | Tiruvannamalai |
| Banana | 45.4 | Erode |
| Tapioca | 42.2 | Kallakurichi |
| Maize | 26.6 | Perambalur |

## Data notes
The `value` column mixes area, yield and production in different units. Filter by `unit` and `season_or_split` before totalling, and exclude the `Tamil Nadu (State)` rows from district sums. The current dashboard cards and chart do not yet apply all of these filters.

## Tool
Power BI

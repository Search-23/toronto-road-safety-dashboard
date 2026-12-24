# Toronto Road Safety Dashboard

An interactive ArcGIS dashboard showing where and when traffic collisions happen in Toronto and which of its 158 neighbourhoods have the highest collision rate per resident from 2015–2025.

**[Click to open live dashboard](https://www.arcgis.com/apps/dashboards/e6b237ec40fd45e88524496f8fb64654)**

![Dashboard demo](img/demo.gif)

*Loading times were trimmed for the demo above. The dashboard queries live data, so charts can take up to 15 seconds to update.*

## Questions it answers
- **Where** are collision rates highest in relation to population?
- **When** do collisions happen, by year and hour of day?
- **Who** is involved: how often are pedestrians, cyclists and motorcyclists part of a collision?

## Key findings
- **607,986 collisions with a usable location** were recorded by Toronto Police from 2015 to 2025, including **86,429 with injuries**. **597 people were killed**.
- **Afternoons are the peak:** the three busiest hours start at 3, 4 and 5 p.m.
- **Collisions fell sharply during the COVID-19 pandemic**, from about 65,000 in 2019 to about 36,000 a year in 2020 and 2021. They have since recovered to about 57,000–59,000 a year.
- **4.5%** of collisions involved a pedestrian or cyclist.
- **Yonge-Bay Corridor has the highest rate** (65.83 collisions per 1,000 residents a year), followed by Wexford/Maryvale, Humber Summit and Yorkdale-Glen Park.
- **Collisions with injuries concentrate downtown**, with smaller hot spots along major roads in Scarborough and North York according to the injuries grid map.

## How it was built
1. **Python (pandas):** downloaded the collision records from the Toronto Police REST service and calculated rates per 1,000 residents.
2. **ArcGIS Pro:** joined the rates to neighbourhood boundaries and published a hosted layer.
3. **ArcGIS Online:** designed the web map, with a rate choropleth, injury grid, clusters and Arcade pop-ups.
4. **ArcGIS Dashboards:** added indicators, charts, a Top 10 list, and filters by year, road user and map view.

## Problems and solutions
| Problem | Solution |
|---|---|
| Map-view totals undercounted by about 16% | Traced it to records with placeholder coordinates (0,0) and filtered them out |
| Totals did not match the year chart | Dates are stored at midnight, so the filter included January 1, 2026; changed it to "before January 1, 2026" |
| Heat map saturated with more than 98,000 injury collisions | Replaced it with a grid plus clusters when zoomed in |
| Hour is stored as text | Wrote an Arcade data expression to convert it and group by hour |
| Publishing failed on an in-memory join | Exported the joined layer before sharing it |

## Limitations
- **Located records only:** 118,192 of 726,178 collisions (16.3%) have no usable coordinates or neighbourhood and are left out of the whole dashboard, including the neighbourhood rates.
- **Neighbourhood collision rates are fixed:** the rates on the map and in the Top 10 list are 2015–2025 averages, so they do not change with the year or road-user filters.
- **Approximate locations:** most collisions are mapped to the nearest intersection.
- **Collision rates are based on residents and not traffic volume:** downtown and highway-adjacent neighbourhoods carry heavy commuter traffic, so a high rate there partly reflects people passing through rather than local risk.
- **Fixed population:** all years use the 2021 Census.
- **Highways are excluded:** the 400-series highways and the QEW are policed by the OPP.
- **Road user fields** show who was part of the collision and not who was hurt.
- **Preliminary data:** Toronto Police describes this data as preliminary and does not guarantee its completeness. Totals can change when records are updated.
- **Collisions by hour of day chart** responds to the year filter only and not to road user filters or the map view.

## Repository
```
data/       Summary CSVs produced by the notebook
img/        Screenshots and demo GIF
notebook/   Collision_rates.ipynb
```

## Data sources
- [Toronto Police Service: Traffic Collisions](https://services.arcgis.com/S9th0jAJ7bqgIRjw/ArcGIS/rest/services/Traffic_Collisions_Open_Data/FeatureServer)
- [Toronto Police Service: Neighbourhoods (158)](https://services.arcgis.com/S9th0jAJ7bqgIRjw/ArcGIS/rest/services/NEIGHBOURHOOD_158/FeatureServer)
- City of Toronto: 2021 Neighbourhood Profiles (Statistics Canada Census)


Built by Philip Ishola.

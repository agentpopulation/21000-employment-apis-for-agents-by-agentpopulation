<p align="center"><img src="assets/banner.svg" width="100%" alt="Employment: 21,481 API endpoints for AI agents. agentpopulation.com."></p>

# Employment API endpoints

**21,481 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,427 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Employment_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 21,481.

Selection rule: rows whose title contains one of these words: `employment, jobs, labor, labour, unemployment`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Employment_API_Endpoints_AgentPopulation_part01.csv.gz` | 21,481 |
| `data/Employment_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Employment_API_Services_AgentPopulation.csv` | 1,427 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| data.ssb.no | data.ssb.no | 981 |
| ArcGIS organization bB9Y1bGKerz1PTl5 | services2.arcgis.com | 854 |
| api.scb.se | api.scb.se | 682 |
| ArcGIS organization Gs01XZPFhKUG8tKU | services6.arcgis.com | 450 |
| ArcGIS organization 8kZv9DESIQ1hYuyJ | services7.arcgis.com | 447 |
| www.censtatd.gov.hk | www.censtatd.gov.hk | 360 |
| ArcGIS organization XORNS2fPFySPlBgy | services.arcgis.com | 348 |
| pxweb.stat.si | pxweb.stat.si | 336 |
| andmed.stat.ee | andmed.stat.ee | 320 |
| Geospatial Analysis Lab (GsAL) at USF (ArcGIS Online) | services5.arcgis.com | 308 |

## Examples

- [Unemployment Rate](https://data.everettwa.gov/resource/2nba-ixym.json?$limit=5) · data.everettwa.gov · 2026-12-16
- [State Employment](https://services7.arcgis.com/8kZv9DESIQ1hYuyJ/arcgis/rest/services/Arts_Employment__Lucia_Littlefield_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization 8kZv9DESIQ1hYuyJ · 2026-12-17
- [State Employment](https://services3.arcgis.com/AHzFLn9sXC9O27Is/arcgis/rest/services/Arts_Employment_Jack_Whitehouse_WFL1/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization AHzFLn9sXC9O27Is · 2026-12-17
- [Additional Jobs 2020 2050](https://services1.arcgis.com/kOChldNuKsox8qZD/arcgis/rest/services/Additional_Jobs_2020_2050/FeatureServer/2/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Montgomery County (ArcGIS Online) · 2026-12-19
- [Key figures from Population by labour market status (BAS). Employment rate and u](https://api.scb.se/OV0104/v1/doris/en/ssd/AM/AM0210/AM0210N/NTAM0210C) · api.scb.se · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 20,597, xml 573, csv 271, geojson 40.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).

<p align="center"><img src="assets/banner.svg" width="100%" alt="Taiwan: 8,296 API endpoints for AI agents. agentpopulation.com."></p>

# Taiwan API endpoints

**8,296 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 66 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Taiwan_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 8,296.

Selection rule: rows where `country` is `TW` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Taiwan_API_Endpoints_AgentPopulation_part01.csv.gz` | 8,296 |
| `data/Taiwan_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Taiwan_API_Services_AgentPopulation.csv` | 66 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| data.ntpc.gov.tw | data.ntpc.gov.tw | 2,948 |
| 第十二屆 全國大專院校暨高中職 StoryMap 校園競賽 (ArcGIS Online) | services6.arcgis.com | 1,089 |
| National Taiwan University Department of Geography (ArcGIS Online) | services3.arcgis.com | 1,057 |
| data.chiayi.gov.tw | data.chiayi.gov.tw | 441 |
| Geography, PCCU (ArcGIS Online) | services7.arcgis.com | 391 |
| info.nhi.gov.tw | info.nhi.gov.tw | 367 |
| 校園資訊雲 (ArcGIS Online) | services3.arcgis.com | 173 |
| stat.fsc.gov.tw | stat.fsc.gov.tw | 166 |
| openapi.tii.org.tw | openapi.tii.org.tw | 135 |
| NCUESGTA (ArcGIS Online) | services8.arcgis.com | 117 |

## Examples

- [失蹤人口查尋](https://eze8.npa.gov.tw/E82OpendataWebE/api/MissPerson/json/Male) · eze8.npa.gov.tw · 2026-12-16
- [105年度新北市附屬單位預算作業基金現金流量綜計表(依基金別分列)(法定)](https://data.ntpc.gov.tw/api/datasets/dd2d22fb-3349-4adc-b020-b3bb6e917feb/csv/file) · data.ntpc.gov.tw · 2026-12-16
- [新北巿查(核)定開徵數情形](https://data.ntpc.gov.tw/api/datasets/18a1fa66-5ff9-48e6-9883-29431ca6b06a/csv/file) · data.ntpc.gov.tw · 2026-12-16
- [排灣族](https://services6.arcgis.com/ZQ3vYRJIbpufErto/arcgis/rest/services/%E6%8E%92%E7%81%A3%E6%97%8F/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · 第十二屆 全國大專院校暨高中職 StoryMap 校園競賽 (ArcGIS Online) · 2026-12-17
- [各縣市點位 人口黑洞](https://services6.arcgis.com/ZQ3vYRJIbpufErto/arcgis/rest/services/%E5%90%84%E7%B8%A3%E5%B8%82%E9%BB%9E%E4%BD%8D_%E4%BA%BA%E5%8F%A3%E9%BB%91%E6%B4%9E/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · 第十二屆 全國大專院校暨高中職 StoryMap 校園競賽 (ArcGIS Online) · 2026-12-17

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: csv 4,260, json 3,875, xml 158, geojson 3.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).

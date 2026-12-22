# Maldives — OpenStreetMap places and cities

The named places and the cities of **Maldives** (MV), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 18,062 places in 2 part(s) of this repository
- 43 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 270 transport stops and 13 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **23 towns** and 19 smaller settlements, 43 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| މާލެ | city | 4.1780 | 73.5107 |
| ހިތަދޫ | town | -0.6062 | 73.0880 |
| ހުޅުމާލެ | town | 4.2139 | 73.5385 |
| ނައިފަރު | town | 5.4448 | 73.3652 |
| ނިލަންދޫ | town | 3.0561 | 72.8899 |
| ރަސްދޫ | town | 4.2628 | 72.9920 |
| ކުޅުދުއްފުށި | town | 6.6229 | 73.0709 |
| ކުޑަހުވަދޫ | town | 2.6712 | 72.8939 |
| އުނގޫފާރު | town | 5.6681 | 73.0302 |
| އޭދަފުށި | town | 5.1033 | 73.0704 |
| ވިލިނގިލި | town | 0.7551 | 73.4339 |
| ވޭމަންޑޫ | town | 2.1880 | 73.0951 |
| މަހިބަދޫ | town | 3.7572 | 72.9696 |
| މަނަދޫ | town | 5.7667 | 73.4124 |
| މަޑިފުށި | town | 2.3567 | 73.3546 |
| މުލި | town | 2.9221 | 73.5815 |
| ފުނަދޫ | town | 6.1488 | 73.2904 |
| ފުވައްމުލައް | town | -0.3005 | 73.4255 |
| ފެލިދޫ | town | 3.4720 | 73.5474 |
| ފޮނަދޫ | town | 1.8333 | 73.5026 |
| ދިއްދޫ | town | 6.8891 | 73.1133 |
| ތިނަދޫ | town | 0.5303 | 72.9966 |
| ތިމަރަފުށި | town | 2.2062 | 73.1428 |
| ތުލުސްދޫ | town | 4.3749 | 73.6519 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

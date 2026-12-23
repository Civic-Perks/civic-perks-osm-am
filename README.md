# Armenia — OpenStreetMap places and cities

The named places and the cities of **Armenia** (AM), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 49,299 places in 5 part(s) of this repository
- 2,493 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 2,926 transport stops and 125 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **3 cities**, **79 towns** and 2,411 smaller settlements, 2,493 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Գյումրի | city | 40.7852 | 43.8416 |
| Երևան | city | 40.1777 | 44.5126 |
| Վանաձոր | city | 40.8112 | 44.4852 |
| Heydərabad | town | 39.7218 | 44.8482 |
| Աբովյան | town | 40.2715 | 44.6334 |
| Աբովյան | town | 40.2776 | 44.6328 |
| Ագարակ | town | 38.8654 | 46.1957 |
| Ալավերդի | town | 41.0909 | 44.6522 |
| Ալավերդի | town | 41.0981 | 44.6461 |
| Ախթալա | town | 41.1482 | 44.7698 |
| Այրում | town | 41.1881 | 44.9021 |
| Աշտարակ | town | 40.2887 | 44.3613 |
| Աշտարակ | town | 40.2914 | 44.3567 |
| Ապարան | town | 40.5893 | 44.3600 |
| Ապարան | town | 40.5908 | 44.3571 |
| Արագածավան | town | 40.3191 | 43.6634 |
| Արարատ | town | 39.8516 | 44.7000 |
| Արարատ | town | 39.8553 | 44.6944 |
| Արթիկ | town | 40.6198 | 43.9708 |
| Արթիկ | town | 40.6218 | 43.9689 |
| Արմավիր | town | 40.1550 | 44.0428 |
| Արմավիր | town | 40.1555 | 44.0388 |
| Արտաշատ | town | 39.9551 | 44.5459 |
| Արտաշատ | town | 39.9567 | 44.5471 |
| Բերդ | town | 40.8817 | 45.3903 |
| Բերդ | town | 40.8838 | 45.3923 |
| Բյուրեղավան | town | 40.3128 | 44.5978 |
| Բյուրեղավան | town | 40.3199 | 44.5990 |
| Գավառ | town | 40.3514 | 45.1273 |
| Գորիս | town | 39.5052 | 46.3442 |
| Դիլիջան | town | 40.7417 | 44.8722 |
| Դիլիջան | town | 40.7447 | 44.8660 |
| Եղեգնաձոր | town | 39.7601 | 45.3302 |
| Եղվարդ | town | 40.3214 | 44.4814 |
| Եղվարդ | town | 40.3218 | 44.4826 |
| Թալին | town | 40.3837 | 43.8736 |
| Թալին | town | 40.3841 | 43.8783 |
| Թումանյան | town | 40.9969 | 44.6537 |
| Թումանյան | town | 41.0016 | 44.6509 |
| Իջևան | town | 40.8780 | 45.1437 |
| Իջևան | town | 40.8828 | 45.1509 |
| Ծաղկա‎ձոր | town | 40.5335 | 44.7202 |
| Կապան | town | 39.2076 | 46.4049 |
| Կապան | town | 39.2088 | 46.3963 |
| Հրազդան | town | 40.5183 | 44.7583 |
| Հրազդան | town | 40.5197 | 44.7501 |
| Ճամբարակ | town | 40.5973 | 45.3550 |
| Ճամբարակ | town | 40.6026 | 45.3542 |
| Մասիս | town | 40.0617 | 44.4428 |
| Մասիս | town | 40.0668 | 44.4285 |
| Մարալիկ | town | 40.5797 | 43.8698 |
| Մարալիկ | town | 40.5802 | 43.8708 |
| Մարտունի | town | 40.1387 | 45.3026 |
| Մարտունի | town | 40.1390 | 45.3055 |
| Մեծամոր | town | 40.1444 | 44.1192 |
| Մեծամոր | town | 40.1450 | 44.1214 |
| Մեղրի | town | 38.9013 | 46.2459 |
| Մեղրի | town | 38.9028 | 46.2445 |
| Նոյեմբերյան | town | 41.1720 | 44.9965 |
| Նոյեմբերյան | town | 41.1761 | 44.9994 |
| Նոր Հաճն | town | 40.2982 | 44.5831 |
| Նոր Հաճն | town | 40.3007 | 44.5804 |
| Չարենցավան | town | 40.4030 | 44.6469 |
| Չարենցավան | town | 40.4070 | 44.6433 |
| Ջերմուկ | town | 39.8330 | 45.6729 |
| Ջերմուկ | town | 39.8388 | 45.6713 |
| Սիսիան | town | 39.5218 | 46.0242 |
| Սիսիան | town | 39.5235 | 46.0236 |
| Սպիտակ | town | 40.8343 | 44.2648 |
| Ստեփանավան | town | 41.0075 | 44.3875 |
| Ստեփանավան | town | 41.0112 | 44.3845 |
| Սևան | town | 40.5485 | 44.9572 |
| Վաղարշապատ | town | 40.1628 | 44.2932 |
| Վայք | town | 39.6947 | 45.4586 |
| Վայք | town | 39.6955 | 45.4551 |
| Վարդենիս | town | 40.1806 | 45.7338 |
| Վարդենիս | town | 40.1846 | 45.7270 |
| Վեդի | town | 39.9138 | 44.7225 |
| Վեդի | town | 39.9162 | 44.7094 |
| Տաշիր | town | 41.1214 | 44.2842 |
| Քաջարան | town | 39.1510 | 46.1554 |
| Քաջարան | town | 39.1523 | 46.1542 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.

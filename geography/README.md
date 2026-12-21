# River lines of the geography pack

`rivers.geojson` holds the simplified lines of the 109 main rivers of Japan's first-class river systems
(一級水系) that the KanjiObsession app draws on its maps: one GeoJSON `MultiLineString` per river, with
the river's Wikidata id, Japanese name, reading, English name and length in kilometres. Coordinates are
longitude and latitude (WGS 84), rounded to three decimals.

## Licence and attribution

The lines are derived from [OpenStreetMap](https://www.openstreetmap.org/copyright) data:
**© OpenStreetMap contributors**.

This file is made available under the
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Any rights in
individual contents of the database are licensed under the
[Database Contents License](https://opendatacommons.org/licenses/dbcl/1-0/).

## How the lines were made

The main stems of the rivers were fetched through the Overpass API by their `wikidata` tag, side
streams left out, joined where pieces meet and simplified (Douglas–Peucker). The names, readings and
lengths come from [Wikidata](https://www.wikidata.org/) (CC0 1.0). The file is written by
`tools/geography_fetch.py rivers` in the KanjiObsession build pipeline.

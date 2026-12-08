# Area metadata files

The URL pattern for these files is:

`https://cdn.ons.gov.uk/maptiles/ap-geos/{version}/{gss_prefix}/{gss_code}.json`

For example, this URL returns a file for Norwich (non-metropolitan district):

[https://cdn.ons.gov.uk/maptiles/ap-geos/v5/E07/E07000148.json](https://cdn.ons.gov.uk/maptiles/ap-geos/v5/E07/E07000148.json)

The format described below, with children in groups, is version 5 (`ap-geos/v5`). Version 4 files have a flat `children` list, as `[{"areacd": string, "areanm": string}]`, and lower case `groupnm`/`typenm` names (eg. "local authority district").

## About these files

These GeoJSON files contain metadata and boundary polygons for individual geographic areas that are used by [Explore Local Statistics](https://www.ons.gov.uk/explore-local-statistics/) and [Build a custom area profile](https://www.ons.gov.uk/visualisations/customprofiles/).

_Note: An older/simpler area metadata format is also generated for [Census Maps](https://www.ons.gov.uk/census/maps/). Its structure is described in the next section._

Metadata includes name, GSS code and parent/child areas, centroid, bounding box and temporal validity (ie. start/end year, if relevant). They also include best-fits for Census 2021 statistical areas.*

The files are generated using [ONS Open Geography Portal](https://geoportal.statistics.gov.uk) data for a wide range of geographies from country level down to Output Area level ([see list below](#area-types-covered)). For Scotland and Northern Ireland, the files are only generated down to local authority level.

## File structure

### Current format

Properties marked _always_ are in every file. The others are left out of a file when they don't apply or have no value, so check that they exist before using them.

```json5
{
  "type": "Feature",
  "properties": {
    "areacd": string, // GSS code (always)
    "areanm": string, // Official name (all areas except Output Areas, which have no name)
    "areanmw": string, // Welsh name (only where one is published: most areas in Wales, plus eg. England, Scotland, Northern Ireland and the United Kingdom)
    "hclnm": string, // Commons Library name (only for MSOAs)
    "hclnmw": string, // Commons Library Welsh name (only for MSOAs in Wales)
    "areakm2": number, // Area in square kilometres, clipped to the coastline (left out if it rounds to 0, as for a few very small Output Areas)
    "bounds": [number, number, number, number], // Bounding box of area polygon, as [west, south, east, north] (always)
    "centroid": [number, number], // Centroid (pole of inaccessibility), as [longitude, latitude] (always)
    "start": number, // First year the area appears in (only for areas that are newer than the earliest year of boundaries for their type)
    "end": number, // Last year the area was in use (only for areas that have been replaced or abolished)
    "groupcd": string, // eg. "ltla" (always)
    "groupnm": string, // eg. "Lower tier/unitary authority" (always)
    "typecd": string, // GSS code prefix, eg. "E07" (always)
    "typenm": string, // eg. "Non-metropolitan district", often the same as "groupnm" (always)
    "successor": object, // Area that replaced this one, in form {"areacd": string, "areanm": string} (only for areas with an "end" that have a successor: areas that were abolished without one, eg. Cumbria county, have no "successor")
    "replaces": object[], // Areas that this one replaced, in form {"areacd": string, "areanm": string} (only for areas with a "start", and an empty array if it replaced nothing, eg. a new combined authority)
    "children": object[], // Child areas in groups, in form {"key": string, "label": string, "areas": object[]} (always: an empty array if the area has no children; see below)
    "child_typecds": string[], // Type codes of child areas, eg. ["E02", "E04", "E05"] (always: an empty array if the area has no children)
    "parents": object[], // Parents, starting with the closest, in form {"areacd": string, "areanm": string} (always: an empty array for the United Kingdom, the only area with no parent)
    "oa21cds": string[], // Census 2021 Output Area best-fit lookup* (only for areas in England and Wales; see below)
    "lsoa21cds": string[], // Census 2021 LSOA best-fit lookup* (only where the best-fit includes whole LSOAs)
    "msoa21cds": string[] // Census 2021 MSOA best-fit lookup* (only where the best-fit includes whole MSOAs)
  },
  "geometry": {
    "type": string, // "Polygon" or "MultiPolygon"
    "coordinates": [] // GeoJSON coordinates for the area boundary
  }
}
```

The areas in `successor`, `replaces`, `parents` and `children` have the same name properties as the area itself where they exist (`areanm`, `areanmw`, `hclnm` and `hclnmw`), so an Output Area child has only an `areacd`. Areas in `parents` also have a `start` and `end` where the parent has one, eg. `{"areacd": "E10000006", "areanm": "Cumbria", "end": 2022}`.

`start` and `end` are calendar years, worked out from the years of boundaries the files are made from. A new area's `start` is the first year it appears in, and a replaced area's `end` is the year before the first year it no longer appears in. Areas that exist in every year have neither.

A child area appears in `children` only if it's in use at the same time as its parent: the children of a current area are current areas, and the children of an area with an `end` are those in use in that year.

#### Census 2021 best-fits

Best-fits are made from the population-weighted centroids of Census 2021 Output Areas, so they're only in files for areas in England and Wales. They're left out for areas that cover the UK, Great Britain or England and Wales, for areas that cross the border with Scotland (Travel to Work Areas and Built-up Areas with K01 and K08 codes), and for areas that contain no Output Area centroid (eg. some small parishes, wards and Built-up Areas). Output Areas, LSOAs and MSOAs give their own code in the lookups for their own level and the levels below it, eg. LSOA E01000001 has `"oa21cds": ["E01000001"]` and `"lsoa21cds": ["E01000001"]`, and no `msoa21cds`.

#### Children

Each child area appears once, in one group. Groups are ordered from the largest kind of area to the smallest, and the areas in each group are sorted by name (by `hclnm` for MSOAs, and by code for Output Areas, which have no name). Each area is in form `{"areacd": string, "areanm": string}`, plus `areanmw`, `hclnm` and `hclnmw` where they exist (see above). Groups with no areas are left out, so an area with no children has `"children": []`.

The authorities that are immediate children of an area are one group, so that together they cover the area. Its `key` and `label` depend on what it contains:

| Contains | key | label |
|---|---|---|
| Combined authorities and other authorities | `cauth` | Upper tier/combined authority |
| Only combined authorities | `cauth` | Combined authority |
| Counties and other authorities | `utla` | Upper tier/unitary authority |
| Only counties | `cty` | County |
| Unitary authorities and/or districts | `ltla` | Lower tier/unitary authority |

Other children are grouped by area type, with the `groupcd` and `groupnm` of that type as `key` and `label` (eg. `wpc`, `wd`, `par`, `ttwa`, `bua`, `msoa`). For example, the North West (E12000002):

```json5
"children": [
  {"key": "cauth", "label": "Upper tier/combined authority", "areas": [
    {"areacd": "E06000049", "areanm": "Cheshire East"},
    {"areacd": "E06000050", "areanm": "Cheshire West and Chester"},
    // ...
  ]},
  {"key": "wpc", "label": "Parliamentary constituency", "areas": [/* ... */]},
  {"key": "ttwa", "label": "Travel to work area", "areas": [/* ... */]}
]
```

A combined authority can extend beyond its region (eg. Greater Lincolnshire, in the East Midlands, includes two unitary authorities in Yorkshire and the Humber), so the authorities can cover more than the area.

_*Census 2021 lookups are "compressed" based on the geography hierarchy at the time of that census. If all of the Output Areas in an LSOA are present, they are represented by that LSOA code. If all of the LSOAs in an MSOA are present, then they are replaced by the MSOA code, and so on up to national level. Local authorities that are new since 2021 are represented by the codes of the smaller areas that were merged to create them._

### Census Map legacy format

```json5
{
  "meta": {
    "code": string, // GSS code
    "name": string, // Official name
    "geotype": string // "LAD", "MSOA" or "OA"
  },
  "geo_json": {
    "type": "FeatureCollection",
    "features": [
    {
      "type": "Point",
      "id": "centroid",
      "coordinates": [number, number]}, // Area centroid
      "properties": null
    },
    {
      "type": "Feature",
      "id":"bbox",
      "geometry": {
        "type": "LineString",
        "coordinates": [[number, number], [number, number]] // Area bounding box
      },
      "properties": null
    },
    {
      "type": "Feature",
      "id":"boundary",
      "geometry": {
        "type": string, // "Polygon" or "MultiPolygon"
        "coordinates": [] // GeoJSON coordinates for the area boundary
      },
      "properties": null
    }
  ]
}
```

## Area types covered

The area types covered by area metadata files can be [found on this page](Area-types-covered.md).
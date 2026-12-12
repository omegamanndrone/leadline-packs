# Leadline region packs

Data files for testing the Leadline app, a trip log and wayfinding app.
**For testing only: this is not a public service.** The files may change
or move without notice, so please don't link to them or rely on them.

## What's here

- `index.json`: the packs and their files. Each file's name carries its
  checksum.
- `de/`: the DE region pack (Delaware). **Each file is one data set from
  one source**, kept apart. The app merges them on the phone.

Each `.bin` file is in Leadline's own compact format (`LLAD` for
addresses, `LLPL` for Places, `LLRD` for roads, `LLTR` for turn
restrictions, `LLCT` for traffic lights and stop signs, `LLSL` for speed
limits), which the app's code reads.

## Sources, credits and licenses, file by file

- **`addresses-nad-*.bin`:** from the U.S. Department of Transportation's
  National Address Database, used under its terms (re-use without
  limitation, provided as is). USDOT does not endorse this use.
- **`addresses-firstmap-*.bin`:** addresses from Delaware FirstMap's copy
  of the counties' addresses (County Roads and Addresses), only those the
  National Address Database's file lacks, provided as is under its
  disclaimer. This file holds no OpenStreetMap data, and the Open
  Database License does not apply to it.
- **`places-osm-*.bin`:** © OpenStreetMap contributors. A database derived
  from OpenStreetMap, and available under the
  [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
  ([OpenStreetMap's copyright page](https://www.openstreetmap.org/copyright)).
- **`places-firstmap-*.bin`:** points from Delaware FirstMap, the State of
  Delaware's maps (boat ramps, fishing access, park facilities, historical
  markers), provided as is under its disclaimer. This file holds no
  OpenStreetMap data, and the Open Database License does not apply to it.
- **`roads-osm-*.bin`:** the roads, tracks and paths of Delaware and about
  10 km around it, from OpenStreetMap's extracts of Delaware, Maryland, New
  Jersey and Pennsylvania (no speed limits: those come from DelDOT's own
  file, below). © OpenStreetMap contributors. A database derived from
  OpenStreetMap, and available under the
  [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **`turns-osm-*.bin`:** the turn restrictions ("no left turn", "only
  straight on" and the like) on those roads, from the same OpenStreetMap
  extracts, each tied to the roads file's points. © OpenStreetMap
  contributors. A database derived from OpenStreetMap, and available under
  the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **`controls-osm-*.bin`:** the traffic lights and stop signs at the
  roads' junctions, from the same OpenStreetMap extracts. © OpenStreetMap
  contributors. A database derived from OpenStreetMap, and available under
  the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **`limits-deldot-*.bin`:** Delaware's road speed limits from the
  Delaware Department of Transportation (DelDOT)'s own records, by way of
  Delaware FirstMap, the State of Delaware's maps (its "SPEED LIMIT"
  layer), provided as is under FirstMap's disclaimer. Not every number is
  on a sign: DelDOT records some as set by the Delaware Code or by a
  resolution, and for many it doesn't say. The app lays them on the roads
  on the phone. This file holds no OpenStreetMap data, and the Open
  Database License does not apply to it.

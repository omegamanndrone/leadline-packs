# Leadline region packs

Data files for testing the Leadline app, a trip log and wayfinding app.
**For testing only: this is not a public service.** The files may change
or move without notice, so please don't link to them or rely on them.

## What's here

- `index.json`: the packs and their files. Each file's name carries its
  checksum.
- `de/`: the DE region pack (Delaware).
- `eastern-shore/`: the Eastern Shore MD & VA region pack (Maryland's nine
  Eastern Shore counties, Cecil to Worcester, and Virginia's Accomack and
  Northampton), from the national sources and, for public land, the
  states' and counties' own.

In each, **each file is one data set from one source**, kept apart. The
app merges them on the phone.

Each `.bin` file is in Leadline's own compact format (`LLAD` for
addresses, `LLPL` for Places (format 2: listings, one per source,
which the app joins into businesses on the phone), `LLRD` for roads, `LLTR` for turn
restrictions, `LLCT` for traffic lights and stop signs, `LLSL` for speed
limits, `LLLD` for public land and preserves, `LLLG` for golf courses), which the app's code reads.

## Sources, credits and licenses, file by file

- **`addresses-nad-*.bin`:** from the U.S. Department of Transportation's
  National Address Database, used under its terms (re-use without
  limitation, provided as is). USDOT does not endorse this use.
- **`addresses-firstmap-*.bin`:** addresses from Delaware FirstMap's copy
  of the counties' addresses (County Roads and Addresses), only those the
  National Address Database's file lacks, provided as is under its
  disclaimer. This file holds no OpenStreetMap data, and the Open
  Database License does not apply to it.
- **`addresses-vgin-*.bin`:** addresses in Accomack and Northampton
  counties from the Virginia Geographic Information Network (VGIN)'s
  Virginia Address Points, only those the National Address Database's file
  lacks, under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
  This file holds no OpenStreetMap data, and the Open Database License does
  not apply to it.
- **`places-osm-*.bin`:** OpenStreetMap's listings of the pack's places
  (each with its kinds, its chain's Wikidata id, house number, the size
  of its outline and when someone last checked it on the ground), the
  pack's outline and its towns' names. With them,
  what the app's joining of the listings needs to know of the pack's
  states as a whole: the words it takes as place names (OpenStreetMap's
  towns and counties, the states' names, and the U.S. Census Bureau's
  places, which are public domain), and two short lists worked out on
  our computer from OpenStreetMap's listings together with
  `places-ours`'s sources (credited below): the local names listed so
  often they're a chain's, and the chains whose own store list holds
  enough of OpenStreetMap's stores to be trusted, and near which of their
  stores. These lists are kept
  here, in the open file, because they're counted from both. © OpenStreetMap
  contributors. A database derived
  from OpenStreetMap, and available under the
  [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
  ([OpenStreetMap's copyright page](https://www.openstreetmap.org/copyright)).
- **`places-ours-*.bin`:** Leadline's own listings of the pack's
  businesses: the Overture Maps Foundation's Places and the chains' own
  store lists from All The Places, each listing on its own (the closed ones
  marked; the lists' other entries nearby, such as a bank's ATMs, only to
  tell that a store is on its chain's list), cleaned on our computer with **no OpenStreetMap data**, so the
  Open Database License does not apply to it. **For the Leadline app only:
  not licensed for reuse, provided as is with no warranty, and it may
  change or go at any time.** Its sources, credited with their licenses:
  - the [Overture Maps Foundation](https://overturemaps.org/), Places
    theme (the release is in `index.json`), whose sources are under the
    [Community Data License Agreement, Permissive, Version 2.0](https://cdla.dev/permissive-2-0/)
    (Meta, Microsoft and others) and the
    [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)
    (Foursquare);
  - [All The Places](https://www.alltheplaces.xyz/), the chains' own store
    finders, under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- **`places-firstmap-*.bin`:** points from Delaware FirstMap, the State of
  Delaware's maps (boat ramps, fishing access, park facilities, historical
  markers), provided as is under its disclaimer. This file holds no
  OpenStreetMap data, and the Open Database License does not apply to it.
- **`roads-osm-*.bin`:** the roads, tracks and paths of the pack's ground
  and about 10 km around it, from OpenStreetMap's extracts of the states
  there (Delaware's from Delaware, Maryland, New Jersey and Pennsylvania;
  the Eastern Shore's from Maryland, Virginia, Delaware and Pennsylvania),
  with no speed limits (Delaware's come from DelDOT's own file, below). © OpenStreetMap contributors. A database derived from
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
- **`land-firstmap-*.bin`:** Delaware's public land (land a government
  owns or runs, with some public access) from Delaware FirstMap, the State
  of Delaware's maps: the land layers of DNREC (the Department of Natural
  Resources and Environmental Control) and the State's others, with the
  parks', wildlife areas' and forests' outlines, kinds, access, tracts,
  trails and roads, entrances, lots, buildings, hunting stands and blinds,
  and hunting access points. Provided as is under FirstMap's disclaimer. Not a survey: no
  property lines. This file holds no OpenStreetMap data, and the Open
  Database License does not apply to it.
- **`land-states-*.bin`:** the Eastern Shore's public land from the states'
  and counties' own public records. Maryland's: the Department of Natural
  Resources' lands, forests and trails, the counties' and towns' parks, and
  the lands they own, by way of MD iMAP, the State of Maryland's maps, and
  the counties' own maps; some town and county parks' outlines from its
  parcel map (the Department of Planning and the Department of Assessments
  and Taxation). Virginia's: land the state wildlife agency, the
  counties and the towns own, its outlines from the Virginia Geographic
  Information Network (VGIN)'s statewide parcels, and which are
  government-owned from Accomack and Northampton counties' public parcel
  records (Northampton's by way of Old Dominion University); which wildlife
  area each is part of is from the agency's own map (WMAs. 2026-12-23.
  Virginia Department of Wildlife Resources.). Some parks'
  names are from the counties' published parks and recreation plans, the
  Town of Berlin's own page, and Virginia's Department of Conservation and
  Recreation's Local Park Inventory. **Governments'
  land only: no private owner's name or land.** Provided as is. Not a
  survey: no property lines. This file holds no OpenStreetMap data, and the
  Open Database License does not apply to it.
- **`places-states-*.bin`:** the Eastern Shore's Places from the states' and
  counties' own public lists: landings (boat ramps, canoe and kayak launches,
  fishing piers and spots, docks and their restrooms, and where a fee or
  permit is needed) from the Maryland Department of Natural Resources' water
  access and public angler access lists and Accomack County's public access
  sites;
  public parking on the state's land, picnic sites, viewpoints, campsites and
  the like, and where horse riders park, from the Maryland Department of
  Natural Resources' own lists; the same in the national wildlife refuges from
  the US Fish and Wildlife Service's list of refuge property, and in
  Virginia's wildlife areas and on its wildlife trail from the state's
  wildlife agency (WMA Features, Birding and Wildlife Trail. 2026-12-23.
  Virginia Department of Wildlife Resources.);
  historical markers, their names and places, from the Maryland Department
  of Transportation and the Virginia Department of Historic Resources; and historic sites on public land from the Maryland
  Historical Trust's National Register list, by way of MD iMAP. Provided as
  is. This file holds no OpenStreetMap data, and the Open Database License
  does not apply to it.
- **`places-compiled-*.bin`:** Leadline's own small lists, put together from
  public documents where no list or map layer has the places. Northampton
  County, Virginia's landings: which there are and what's at each, from the
  county's public pages on boat ramps, fishing piers and kayak launches, each
  placed from the federal government's air pictures. Provided as is; the
  county has no part in it. This file holds no OpenStreetMap data, and the
  Open Database License does not apply to it.
- **`places-osm-play-*.bin`:** the playgrounds, courts and sports fields
  OpenStreetMap has on the Eastern Shore's public land. © OpenStreetMap
  contributors. A database derived from OpenStreetMap, and available under
  the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **`land-padus-*.bin`:** land the U.S. Geological Survey's Protected
  Areas Database of the United States lists on the pack's ground (PAD-US 4.1, USGS
  Gap Analysis Project, 2025; public domain): the public land a government
  owns or runs, and nature preserves a nonprofit owns, marked as such and
  **not public land: many are closed to the public**. The app shows it
  only where the states' own layers say nothing.
- **`golf-osm-*.bin`:** the pack's golf courses from OpenStreetMap: each
  course's outline and names, its holes (number, par, handicap and the
  hole's outline) and its bunkers, water hazards and greens. © OpenStreetMap
  contributors. A database derived from OpenStreetMap, and available under
  the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **`golf-state-*.bin`:** what the states know of golf. The Eastern Shore's:
  the names and spots of courses OpenStreetMap has no name for, from the
  State of Maryland's list of golf venues (Maryland Sports, by way of MD
  iMAP), and the names and spots of towns and communities from the U.S.
  Census Bureau's Gazetteer (public domain). Delaware's: golf courses from FirstMap, the
  State of Delaware's maps: the recreation areas used for golf, with who runs them
  where it says, the pro shops and park entrances at courses, and the
  towns' names. For two courses with no outline of their own, the shape of
  the state's parcels under their holes (the shape only: no owners, no
  parcel numbers; which parcels was picked where OpenStreetMap maps the
  holes). Provided as is under FirstMap's disclaimer.

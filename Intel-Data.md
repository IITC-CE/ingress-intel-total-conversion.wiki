This page contains technical details on data delivered by intel.

Data timestamp
==============

Most data from intel have a timestamp attached.

Map Data
--------

**Field**: match creation time (approx, fields closed simultaneously may not share the same timestamp, ~300ms diff)

**Link**: match last update: creation time or last created field

**Portal**: match last update: 
 - ✅ link from/to
 - ✅ resonator/mod deploy/upgrade
 - ✅ recharge/damage/decay
 - ✅ title/location/picture change
 - ✅ drone departure/arrival
 - ∼ picture vote (depends)
 - ❌ field (opposite portal)
 - ❌ drone (opposite portal)
 - ❌ history visited
 - ❓ history scout
 - ❓ description
 - ❓ scan

Comm Data
---------

Actions with same timestamp:
 - All link/field destruction messages related to a single portal
 - Resonator destruction on virus
 - Link closing one or two fields 
 - Capture and first deployed resonator
 - First capture/link/field with corresponding action

**Note**: comm timestamps **differ** from map entity timestamps

Tiles
=====

Portals are in tiles of level 15 only.

__TODO__  : ~square tiles // s2 cells and data redundancy

 Link length | Zoom/tile levels | S2 cell
 -|-|-
 < 300 | ≥13 | 13 (but 14 for zoom 15)
 < 800 | ≥12 | 13
 < 2,500 | ≥11 | 11
 < 5,000 | ≥9 | 10
 < 10,000 | ≥8 | 9
 < 60,000 | ≥7 | 7
 < 200,000 | ≥5 | 5
 ≥ 200,000 | ≥3 | 4

Meaning that for a link of length 8,000m, any tile of level ≥ 8 that intersects one of the 9-level S2 cells containing this link holds into its data this link.

A field is served if one of its link is long enough. The tiles holding it depends on this max length and the matching level S2 cells containing the fields (not only the links) following the same rule as links.

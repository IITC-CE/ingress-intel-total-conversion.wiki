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
 - Resonator destructions on virus
 - Link closing one or two fields 
 - Capture and first deployed resonator
 - First capture/link/field with corresponding action

**Note**: comm timestamps **differ** from map entitie timestamps

# Suggestions

*Deutsch: [Vorschläge](Vorschlaege)*

A suggestion is the grey icon with **?** on the map and the preselected value in the
[editor](Editor-Mode) panel. **Nothing is set automatically** – you pick or confirm the
value yourself.

## Sources

| Source | Suggests | Strength |
|---|---|---|
| `source:maxspeed`, `maxspeed:type`, `zone:maxspeed` or `maxspeed` = `CC:urban` / `CC:rural` / `CC:motorway` of the way's country (for Belgium also `BE-VLG:…` etc.) | that zone | strong |
| `highway=motorway` / `motorway_link` | the country's motorway value (`NL:rural`, `FR:rural` where there is none of its own) | strong |
| Town sign at the start or end of the way, with direction (see below) | urban or rural | strong |
| `urban=yes` / `urban=no` | urban / rural | medium |
| Joined sections with the same value at **both** ends (a gap in the tagging) | that zone | medium |
| `motorroad=yes` / `expressway=yes` (Poland) | `PL:expressway` | medium |
| Joined section at one end only | that zone | weak |
| `highway=living_street` or `living_street=yes` | urban | weak |

If two kinds have medium or strong hints that disagree, there is **no** suggestion and the
tooltip lists both. Joined sections with different values at the two ends are shown as a
note (“transition? check the town sign”).

Never used: `maxspeed=50` or any other number, `landuse=residential`, administrative
boundaries, the road class (except motorway / expressway).

## Town signs

Recognised on nodes of the way: `traffic_sign=city_limit`, `DE:310` and the entry signs of
NL, BE and PL (entering the built-up area), `DE:311` and the exit signs (leaving it), each
with `direction=forward/backward` or as `traffic_sign:forward` / `traffic_sign:backward`.

| Sign at | facing | way is |
|---|---|---|
| first node | forward, entry sign | urban |
| first node | backward, entry sign | rural |
| last node | forward, entry sign | rural |
| last node | backward, entry sign | urban |

Exit signs give the opposite. Without a direction there is only a note. A town sign
**inside** the way means the way runs through two zones: split it in iD at the sign; until
then no simplified input is offered.

iD only draws tagged nodes from zoom 16–17 on. When the panel is opened for a way that
reaches beyond the map, its nodes are read from the OSM API as well.

# Map and icons

*Deutsch: [Karte und Symbole](Karte-und-Symbole)*

## Colours

| Colour | Meaning |
|---|---|
| Green | An official value of the country is set and nothing contradicts it. |
| Yellow-green, icon with **~** | Valid but unusual: `urban` / `rural` on a `motorway_link`. A link keeps its class up to the junction, beyond the end of the motorway (in Germany sign 330.2); that part may lie in or outside a built-up area. |
| Red | `zone:traffic` is missing. |
| Yellow, icon with **!** | To be checked – see below. |
| Not coloured | The road class is not checked, or the road is outside Europe. |

Yellow means one of:

- a misspelt value (`De:urban`, `DE.rural`, `DEurban`) – the panel suggests the correct one,
- no traffic zone value at all (`DE:zone30`, `DE:30` – these belong to `zone:maxspeed` or
  `maxspeed:type`), or an unknown value,
- a value of another country, or of another Belgian region,
- a value that does not fit the road class (`DE:motorway` on a primary road, `DE:urban` on a
  motorway),
- `BE:urban` / `BE:rural` where Belgium uses the regional value,
- a conflict: `urban=no`, `source:maxspeed=DE:rural`, `maxspeed:type`, `zone:maxspeed` or a
  town sign at the end of the way say otherwise,
- a living street with a rural value,
- direction- or side-dependent tagging (`zone:traffic:forward/backward`, invalid
  `zone:traffic:left/right`),
- a way crossing a border, or `zone:traffic` on a road along a border (use `:left` /
  `:right` there).

## Zone icons

| Icon | Used for |
|---|---|
| <img src="images/neutral-urban.svg" height="24"> | urban (`CC:urban`) – a town sign with houses |
| <img src="images/neutral-rural.svg" height="24"> | rural (`CC:rural`) – a road between trees |
| <img src="images/DE-330.1.svg" height="24"> <img src="images/NL-G1.svg" height="24"> | motorway values – the country's official motorway sign (DE, NL, BE, PL), a neutral one elsewhere |

- **In colour:** the value is set.
- **Grey:** the value is missing; with **?** the grey icon shows the
  [suggestion](Suggestions). A grey circle with “?” means there is no suggestion.
- **!** to check, **~** unusual.
- A blue frame marks the way that is selected in iD or whose panel is open.

Hover over an icon for the value, the country (verified / not verified, editor beta /
prototype), the suggestion and its reasons, problems and notes. Click it to select the way
in iD and open the panel (see [Editor mode](Editor-Mode)).

## Legend and statistics

The legend (bottom right, can be dragged and folded) shows the colours, the country of the
view with its status, and the statistics for the **visible map area**: ways checked,
correct, unusual, without `zone:traffic`, to check, length checked, length without
`zone:traffic` and the coverage by length. Only the visible parts of the ways count; the
numbers never describe a whole country.

## Which roads are checked

motorway, trunk, primary, secondary, tertiary (each with `_link`), unclassified,
residential and living_street. service, pedestrian and track can be added in the
[settings](Settings). Footways, paths, cycleways and roads under construction or proposed
are never checked, nor are areas (`area=yes`). `highway=*` only decides which roads are
checked – never whether a road is urban or rural.

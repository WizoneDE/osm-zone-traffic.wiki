# Countries

*Deutsch: [Länder](Laender)*

| Country | Values | Status |
|---|---|---|
| Germany | `DE:urban`, `DE:rural`, `DE:motorway` | verified, editor beta |
| Netherlands | `NL:urban`, `NL:rural` (also on motorways) | verified, editor beta |
| Belgium | `BE-VLG:…`, `BE-WAL:…`, `BE-BRU:…` (`urban` / `rural`), `BE:motorway` | verified, prototype |
| France | `FR:urban`, `FR:rural` (also on motorways) | verified, prototype |
| Luxembourg | `LU:urban`, `LU:rural`, `LU:motorway` | verified, prototype |
| Poland | `PL:urban`, `PL:rural`, `PL:motorway`, `PL:expressway` | verified, prototype |
| other European countries | `CC:urban`, `CC:rural`, on motorways `CC:motorway` or `CC:rural` | not verified, prototype |

- **verified** – the values are documented on
  [Key:zone:traffic](https://wiki.openstreetmap.org/wiki/Key:zone:traffic) (checked
  2026-10-26 against revision 3108296 of 2026-10-24).
- **not verified** – no wiki entry; the general pattern `CC:urban` / `CC:rural` is assumed.
  Tagged values are still shown in colour, with the note in tooltip, panel and legend.
- **editor beta** – the [editor mode](Editor-Mode) can insert values.
- **prototype** – analysis only. The editor is enabled per country once its rules are
  confirmed.

Austria, Switzerland, Italy, Spain and the United Kingdom are not in the wiki (2026-10-26).
taginfo shows `CC:urban` / `CC:rural` in use in Finland, Hungary, Greece, Austria, Norway,
Switzerland and Czechia, none in Spain or the UK. Overseas territories are not covered.

## Belgium

Since the sixth state reform the regions set their own default limits off motorways, so
the values name the region: `BE-VLG` (Flanders), `BE-WAL` (Wallonia), `BE-BRU`
(Brussels-Capital). Motorways have the national `BE:motorway`. In `zone:traffic` the
regional values are used more than 300 times as often as `BE:urban` / `BE:rural`
(55,691 to 176 ways, taginfo 2026-10-26); `BE:urban` / `BE:rural` are marked yellow.

iD's country lookup knows Belgium but not its regions. The extension therefore contains
simplified borders of Flanders and Brussels from OpenStreetMap (© OpenStreetMap
contributors, ODbL); a point in Belgium in neither is in Wallonia. Close to a regional
border the region counts as not unique.

## How the country is found

iD's own country lookup (country-coder) is asked at several points along the way and to
both sides of it. Different countries along the way: the way crosses a border. Different
countries to the left and right: a road along the border, which takes
`zone:traffic:left` / `:right`. The country border only decides the national rules – never
whether a road is urban or rural.

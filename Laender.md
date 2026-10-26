# Länder

*English: [Countries](Countries)*

| Land | Werte | Status |
|---|---|---|
| Deutschland | `DE:urban`, `DE:rural`, `DE:motorway` | verified, Editor Beta |
| Niederlande | `NL:urban`, `NL:rural` (auch auf Autobahnen) | verified, Editor Beta |
| Belgien | `BE-VLG:…`, `BE-WAL:…`, `BE-BRU:…` (`urban` / `rural`), `BE:motorway` | verified, Prototyp |
| Frankreich | `FR:urban`, `FR:rural` (auch auf Autobahnen) | verified, Prototyp |
| Luxemburg | `LU:urban`, `LU:rural`, `LU:motorway` | verified, Prototyp |
| Polen | `PL:urban`, `PL:rural`, `PL:motorway`, `PL:expressway` | verified, Prototyp |
| übrige Länder Europas | `CC:urban`, `CC:rural`, auf Autobahnen `CC:motorway` oder `CC:rural` | not verified, Prototyp |

- **verified** – die Werte stehen auf
  [Key:zone:traffic](https://wiki.openstreetmap.org/wiki/DE:Key:zone:traffic) (geprüft am
  2026-10-26 gegen Revision 3108296 vom 2026-10-24).
- **not verified** – kein Wiki-Eintrag; angenommen wird das Muster `CC:urban` /
  `CC:rural`. Gesetzte Werte erscheinen trotzdem farbig, mit Hinweis in Tooltip, Panel und
  Legende.
- **Editor Beta** – der [Editor-Modus](Editor-Modus) kann Werte einfügen.
- **Prototyp** – nur Analyse. Der Editor wird je Land freigeschaltet, sobald seine Regeln
  bestätigt sind.

Österreich, Schweiz, Italien, Spanien und Großbritannien stehen nicht im Wiki
(2026-10-26). Laut taginfo werden `CC:urban` / `CC:rural` in Finnland, Ungarn,
Griechenland, Österreich, Norwegen, der Schweiz und Tschechien verwendet, in Spanien und
Großbritannien nicht. Überseegebiete sind nicht abgedeckt.

## Belgien

Seit der sechsten Staatsreform legen die Regionen ihre Standardgeschwindigkeiten abseits
der Autobahnen selbst fest; die Werte nennen deshalb die Region: `BE-VLG` (Flandern),
`BE-WAL` (Wallonien), `BE-BRU` (Brüssel-Hauptstadt). Autobahnen haben das nationale
`BE:motorway`. In `zone:traffic` werden die regionalen Werte über 300-mal so oft verwendet
wie `BE:urban` / `BE:rural` (55.691 zu 176 Ways, taginfo 2026-10-26); `BE:urban` /
`BE:rural` werden gelb markiert.

iDs Länderbestimmung kennt Belgien, aber nicht seine Regionen. Die Erweiterung enthält
deshalb vereinfachte Grenzen von Flandern und Brüssel aus OpenStreetMap
(© OpenStreetMap-Mitwirkende, ODbL); ein Punkt in Belgien in keiner der beiden liegt in
Wallonien. Nahe einer Regionsgrenze gilt die Region als nicht eindeutig.

## Wie das Land bestimmt wird

iDs eigene Länderbestimmung (country-coder) wird an mehreren Punkten entlang des Ways und
zu beiden Seiten gefragt. Verschiedene Länder entlang des Ways: der Way überquert eine
Grenze. Verschiedene Länder links und rechts: eine Straße entlang der Grenze, die
`zone:traffic:left` / `:right` braucht. Die Landesgrenze entscheidet nur über das nationale
Regelwerk – nie darüber, ob eine Straße innerorts oder außerorts liegt.

# Karte und Symbole

*English: [Map and icons](Map-and-Icons)*

## Farben

| Farbe | Bedeutung |
|---|---|
| Grün | Ein offizieller Wert des Landes ist gesetzt, nichts widerspricht ihm. |
| Gelbgrün, Symbol mit **~** | Gültig, aber ungewöhnlich: `urban` / `rural` an einem `motorway_link`. Ein Anschluss behält seine Klasse bis zur Kreuzung hinter dem Ende der Autobahn (in Deutschland Zeichen 330.2); dieser Teil kann inner- oder außerorts liegen. |
| Rot | `zone:traffic` fehlt. |
| Gelb, Symbol mit **!** | Prüfen – siehe unten. |
| Ohne Farbe | Die Straßenklasse wird nicht geprüft, oder die Straße liegt außerhalb Europas. |

Gelb heißt eines von:

- falsch geschriebener Wert (`De:urban`, `DE.rural`, `DEurban`) – das Panel schlägt den
  richtigen vor,
- gar kein Verkehrszonen-Wert (`DE:zone30`, `DE:30` – gehört zu `zone:maxspeed` oder
  `maxspeed:type`) oder ein unbekannter Wert,
- Wert eines anderen Landes oder einer anderen belgischen Region,
- Wert passt nicht zur Straßenklasse (`DE:motorway` an einer primary, `DE:urban` an einer
  Autobahn),
- `BE:urban` / `BE:rural`, wo Belgien den Wert der Region verwendet,
- Widerspruch: `urban=no`, `source:maxspeed=DE:rural`, `maxspeed:type`, `zone:maxspeed`
  oder eine Ortstafel am Ende des Ways sagen etwas anderes,
- verkehrsberuhigter Bereich mit Außerorts-Wert,
- richtungs- oder seitenabhängige Werte (`zone:traffic:forward/backward`, ungültige
  `zone:traffic:left/right`),
- Way über eine Grenze, oder `zone:traffic` an einer Straße entlang einer Grenze (dort
  `:left` / `:right` verwenden).

## Zonen-Symbole

| Symbol | Verwendet für |
|---|---|
| <img src="images/neutral-urban.svg" height="24"> | innerorts (`CC:urban`) – Ortstafel mit Häusern |
| <img src="images/neutral-rural.svg" height="24"> | außerorts (`CC:rural`) – Straße zwischen Bäumen |
| <img src="images/DE-330.1.svg" height="24"> <img src="images/NL-G1.svg" height="24"> | Autobahnwerte – amtliches Autobahnschild des Landes (DE, NL, BE, PL), sonst ein neutrales |

- **Farbig:** der Wert ist gesetzt.
- **Grau:** der Wert fehlt; mit **?** zeigt das graue Symbol den [Vorschlag](Vorschlaege).
  Ein grauer Kreis mit „?“ heißt: kein Vorschlag.
- **!** prüfen, **~** ungewöhnlich.
- Ein blauer Rahmen markiert den Way, der in iD ausgewählt ist oder dessen Panel offen ist.

Beim Darüberfahren erscheinen Wert, Land (verified / not verified, Editor Beta /
Prototyp), Vorschlag mit Gründen, Probleme und Hinweise. Ein Klick wählt den Way in iD aus
und öffnet das Panel (siehe [Editor-Modus](Editor-Modus)).

## Legende und Statistik

Die Legende (unten rechts, verschieb- und einklappbar) zeigt die Farben, das Land des
Ausschnitts mit seinem Status und die Statistik für den **sichtbaren Kartenausschnitt**:
untersuchte Ways, korrekt, ungewöhnlich, ohne `zone:traffic`, prüfen, untersuchte Länge,
Länge ohne `zone:traffic` und Abdeckung nach Länge. Es zählen nur die sichtbaren Wegteile;
die Zahlen beschreiben nie ein ganzes Land.

## Welche Straßen geprüft werden

motorway, trunk, primary, secondary, tertiary (jeweils mit `_link`), unclassified,
residential und living_street. service, pedestrian und track lassen sich in den
[Einstellungen](Einstellungen) dazunehmen. Fuß-, Rad- und sonstige Wege, Straßen im Bau
oder in Planung sowie Flächen (`area=yes`) werden nie geprüft. `highway=*` entscheidet nur,
welche Straßen geprüft werden – nie, ob eine Straße innerorts oder außerorts liegt.

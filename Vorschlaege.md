# Vorschläge

*English: [Suggestions](Suggestions)*

Ein Vorschlag ist das graue Symbol mit **?** auf der Karte und der vorausgewählte Wert im
Panel des [Editor-Modus](Editor-Modus). **Gesetzt wird nichts automatisch** – du wählst
oder bestätigst den Wert selbst.

## Quellen

| Quelle | schlägt vor | Stärke |
|---|---|---|
| `source:maxspeed`, `maxspeed:type`, `zone:maxspeed` oder `maxspeed` = `CC:urban` / `CC:rural` / `CC:motorway` des Landes (für Belgien auch `BE-VLG:…` usw.) | diese Zone | stark |
| `highway=motorway` / `motorway_link` | den Autobahnwert des Landes (`NL:rural`, `FR:rural`, wo es keinen eigenen gibt) | stark |
| Ortstafel am Anfang oder Ende des Ways, mit Richtung (siehe unten) | innerorts oder außerorts | stark |
| `urban=yes` / `urban=no` | innerorts / außerorts | mittel |
| Angrenzende Abschnitte mit gleichem Wert an **beiden** Enden (Lücke) | diese Zone | mittel |
| `motorroad=yes` / `expressway=yes` (Polen) | `PL:expressway` | mittel |
| Angrenzender Abschnitt nur an einem Ende | diese Zone | schwach |
| `highway=living_street` oder `living_street=yes` | innerorts | schwach |

Widersprechen sich mittlere oder starke Hinweise, gibt es **keinen** Vorschlag; der Tooltip
nennt beide. Unterschiedliche Werte an den beiden Enden erscheinen als Hinweis („Übergang?
Ortstafel prüfen“).

Nie verwendet: `maxspeed=50` oder andere Zahlen, `landuse=residential`,
Verwaltungsgrenzen, die Straßenklasse (außer Autobahn / Schnellstraße).

## Ortstafeln

Erkannt an Knoten des Ways: `traffic_sign=city_limit`, `DE:310` und die Ortseingangszeichen
von NL, BE und PL (Beginn der geschlossenen Ortschaft), `DE:311` und die Ortsausgangszeichen
(Ende), jeweils mit `direction=forward/backward` oder als `traffic_sign:forward` /
`traffic_sign:backward`.

| Zeichen am | Richtung | Way ist |
|---|---|---|
| ersten Knoten | vorwärts, Ortseingang | innerorts |
| ersten Knoten | rückwärts, Ortseingang | außerorts |
| letzten Knoten | vorwärts, Ortseingang | außerorts |
| letzten Knoten | rückwärts, Ortseingang | innerorts |

Ortsausgangszeichen ergeben das Gegenteil. Ohne Richtung gibt es nur einen Hinweis. Eine
Ortstafel **mitten** im Way heißt: der Way läuft durch zwei Zonen – in iD an der Tafel
teilen; bis dahin gibt es keine vereinfachte Eingabe.

iD zeichnet getaggte Knoten erst ab Zoom 16–17. Wird das Panel für einen Way geöffnet, der
über den Kartenausschnitt hinausreicht, werden seine Knoten zusätzlich aus der OSM-API
gelesen.

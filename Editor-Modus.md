# Editor-Modus

*English: [Editor mode](Editor-Mode)*

**Beta, standardmäßig aus.** In den [Einstellungen](Einstellungen) einschalten. Vorerst
funktioniert er in **Deutschland und den Niederlanden**; andere Länder sind nur Analyse
(Prototyp).

## Wert einfügen

1. Auf ein Zonen-Symbol klicken. Der Way wird in iD ausgewählt (seine Tags erscheinen in
   der Seitenleiste), und neben dem Symbol öffnet sich ein kleines Panel: Name,
   Straßenklasse, Land mit Status, aktueller Wert, Vorschlag mit Gründen, Probleme und
   Hinweise.
2. Einen Wert wählen. Der Vorschlag ist vorausgewählt; angeboten werden alle Werte des
   Landes, nicht zur Straßenklasse passende mit ⚠.
3. Hat der Way schon einen Wert, **Vorhandenen Wert … ersetzen** anhaken.
4. **In Tag-Textbox einfügen** klicken.

Wie immer gilt das Tag für den ganzen Way: ein Way, der über eine Ortstafel läuft, wird
vorher in iD geteilt.

Die Erweiterung

1. prüft, dass sich die Tags des Ways seit dem Öffnen des Panels nicht geändert haben,
2. stellt sicher, dass der Way in iD ausgewählt ist, und klappt den Tag-Bereich auf, falls
   nötig,
3. liest iDs Tag-Textbox (auch in der Listenansicht vorhanden) und prüft, dass sie genau
   die Tags des Ways zeigt,
4. hängt `zone:traffic=…` als neue letzte Zeile an oder ersetzt nur diesen einen Wert –
   alle anderen Zeilen bleiben, ein doppelter Schlüssel bricht ab,
5. lässt iD den Text übernehmen wie nach einer Eingabe und
6. prüft, dass iDs Daten des Ways jetzt genau die erwarteten Tags haben.

Das Panel meldet das Ergebnis. iD verbucht die Änderung wie jede andere: der
Speichern-Zähler steigt, **Rückgängig** (Strg/Cmd+Z) nimmt sie zurück. **Gespeichert oder
hochgeladen wird nichts** – prüfen und speichern machst du wie gewohnt in iD.

## Wann es keine vereinfachte Eingabe gibt

Das Panel zeigt dann den Grund statt der Eingabe; diese Fälle von Hand in iD bearbeiten:

- `zone:traffic:forward` / `:backward` oder andere richtungsabhängige Schlüssel,
- `zone:traffic:left` / `:right` (seitenabhängige Werte),
- Way über oder entlang einer Grenze,
- belgische Region nicht eindeutig (nahe einer Regionsgrenze),
- Wert eines anderen Landes, unbekannter Wert oder kein Verkehrszonen-Wert (`DE:zone30`),
- widersprüchliche Tags (`urban=*`, `source:maxspeed`, Ortstafel … sagen etwas anderes),
- Ortstafel mitten im Way,
- Way reicht über den Kartenausschnitt hinaus und seine ganze Geometrie lässt sich nicht
  aus der OSM-API lesen, oder seine lokalen Knoten weichen vom gespeicherten Stand ab,
- die Tag-Textbox wird gerade bearbeitet (erst fertig tippen).

## Warum die Textbox?

iD hat keine öffentliche Plugin-Schnittstelle, und an iDs interne Bearbeitungsfunktionen
kommt die Erweiterung auf openstreetmap.org nicht heran. Die Tag-Textbox ist iDs eigene
Eingabe: was dort ankommt, läuft durch iDs normale Änderungsverarbeitung, Prüfung und
Historie, genau wie getippt.

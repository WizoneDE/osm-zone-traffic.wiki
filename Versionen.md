# Versionen

*English: [Release history](Release-History)*

Vollständige Texte und Downloads: [Releases](https://github.com/WizoneDE/osm-zone-traffic/releases).

## 0.2.0 (2026-10-27)

Aufräumen im Code, keine Änderung im Verhalten.

- Verkehrszeichen und belgische Regionsgrenzen aus `content.js` in `generated/*.js`
  verschoben ([Entwicklung](Entwicklung#erzeugte-dateien)).
- Das Kartenskript ist in lesbare Abschnitte geteilt; ungenutzter Code entfernt.
- Zusätzlich zu Tests und `tsc` mit ESLint geprüft.

## 0.1.0 (2026-10-26)

Erste Version.

- Prüft `zone:traffic` an regulären Straßen in iD und färbt sie: korrekt, ungewöhnlich
  (urban/rural an Autobahn-Anschluss), fehlt, prüfen.
- [Zonen-Symbole](Karte-und-Symbole#zonen-symbole) auf den Straßen, grau mit
  [Vorschlag](Vorschlaege) aus `source:maxspeed`, `maxspeed:type`, `urban=*`, Straßenklasse,
  angrenzenden Abschnitten und Ortstafeln mit Richtung.
- Legende mit Statistik für den sichtbaren Kartenausschnitt.
- [Editor-Modus](Editor-Modus) (Beta, standardmäßig aus, DE und NL): fügt den gewählten Wert
  in iDs Tag-Textbox ein und prüft, dass iD ihn übernommen hat. Speichert und lädt nie hoch.
- [Länder](Laender): DE, NL, BE (Regionen aus eingebauten OSM-Grenzen), FR, LU, PL
  verified; übrige Länder Europas not verified.
- Einstellungs-Popup auf Deutsch und Englisch.

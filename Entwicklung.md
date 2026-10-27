# Entwicklung

*English: [Development](Development)*

## Dateien

| Datei | Zweck |
|---|---|
| `manifest.json` | Manifest V3, läuft nur auf `openstreetmap.org`, Berechtigung `storage` |
| `settings.js` | Einstellungen, Straßenklassen, Länderregeln, Ortstafeln – gemeinsam für Popup, Bridge und Karte |
| `bridge.js` | Isolierte Welt: liest `chrome.storage`, schickt Einstellungen und Tabellen an das Kartenskript |
| `content.js` | Seitenwelt: Regeln, Länderbestimmung, Färbung, Symbole, Panel, Tag-Textbox |
| `popup.html`, `popup.js` | Das Einstellungs-Popup |
| `generated/signs.js`, `generated/regions.js` | Verkehrszeichen und belgische Regionsgrenzen, von den Build-Skripten geschrieben, vor `content.js` geladen |
| `dev/test.js` | Tests für Regeln, Tag-Text und Geografie |
| `dev/signs/` | Autobahnschilder (Wikimedia Commons, gemeinfrei) und eigene neutrale Symbole |
| `dev/icon/` | Quelle des Symbolleisten-Icons |

`content.js` läuft in der Seitenwelt (`world: "MAIN"`), weil iD die Daten jedes Ways an
dessen SVG-Element ablegt (`path.__data__`), das nur Skripte dieser Welt lesen können.

## Prüfungen

```bash
node dev/test.js
node --check content.js
```

Zusätzlich werden die Skripte mit `tsc --checkJs --strict` geprüft
(`--target es2022 --lib es2022,dom,dom.iterable`) und mit ESLint 9 (ohne Prettier: die
dichten Tabellen bleiben, wie sie sind).

## Erzeugte Dateien

- **Verkehrszeichen** – nach Änderungen an `dev/signs/*.svg`: `node dev/build-signs.js`
  schreibt `generated/signs.js`.
- **Belgische Regionsgrenzen** – `node dev/build-regions.js` holt Flandern (Relation 53134)
  und Brüssel-Hauptstadt (54094) über die Overpass-API, vereinfacht sie auf 20 m und
  schreibt sie in `generated/regions.js` (© OpenStreetMap-Mitwirkende, ODbL). Eine
  gespeicherte Overpass-Antwort kann als Argument übergeben werden.

Das Manifest lädt beide Dateien direkt vor `content.js`; sie legen ihre Daten auf einer
globalen Variable ab, die `content.js` übernimmt und sofort entfernt.
- **Icons** – `node dev/build-icons.js` erzeugt `icons/*.png` aus `dev/icon/` mit Chrome im
  Headless-Modus.

## Länderregeln

Die Werte stehen in `OZT_COUNTRIES` / `OZT_UNVERIFIED` in `settings.js`. Bevor ein Land
verified wird oder den Editor bekommt, die OSM-Wiki-Seite
[Key:zone:traffic](https://wiki.openstreetmap.org/wiki/DE:Key:zone:traffic) und die
tatsächlich verwendeten Werte auf
[taginfo](https://taginfo.openstreetmap.org/keys/zone:traffic#values) prüfen und
`OZT_SOURCE` aktualisieren.

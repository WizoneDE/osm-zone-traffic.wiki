# Installieren

*English: [Installation](Installation)*

Die Erweiterung ist nicht im Chrome Web Store. Sie wird als entpackte Erweiterung geladen.

## Installieren

1. Das [neueste Release](https://github.com/WizoneDE/osm-zone-traffic/releases/latest)
   öffnen und *Source code (zip)* herunterladen. Entpacken.
2. `chrome://extensions` öffnen und oben rechts den **Entwicklermodus** einschalten.
3. **Entpackte Erweiterung laden** und den entpackten Ordner wählen (der mit
   `manifest.json`). Unter Windows legt **Alle extrahieren** darin einen zweiten,
   gleichnamigen Ordner an; den inneren wählen, sonst meldet Chrome, die Manifest-Datei
   fehle.
4. [openstreetmap.org](https://www.openstreetmap.org) öffnen, **Bearbeiten** (iD) klicken
   und die Seite einmal neu laden.

Die regulären Straßen sind jetzt gefärbt, und das Symbol in der Symbolleiste (eine
geteilte Ortstafel auf grün-roter Straße) öffnet die [Einstellungen](Einstellungen).

## Aktualisieren

1. Das neue *Source code (zip)* herunterladen und über den alten Ordner entpacken (oder in
   einen neuen Ordner, den du stattdessen lädst).
2. In `chrome://extensions` auf der Karte der Erweiterung den Pfeil zum Neuladen klicken.
3. Den iD-Tab neu laden.

Die Einstellungen bleiben erhalten.

## Voraussetzungen

- Ein aktuelles Chrome oder ein anderer Chromium-Browser mit Manifest V3 (Edge, Brave …).
- Der Editor iD auf `openstreetmap.org` / `www.openstreetmap.org`. Andere Seiten bleiben
  unberührt.

## Zusammen mit OSM Maxspeed Colors

[OSM Maxspeed Colors](https://github.com/WizoneDE/osm-maxspeed-colors) färbt die Straßen
ebenfalls. Nutze jeweils eine der beiden und schalte die andere in `chrome://extensions`
oder in ihrem Popup aus.

## Erste Schritte

1. Auf Zoomstufe 16 oder mehr hineinzoomen – erst dann zeigt iD Wege.
2. Mit der Maus über ein Zonen-Symbol fahren: Wert, Land und Gründe erscheinen.
3. Zum Ergänzen im Popup den [Editor-Modus](Editor-Modus) einschalten (vorerst Deutschland
   und Niederlande).

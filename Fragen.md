# Häufige Fragen

*English: [FAQ](FAQ)*

**Ändert oder lädt die Erweiterung meine Daten hoch?**
Nein. Sie speichert nie, lädt nie hoch und teilt nie Ways. Im Editor-Modus schreibt sie
nur den gewählten Wert in iDs Tag-Textbox; iD behandelt das wie eine Eingabe, gespeichert
wird in iD.

**Warum ist eine Straße rot, obwohl sie offensichtlich im Ort liegt?**
Rot heißt nur: `zone:traffic` fehlt. Ob eine Straße innerorts liegt, wird nie aus
Straßenklasse, Tempolimit oder Bebauung abgeleitet. Das graue Symbol kann einen Vorschlag
aus anderen Tags tragen.

**Warum ist diese Straße gelb?**
Mit der Maus über ihr Symbol fahren: der Tooltip nennt die Probleme (falsch geschriebener
Wert, Wert eines anderen Landes, Widerspruch zu `urban=*` oder `source:maxspeed`, Way über
eine Grenze …). Siehe [Karte und Symbole](Karte-und-Symbole#farben).

**Warum gelbgrün an einem Autobahn-Anschluss?**
`urban` / `rural` an einem `motorway_link` kann hinter dem Ende der Autobahn richtig sein,
ist aber ungewöhnlich – einen zweiten Blick wert.

**Warum gibt es keinen Vorschlag?**
Kein brauchbarer Hinweis, oder zwei Hinweise widersprechen sich (etwa `urban=yes` und
`source:maxspeed=DE:rural`). Dann entscheidest du.

**Warum bietet das Panel keine Eingabe an?**
Das Panel nennt den Grund – siehe
[Editor-Modus](Editor-Modus#wann-es-keine-vereinfachte-eingabe-gibt). Außerhalb von
Deutschland und den Niederlanden ist der Editor noch nicht freigegeben.

**Warum „not verified“ für Österreich oder die Schweiz?**
Ihre Werte stehen noch nicht im OSM-Wiki. Werte nach dem Muster `AT:urban` werden trotzdem
angezeigt, als nicht verifiziert markiert.

**Warum ändert sich die Statistik beim Verschieben der Karte?**
Sie gilt nur für die sichtbaren Wegteile im aktuellen Ausschnitt.

**Die Farben von OSM Maxspeed Colors sind weg.**
Beide Erweiterungen färben die Straßen; nutze jeweils eine.

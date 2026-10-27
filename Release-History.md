# Release history

*Deutsch: [Versionen](Versionen)*

Full notes and downloads: [Releases](https://github.com/WizoneDE/osm-zone-traffic/releases).

## 0.2.0 (2026-10-27)

Code cleanup, no change in behaviour.

- Sign artwork and Belgian region borders moved from `content.js` into `generated/*.js`
  ([Development](Development#generated-files)).
- The map script is split into readable sections; unused code removed.
- Checked with ESLint in addition to the tests and `tsc`.

## 0.1.0 (2026-10-26)

First version.

- Checks `zone:traffic` on regular roads in iD and colours them: correct, unusual
  (urban/rural on a motorway link), missing, to check.
- [Zone icons](Map-and-Icons#zone-icons) on the roads, grey with a
  [suggestion](Suggestions) from `source:maxspeed`, `maxspeed:type`, `urban=*`, the road class,
  joined sections and town signs with their direction.
- Legend with statistics for the visible map area.
- [Editor mode](Editor-Mode) (beta, off by default, DE and NL): inserts the chosen value into
  iD's tag text box and checks that iD took it over. Never saves or uploads.
- [Countries](Countries): DE, NL, BE (regions from built-in OSM borders), FR, LU, PL verified;
  other European countries not verified.
- Settings popup in German and English.

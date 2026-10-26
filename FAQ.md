# FAQ

*Deutsch: [Häufige Fragen](Fragen)*

**Does the extension change or upload my data?**
No. It never saves, never uploads, never splits ways. In editor mode it only puts the value
you chose into iD's tag text box; iD treats that like typing, and you save in iD.

**Why is a road red although it is obviously in town?**
Red only means `zone:traffic` is missing. Whether a road is urban is never derived from the
road class, the speed limit or buildings. The grey icon may carry a suggestion from other
tags.

**Why is this road yellow?**
Hover over its icon: the tooltip lists the problems (misspelt value, value of another
country, conflict with `urban=*` or `source:maxspeed`, crossing a border …). See
[Map and icons](Map-and-Icons#colours).

**Why yellow-green on a motorway link?**
`urban` / `rural` on a `motorway_link` can be right beyond the end of the motorway, but it is
unusual – worth a second look.

**Why is there no suggestion?**
No usable hint, or two hints disagree (for example `urban=yes` and
`source:maxspeed=DE:rural`). Then you decide.

**Why does the panel not offer the input?**
The panel names the reason – see [Editor mode](Editor-Mode#when-no-simplified-input-is-offered).
In countries other than Germany and the Netherlands the editor is not enabled yet.

**Why “not verified” for Austria or Switzerland?**
Their values are not documented in the OSM wiki yet. Values in the pattern `AT:urban` are
still shown, marked as not verified.

**Why do the statistics change when I move the map?**
They only cover the visible parts of the ways in the current view.

**The colours of OSM Maxspeed Colors are gone.**
Both extensions colour the roads; use one at a time.

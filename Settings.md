# Settings

*Deutsch: [Einstellungen](Einstellungen)*

Click the toolbar icon to open the popup. Every change applies at once to all open iD tabs.

| Setting | Default | Meaning |
|---|---|---|
| Colour the roads | on | Colours the checked roads. Off: the extension shows nothing. |
| Zone icons | on | Draws the [zone icons](Map-and-Icons#zone-icons) on the roads. |
| Legend on map | on | The legend box at the bottom right. |
| Statistics in the legend | on | Counts and lengths for the visible area. |
| correct / unusual / missing / check | all on | Which statuses are shown on the map and in the legend. |
| Editor mode (beta) | **off** | Clicking an icon offers to insert a value ([Editor mode](Editor-Mode)); DE and NL only. |
| Road classes checked | see [Map and icons](Map-and-Icons#which-roads-are-checked) | One checkbox per `highway=*` value; service, pedestrian and track are off. |
| Countries | – | Read only: status per country (verified / not verified, editor beta / prototype) and the wiki revision. |
| Language | Deutsch | Language of popup, legend, tooltips and panel (Deutsch / English). |

Settings are stored with `chrome.storage.sync` and follow your Chrome profile. The position
and folded state of the legend are remembered per site.

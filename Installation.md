# Installation

*Deutsch: [Installieren](Installieren)*

The extension is not in the Chrome Web Store. You load it as an unpacked extension.

## Install

1. Open the [latest release](https://github.com/WizoneDE/osm-zone-traffic/releases/latest)
   and download *Source code (zip)*. Unpack it.
2. Open `chrome://extensions` and switch on **Developer mode** (top right).
3. Click **Load unpacked** and choose the unpacked folder, the one that contains
   `manifest.json`. On Windows, **Extract All** creates a second folder of the same name
   inside the first; choose the inner one, or Chrome reports that the manifest file is
   missing.
4. Open [openstreetmap.org](https://www.openstreetmap.org), click **Edit** (iD) and reload
   the page once.

The regular roads are now coloured, and the toolbar icon (a split town sign on a
green/red road) opens the [settings](Settings).

## Update

1. Download the new *Source code (zip)* and unpack it over the old folder (or into a new
   folder that you load instead).
2. In `chrome://extensions`, click the reload arrow on the extension's card.
3. Reload the iD tab.

Your settings are kept.

## Requirements

- A current Chrome or another Chromium browser with Manifest V3 (Edge, Brave …).
- The iD editor on `openstreetmap.org` / `www.openstreetmap.org`. Other sites are not
  touched.

## Together with OSM Maxspeed Colors

[OSM Maxspeed Colors](https://github.com/WizoneDE/osm-maxspeed-colors) colours the roads as
well. Use one of the two at a time: switch the other one off in `chrome://extensions` or in
its popup.

## First steps

1. Zoom in to level 16 or more – iD only shows ways from there.
2. Hover over a zone icon for the value, the country and the reasons.
3. To add values, switch on the [editor mode](Editor-Mode) in the popup (Germany and the
   Netherlands for now).

the user guide covers the following topics:
- [Installation](#installation)
- [General Usage](#general-usage)
- [Chat](#chat)
- [Map Display](#map-display)
- [Map Status / Updates](#map-status)
- [Sidebar](#sidebar)
- [Common questions](#common-questions)
- [Bugs and help requests](#reporting-bugs--i-need-more-help)
- [Plugins](#plugins)



# Installation
[This is covered on a separate wiki page called _Installation_. Please see there.](Installation)



# General Usage
- many things have more information in tooltips. Let your cursor rest over stuff to show the tooltip. *Hint:* your cursor changes into a question mark / help cursor if there’s a tooltip available.
- single left click on portals to show details.
- double left click on portals to zoom in to them.



# Chat
The chat is split up into several categories. It usually only shows messages for the current map view. It may lag behind if Niantic’s servers are slow. It also has a minimum radius of six km. This means that even if you zoom in very much, it will still show messages from a larger area around you.

**The chat categories are:**
- _all_: shows all messages
- _faction_: shows messages for own faction (e.g. only Resistance can read Resistance messages)
- _alerts_: shows only the latest automated message per user

**Posting messages:**
- You can post in the _all_ and _faction_ categories only.
- Your message will be tagged with the coordinates in the center of the map.
- Your zoom level does not matter. Zooming out will not show your messages to more users.
- You can tab-complete user names. Simply type the first few letters, then hit tab. Case doesn’t matter, but the nick must be loaded ("visible") and the start must be unique. I.e. you can’t type `s[TAB]` and have it auto-complete if there two players called _Simon_ and _Sarah_ present. It works anywhere in the message and supports the `@playername` syntax. If used at the beginning of a message it will tab complete to `playername: ` (note colon and space).



# Map Display
You can customize many aspects of how the map is rendered in the layer chooser.

**Layer Chooser:**
The layer chooser is available from the icon in the top right corner, left of the sidebar. On smartphones, it’s in the top left corner. The panel is divided into 2 parts. The first one is the background maps and you can only have one of them active at a time. The entries in the second part can be displayed in any combination you like. *Hint:* Modifier-click an entry to quickly hide all other layers. The modifier may be either of these: shift, ctrl, alt, meta. Modifier-click the entry again to select all layers. Long-clicking (_click and hold_) an entry works as well and is mainly useful on mobile.

**Background / Street Map / Base Layer:**
All these refer to the same thing. The base layer is stored across sessions. The default one uses OpenStreetMap data with a style that resembles the default Ingress one. There are other styles available. The layers from Google Maps are available as well.

**Portals:**
You can filter portals by level. Select the ones you want to see in the layer chooser. If lower level portals are striked-through, this means you need to zoom in further to see them. This is a server limitation, not one in IITC. Your settings are discarded after a reload.

**Resonators:**
Resonators are shown at their actual positions if you zoom in close enough. They become lighter the less energy they have left. They are color coded to show their level.

**Fields / Links:**
They are handled the same way portals are, see above.

**Other:**
When you select (i.e. left click) a portal its outer ring becomes red. There’s also a small yellow circle around it which depicts the hack range. You need to be in hack range to hack the portal or upgrade its resonators or mods.

If you are zoomed out quite a bit, there’s a larger red circle. This is the link range. Only portals within this link range can be linked while standing at the selected portal. [Click the range in the sidebar to zoom to link range for the selected portal](#random-details).

On **smartphones** you can press-and-hold a portal to select it and immediately switch to the portal details section. A short touch or press works just like a click in the desktop version.

**Note** that plugins may also add themselves to the layer chooser.



# Map Status
It shows if there are operations currently pending. This includes chat updates as well as map data requests. Updates happen every 45s to 90s, depending on how far zoomed in you are. Zoom in closer for faster updates.

It also shows which portals are being loaded/shown. Zoom in to see lower level portals. This is a limit of both the server and IITC. The server will only send low level portals if zoomed in enough. Portals levels that cannot be shown are also striked through in the layer chooser.

**Failures:** If a data request failed, it is retried once. Only if the retry fails as well, a _failure_ message is shown in the map status. You can either wait for the next automatic update or move the map a little. Also try to zoom in to request less data, which makes it less likely that the servers fail. The failure counter is reset on the next auto update or if you move the map.

## No portals on the map
- Check that the portal layers are turned on in the layer chooser.
- Look at the map status in the bottom right corner: some requests may have failed. Move the map or wait for the next update.
- Niantic may have changed the Intel map in a way that broke IITC. Reload the page; if that doesn't help, check the [IITC News](https://t.me/iitc_news) channel.

## Debug data tiles
The _DEBUG Data Tiles_ layer shows how map data is loaded. The data comes from the server in square tiles.

The **outline** shows the state of the request:
- Blue: requested, waiting for the response
- Grey: queued, waiting for other requests to finish
- Green: request succeeded, or cached data is fresh
- Red: dark red for a failed request, lighter red for a timeout of a single tile

The **fill** shows the state of the data:
- Blue: requested, waiting for the response
- Grey: queued, waiting for other requests to finish
- Green: request succeeded
- Yellow: data from cache
- Red: request failed and there is no cached data

The map status summarises this: _Done_ if all requests succeeded (all green outlines), _Out of date_ if some failed but cached data was used (red outline, yellow fill), _Error_ if some failed with no cached data (red outline, red fill). Its tooltip gives more details.



# Sidebar
The sidebar is mainly used to show game stats and portal details. However, it also allows you to perform certain actions.

### General usage:
- single click a portal to show details about it in the sidebar.
- on smartphones the sidebar is available in the *info* tab. On the map, press-and-hold a portal to select it and immediately switch to the info tab.
- the portal information is updated automatically, as long as the selected portal is kept in view and you do not zoom out too much.
- the sidebar may be collapsed. Click the triangle button that stands out at the left hand side.
- the sidebar **can be scrolled** if your screen is too small. Use your scroll wheel.
- almost everything has tooltips. See [General usage](#general-usage) above.

### Details:
Starting from the top, the sidebar shows this information:

#### logged in user, global MU, search
- Details about you, the logged in user. This is only updated if you reload the page. This is a limitation of Ingress, not IITC.
  - it shows your current level followed by your nickname
  - hovering over your nickname allows you to sign out
  - to the right, it shows to percentages. The upper one, e.g. `XM: 37%` tells you how much your XM bar is filled. The lower one, e.g. `level: 37%` tells you that you have gathered 37% of the AP required for the next level. It shows _max level_ if you have reached max level.
  - the tooltip mainly shows you absolute numbers instead of percentages. It also shows how many invites you have.
- The next bar is a visual representation of global MindUnits (MU) per faction. It is updated every now and then. The tooltip shows the absolute MU count per faction.
- Search Location: You can search for continents, countries, cities, street addresses, portal names, location, etc. If there is at least one result your are taken to the most likely immediately. There is no feedback if the entered location was not found. Rule of thumb: if it takes longer than three seconds, try again.  [Read about supported formats in the user guide for this service](https://wiki.openstreetmap.org/wiki/Nominatim).

#### Portal details.
- Portal name, may be abbreviated by the server if it’s too long.
- Portal image. Can be clicked to show the full image. The tooltip may show attribution data for the portal image, if available.
- Portal level is located in the upper right corner and may overlay the image.

- Portal mods are shown in right below the portal image. An empty box means that this slot is free and no mod is installed. Otherwise the name of the installed mod is displayed. The color depends on the rare-ness of the mod. Each slot has its own tooltip that shows mod specific details and who installed it.

##### random details
_Random Details_ are displayed in four columns. The outer ones show the data while the inner ones are the titles.

- owner: who deployed the first resonator after it has been neutral/unclaimed.
- since: when was the first resonator deployed after it has been neutral/unclaimed. The reasonators decay every 24hrs from capture. Move the cursor over it to show the full date time.
- range: shows how far links made from this portal can be. Click on the value to zoom out to link range. The red circle shows how far links may reach.
- energy: shows current and maximum energy if fully charged. The tooltip contains the exact numbers.
- links: shows incoming and outgoing links. The tooltip explains the icons.
- reso dist: shows the average distance the resonators have to the portal.
- fields: how many fields are connected to this portal
- AP Gain: estimate of how many AP you gain if you take down this portal and deploy resonators of your own faction. Tooltip breaks this number down into parts.

##### Resonators
The nickname to the left and right show who deployed this resonator. The bars in the middle indicate the charge of each resonator. The color depends on the level, which is also shown in the bar. The tooltip repeats some of that data along with other details. The top left resonator is the north one, top right is north east and so on. They are roughly ordered like they appear on a normal map:
```
   N   NE
  NW   E
   W   SE
  SW   S
```

#### portal related links
- Portal link: use it show others a portal. IITC users will automatically zoomed to the location and shown portal details as soon as they’re available. Vanilla map users will only be zoomed to location.
- Copy scanner link: copies the portal link for Ingress Prime.
- Map links: Shows you a QR-Code containing the geolocation of the portal as well as a link for Google Maps and Openstreetmap. If your QR-Code App supports GEO-codes (most do) you can scan it and pass the portal location directly to a routing-app.

#### Redeeming, General Links and functions
- Redeem code: allows you to redeem codes to receive goodies. If you copied them from the Internet, they are probably invalid already.
- Toolbox: plugins may add links here. The default ones are:
  - About IITC - opens a window with information about the IITC version number, useful links and a list of installed plugins.
  - Artifacts - if there are artifacts on the map, this window shows their list.
  - Ornaments Opt - allows you to hide some of the ornament types on the map.
  - Permalink - use it to show your current map view to others. Does not select a portal. Works with the normal intel map, too.
  - Region scores - displays the faction scores of the region currently open on the map.



# Common questions
## Will I be banned for using IITC?
IITC, like any unofficial software, is against the Ingress Terms of Service. However, Niantic has tolerated IITC for many years.
We don't know of confirmed bans for using IITC alone: when players report a ban, it usually turns out to be for something else, such as GPS spoofing, bots, or sharing an account.

Still, be careful: don't post IITC screenshots in official Ingress channels.

## Isn't using IITC cheating?
IITC only shows data that the Ingress servers already send to the Intel map in your browser, in a more convenient form.
The same data can be seen in the browser's developer tools.
IITC is available to both factions, so neither side gets an advantage from it.

## Can I use IITC for Pokémon GO?
No. IITC shows the Ingress Intel map, and Ingress portals no longer match Pokémon GO PokéStops and Gyms: the location databases of the two games have drifted far apart.
A Pokémon GO account also can't sign in to the Intel map.



# Reporting Bugs / I need more help
[Please refer to the _how to I report bugs_ guide here](Reporting-Bugs). It also may even help you solve your issue.



# Plugins
IITC can be extended with various plugins. View [the _Plugins_ page](Plugins) to see which ones are available.
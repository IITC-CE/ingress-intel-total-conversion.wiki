This guide provides step-by-step instructions on migrating existing IITC plugins to the new IITC API, introduced to replace previous internal `window.*` namespace functions with a more powerful and user-friendly `IITC.*` namespace.

# Best Practices

1. **Checking for API Availability:** 
   Instead of checking the IITC build date or version to determine if a certain API is available, check for the existence of the method itself.

   **Bad Practice:**
   ```javascript
   if (iitcBuildDate <= '2023-11-20-071719') { /* ... */ }
   ```

   **Good Practice:**
   ```javascript
   if (typeof IITC !== 'undefined' && typeof IITC.toolbox !== 'undefined') { /* ... */ }
   ```

2. **Avoid Overwriting or Modifying API Methods:** 
   If the existing API does not meet your requirements, instead of modifying or overwriting the API methods, submit an issue requesting the needed functionality. This ensures the future compatibility of your plugin with API updates and improves compatibility with other plugins.

# IITC API Overview



## Filters API

**Introduced in IITC-CE v0.38.0**

The Filters API allows hiding intel entities based on their properties (e.g., faction, health, timestamp). It provides a two-level API: a set of named filters that apply globally and a low-level API for generic purposes.

**Example Usage:**
```javascript
{ portal: true, data:  ['not', { history: { scoutControlled: false }, ornaments: ['some', 'sc5_p'] }] }
```
This filter configuration hides all portals except those never scout controlled and having a scout volatile ornament.

**Documentation:** [Filters API Documentation](https://iitc-ce.github.io/ingress-intel-total-conversion/IITC.filters.html)



## Toolbox API

**Introduced in IITC-CE v0.38.0**

The Toolbox API facilitates the management of plugin buttons in the toolbox, allowing for the addition, editing, deletion of buttons, and sorting order modification.

**Example Replacement:**
Instead of directly manipulating the DOM to add buttons:
```javascript
$('#toolbox').append('<a onclick="window.plugin.myplugin.openDialog(); return false;">Test Button</a>');
```
Use the Toolbox API like this:
```javascript
IITC.toolbox.addButton({
  id: 'mybtn',
  label: 'Test Button',
  action: window.plugin.myplugin.openDialog
});
```

**Documentation:** [Toolbox API Documentation](https://iitc-ce.github.io/ingress-intel-total-conversion/IITC.toolbox.html)



## Comm API

**Introduced in IITC-CE v0.39.0**

The introduction of the IITC.comm API primarily aims at enhancing support and simplifying the codebase. The previous window.chat namespace has been divided into two segments: the chat interface and tab management remains under window.chat, while functionalities related to in-chat messages have been migrated to the IITC.comm API.

To ensure backward compatibility, a proxy has been implemented that redirects calls from the deprecated window.chat functions to the new IITC.comm. Note that if a plugin overrides a deprecated window.chat function, it is automatically overridden in IITC.comm as well. This ensures that plugins work in most cases but may introduce issues due to the use of outdated code.

### Changes to `window.chat` functions and variables

- **Removed:**
  - `window.chat._oldBBox`
  - `window.chat.handlePublic`, `window.chat.handleFaction`, `window.chat.handleAlerts`
  - `window.chat._requestPublicRunning`, `window.chat._requestFactionRunning`, `window.chat._requestAlertsRunning`

- **Deprecated:**
  - `window.chat.tabToChannel`
  - Use `IITC.comm.renderMsgRow` instead of `window.chat.renderMsg`
  - Use `IITC.comm._channelsData.all`, `IITC.comm._channelsData.faction`, and `IITC.comm._channelsData.alerts` instead of `window.chat._public`, `window.chat._faction`, and `window.chat._alerts`

- **Replacements and recommendations:**
  - Use `IITC.comm.requestChannel` instead of `window.chat.requestPublic`, `window.chat.requestFaction`, `window.chat.requestAlerts`
  - Use `IITC.comm.renderChannel` instead of `window.chat.renderPublic`, `window.chat.renderFaction`, `window.chat.renderAlerts`
  - Internal methods like `window.chat.genPostData` and `window.chat.writeDataToHash` moved to `IITC.comm` and are available for backward compatibility only

- **Moved functions**
  - `window.chat.parseMsgData` - moved to `IITC.comm.parseMsgData`
  - `window.chat.renderText` - moved to `IITC.comm.renderText`
  - `window.chat.getChatPortalName` - moved to `IITC.comm.getChatPortalName`
  - `window.chat.renderFactionEnt` - moved to `IITC.comm.renderFactionEnt`
  - `window.chat.renderPlayer` - moved to `IITC.comm.renderPlayer`
  - `window.chat.renderMarkupEntity` - moved to `IITC.comm.renderMarkupEntity`
  - `window.chat.renderMarkup` - moved to `IITC.comm.renderMarkup`
  - `window.chat.renderData` - moved to `IITC.comm.renderData`
  - `window.chat.renderPortal` - moved to `IITC.comm.renderPortal`, with customizable string template
  - `window.chat.renderTimeCell` - moved to `IITC.comm.renderTimeCell`, with customizable string template
  - `window.chat.renderNickCell` - moved to `IITC.comm.renderNickCell`, with customizable string template
  - `window.chat.renderMsgCell` - moved to `IITC.comm.renderMsgCell`, with customizable string template
  - `window.chat.renderMsgRow` - moved to `IITC.comm.renderMsgRow`, with customizable string template
  - `window.chat.renderDivider` - moved to `IITC.comm.renderDivider`, with customizable string template

### Changed channel names

Channel names now start with a capital letter (e.g. `All` instead of `all`). If your plugin adds new chat tabs after some tab (e.g. after `all`), it is recommended to use `data-channel` key instead of searching by name.

For example, instead of
```javascript
[...document.querySelectorAll('#chatcontrols a')].filter(el=>el.textContent == 'all')
```
use
```javascript
[...document.querySelectorAll('#chatcontrols a')].filter(el=>el.dataset.channel == 'all')
```

### `IITC.comm.requestChannel` replaces specific channel requests

The `IITC.comm.requestChannel` function has been introduced to replace separate functions for each channel.
For instance, instead of using
`window.chat.requestPublic(getOlderMsgs, isRetry)`, use `IITC.comm.requestChannel('all', getOlderMsgs, isRetry)`

### `IITC.comm.renderChannel` replaces specific channel renders

Similarly, the `IITC.comm.renderChannel` function is introduced to replace separate rendering functions.
For example, instead of `window.chat.renderPublic(oldMsgsWereAdded)`, use `IITC.comm.renderChannel('all', oldMsgsWereAdded)`

#### Customizable string templates

It is now possible to edit or replace the template strings used by certain functions:

- `IITC.comm.renderPortal` - template string in `IITC.comm.portalTemplate`
- `IITC.comm.renderTimeCell` - template string in `IITC.comm.timeCellTemplate`
- `IITC.comm.renderNickCell` - template string in `IITC.comm.nickCellTemplate`
- `IITC.comm.renderMsgCell` - template string in `IITC.comm.msgCellTemplate`
- `IITC.comm.renderMsgRow` - template string in `IITC.comm.msgRowTemplate`
- `IITC.comm.renderDivider` - template string in `IITC.comm.dividerTemplate`

### Hooks

While the old hooks (`publicChatDataAvailable`, `factionChatDataAvailable`, and `alertsChatDataAvailable`) remain, a new, more general hook, `commDataAvailable`, has been added. This hook functions similarly but also includes a `channel` key indicating the channel.

For more details, see the documentation: [IITC.comm Documentation](https://iitc-ce.github.io/ingress-intel-total-conversion/IITC.comm.html)

### Declarative message filter

The `IITC.comm.declarativeMessageFilter` allows for message filtering within channels, such as hiding messages from players based on a pattern or displaying only selected actions (e.g., deploying portals, creating fields).

**Example Usage:**
To hide all messages except those from the Resistance team:
```javascript
IITC.comm.declarativeMessageFilter.addRule({
  id: "hideExceptResistanceTeam",
  conditions: [
    { field: "player.team", value: "Resistance", invert: true },
  ]
});
```

For more details, see the documentation: [IITC.comm Declarative Message Filter](https://iitc-ce.github.io/ingress-intel-total-conversion/IITC.comm.declarativeMessageFilter.html)



## Utils API

**Introduced in IITC-CE v0.40.0**

The `IITC.utils` API, introduced in IITC-CE v0.40.0, centralizes utility functions to improve code organization and simplify API interactions. Previously located in the `window.` namespace, these helper functions now reside in `IITC.utils`, with some functions renamed for clarity.

For legacy support, IITC intercepts old `window.` function calls, redirecting them to the new `IITC.utils` equivalents. This helps maintain plugin compatibility; however, updating code to use the new references is recommended for clarity and future support.

### Changes to `window.` Functions and Variables

- **Deprecated:**
  - Use `IITC.utils.getTeamId` instead of `window.getTeam`

- **Moved to `IITC.utils` without renaming:**

  - `window.getURLParam` - moved to `IITC.utils.getURLParam`
  - `window.zeroPad` - moved to `IITC.utils.zeroPad`
  - `window.unixTimeToString` - moved to `IITC.utils.unixTimeToString`
  - `window.unixTimeToDateTimeString` - moved to `IITC.utils.unixTimeToDateTimeString`
  - `window.unixTimeToHHmm` - moved to `IITC.utils.unixTimeToHHmm`
  - `window.formatInterval` - moved to `IITC.utils.formatInterval`
  - `window.formatDistance` - moved to `IITC.utils.formatDistance`
  - `window.isTouchDevice` - moved to `IITC.utils.isTouchDevice`
  - `window.scrollBottom` - moved to `IITC.utils.scrollBottom`
  - `window.prettyEnergy` - moved to `IITC.utils.prettyEnergy`
  - `window.uniqueArray` - moved to `IITC.utils.uniqueArray`
  - `window.genFourColumnTable` - moved to `IITC.utils.genFourColumnTable`
  - `window.clamp` - moved to `IITC.utils.clamp`
  - `window.clampLatLng` - moved to `IITC.utils.clampLatLng`
  - `window.clampLatLngBounds` - moved to `IITC.utils.clampLatLngBounds`

- **Moved to `IITC.utils` with renaming:**

  - `window.readCookie` - renamed and moved to `IITC.utils.getCookie`
  - `window.writeCookie` - renamed and moved to `IITC.utils.setCookie`
  - `window.eraseCookie` - renamed and moved to `IITC.utils.deleteCookie`
  - `window.digits` - renamed and moved to `IITC.utils.formatNumber`
  - `window.pnpoly` - renamed and moved to `IITC.utils.isPointInPolygon`
  - `window.escapeJavascriptString` - moved to `IITC.utils.escapeJS`
  - `window.escapeHtmlSpecialChars` - moved to `IITC.utils.escapeHtml`
  - `window.convertTextToTableMagic` - moved to `IITC.utils.textToTable`
  - `window.teamStringToId` - moved to `IITC.utils.getTeamId`

### Added in IITC-CE v0.43.0

Two more environment helpers joined the namespace, and keep working under their old names as aliases:

  - `window.isSmartphone` - moved to `IITC.utils.isSmartphone`
  - `window.isSystemPlayer` - moved to `IITC.utils.isSystemPlayer`



## Search API

**Introduced in IITC-CE v0.40.0**

The `IITC.search` API modernizes IITC's search functionality by moving it from the `window.search` namespace to `IITC.search`. This updated API is now modular, separating logic and UI and eliminating jQuery dependencies. Key updates for plugin developers include replacing `window.search.addSearchResult` with `query.addPortalResult` and using `IITC.search` instead of `window.search` (e.g., `IITC.search.lastSearch`).

Backward compatibility is maintained, but using the new `IITC.search` structure is recommended for future support and clarity.

The new API consists of:
- `IITC.search` for core search functions,
- `IITC.search.Query` for search query handling, and 
- `IITC.search.QueryResultsView` for displaying results.



## Statusbar API

**Introduced in IITC-CE v0.40.0**

The IITC Statusbar API (`IITC.statusbar`) replaces the previous scattered status-related functions (`window.renderUpdateStatus`, `window.smartphoneInfo`) with a structured, modular API that separates data handling from presentation and provides better mobile app integration.

### API Structure

The new API is organized into two main modules:

- `IITC.statusbar.map` - Map status information (zoom levels, loading progress, requests)
- `IITC.statusbar.portal` - Portal status information (selected portal details, loading states)

#### Structured Data Format

The API now provides consistently structured data:

**Map Data Structure:**
```javascript
{
  portalLevels: {
    hasPortals: boolean,           // Whether portals are visible at current zoom
    minLinkLength: number,         // Minimum link length in meters
    formattedLength: string        // Pre-formatted length (e.g., "1.2km", "500m")
  },
  mapStatus: {
    short: string,                 // Short status text (e.g., "done", "loading")
    long: string | null,           // Detailed status description
    progress: number,              // Progress value (0-1, or -1 for unknown)
    progressPercent: number | null // Pre-calculated percentage (0-100)
  },
  requests: {
    active: number,                // Number of active requests
    failed: number,                // Number of failed requests
    hasActive: boolean,            // Whether there are active requests
    hasFailed: boolean             // Whether there are failed requests
  }
}
```

**Portal Data Structure:**
```javascript
{
  guid: "portal-guid",
  team: "E" | "R" | "N",
  level: 0-8,
  title: "Portal Name",
  health: 0-100,
  isLoading: boolean,
  isNeutral: boolean,
  resonators: null | Array<object>, // null for neutral portals
  levelColor: "#color"
}
```

**Resonator Data Structure:**
```javascript
// Note: resonators array contains null values for empty slots
// Array index corresponds to compass direction (North=0, NE=1, E=2, ...)
{
  direction: "N" | "NE" | "E" | "SE" | "S" | "SW" | "W" | "NW",
  level: 1-8,
  energy: number,
  maxEnergy: number,
  healthPct: 0-100,
  levelColor: "#color"
}
```

### Mobile App Integration

The Statusbar API provides enhanced mobile app integration through dedicated callback functions:

#### IITC Statusbar Map Status API

```javascript
window.app.setMapStatus(portalLevels, mapStatus, requests);
```

**Parameters:**
- `portalLevels` - Object containing portal visibility and link length information
- `mapStatus` - Object with loading status and progress information  
- `requests` - Object with active and failed request counts

#### IITC Statusbar Progress API

```javascript
window.app.setProgress(progress);
```

**Parameters:**
- `progress` - Number (0-1) indicating map loading progress, or -1 for unknown

#### IITC Statusbar Portal Status API

```javascript
window.app.setPortalStatus(
  guid,           // Portal GUID
  team,           // Portal team ("E", "R", "N")
  level,          // Portal level (0-8)
  title,          // Portal title
  health,         // Portal health percentage (0-100)
  resonators,     // Resonator array with detailed information (null for neutral portals)
  levelColor,     // Portal level color hex code
  isLoading       // Boolean indicating if portal details are still loading
);
```

The `isLoading` parameter allows mobile apps to display appropriate loading indicators while portal details are being fetched.

For more details, see the documentation: [IITC.statusbar Documentation](https://iitc-ce.github.io/ingress-intel-total-conversion/IITC.statusbar.html)



## Portal API

**Planned to be implemented in IITC-CE v0.43.0**

The `IITC.portal` API replaces the scattered `window.getPortal*`, `window.*Portal*`, `window.portalDetail`, `window.*Highlighter*` and `window.*Marker*` globals with a structured namespace, split into `IITC.portal`, `IITC.portal.display`, `IITC.portal.display.tools`, `IITC.portal.highlighter`, `IITC.portal.marker` and `IITC.portal.details`. As with previous migrations, every old `window.*` global keeps working as a live two-way alias to its new namespace member, so existing plugins are not broken, but updating to the new names is recommended.

### `IITC.portal` - core portal data helpers

- **Moved to `IITC.portal` without renaming:**

  - `window.getLinkAmpRangeBoost` - moved to `IITC.portal.getLinkAmpRangeBoost`
  - `window.getAttackApGain` - moved to `IITC.portal.getAttackApGain`
  - `window.getMaxOutgoingLinks` - moved to `IITC.portal.getMaxOutgoingLinks`

- **Moved to `IITC.portal` with renaming:**

  - `window.getPortalLinks` - moved to `IITC.portal.getLinks`
  - `window.getPortalLinksCount` - moved to `IITC.portal.getLinksCount`
  - `window.getPortalFields` - moved to `IITC.portal.getFields`
  - `window.getPortalFieldsCount` - moved to `IITC.portal.getFieldsCount`
  - `window.findPortalGuidByPositionE6` - moved to `IITC.portal.findGuidByPositionE6`
  - `window.getPortalLevel` - moved to `IITC.portal.getLevel`
  - `window.getTotalPortalEnergy` - moved to `IITC.portal.getTotalEnergy`
  - `window.getPortalEnergy` - legacy alias, also moved to `IITC.portal.getTotalEnergy`
  - `window.getCurrentPortalEnergy` - moved to `IITC.portal.getCurrentEnergy`
  - `window.getPortalHealth` - moved to `IITC.portal.getHealth`
  - `window.getPortalRange` - moved to `IITC.portal.getRange`
  - `window.fixPortalImageUrl` - moved to `IITC.portal.fixImageUrl`
  - `window.getPortalModsByType` - moved to `IITC.portal.getModsByType`
  - `window.getPortalShieldMitigation` - moved to `IITC.portal.getShieldMitigation`
  - `window.getPortalLinkDefenseBoost` - moved to `IITC.portal.getLinkDefenseBoost`
  - `window.getPortalLinksMitigation` - moved to `IITC.portal.getLinksMitigation`
  - `window.getPortalMitigationDetails` - moved to `IITC.portal.getMitigationDetails`
  - `window.getPortalHackDetails` - moved to `IITC.portal.getHackDetails`
  - `window.getPortalSummaryData` - moved to `IITC.portal.getSummaryData`
  - `window.getPortalAttackValues` - moved to `IITC.portal.getAttackValues`
  - `window.zoomToAndShowPortal` - moved to `IITC.portal.zoomToAndShow`
  - `window.selectPortalByLatLng` - moved to `IITC.portal.selectByLatLng`
  - `window.selectPortalWhenLoadedByLatLng` - moved to `IITC.portal.selectWhenLoadedByLatLng`
  - `window.selectPortalWhenLoadedByGuid` - moved to `IITC.portal.selectWhenLoadedByGuid`

### `IITC.portal.display` - sidebar rendering and portal selection

- **Moved to `IITC.portal.display` without renaming:**

  - `window.rangeLinkClick` - moved to `IITC.portal.display.rangeLinkClick`
  - `window.makePrimeLink` - moved to `IITC.portal.display.makePrimeLink`
  - `window.makePermalink` - moved to `IITC.portal.display.makePermalink`

- **Moved to `IITC.portal.display` with renaming:**

  - `window.resetScrollOnNewPortal` - moved to `IITC.portal.display.resetScroll`
  - `window.renderPortalUrl` - moved to `IITC.portal.display.renderUrl`
  - `window.renderPortalDetails` - moved to `IITC.portal.display.renderDetails`
  - `window.renderPortalToSideBar` - moved to `IITC.portal.display.renderToSidebar`
  - `window.getPortalMiscDetails` - moved to `IITC.portal.display.getMiscDetails`
  - `window.setPortalIndicators` - moved to `IITC.portal.display.setIndicators`
  - `window.selectPortal` - moved to `IITC.portal.display.select`

Rendering no longer depends on jQuery; the sidebar HTML is built from plain template strings (e.g. `IITC.portal.display.randDetailsTemplate`) exposed as overridable properties on the namespace, following the same customizable-template pattern already used by `IITC.comm`.

### `IITC.portal.display.tools` - portal detail text/table helpers

- **Moved to `IITC.portal.display.tools` without renaming:**

  - `window.getRangeText` - moved to `IITC.portal.display.tools.getRangeText`
  - `window.getModDetails` - moved to `IITC.portal.display.tools.getModDetails`
  - `window.getEnergyText` - moved to `IITC.portal.display.tools.getEnergyText`
  - `window.getResonatorDetails` - moved to `IITC.portal.display.tools.getResonatorDetails`
  - `window.renderResonatorDetails` - moved to `IITC.portal.display.tools.renderResonatorDetails`
  - `window.getAttackApGainText` - moved to `IITC.portal.display.tools.getAttackApGainText`
  - `window.getHackDetailsText` - moved to `IITC.portal.display.tools.getHackDetailsText`
  - `window.getMitigationText` - moved to `IITC.portal.display.tools.getMitigationText`

- **Moved to `IITC.portal.display.tools` with renaming:**

  - `window.getPortalHistoryDetails` - moved to `IITC.portal.display.tools.getHistoryDetails`
  - `window.showPortalPosLinks` - moved to `IITC.portal.display.tools.showPosLinks`

### `IITC.portal.highlighter` - portal highlighter registry

- **Moved to `IITC.portal.highlighter` with renaming:**

  - `window.addPortalHighlighter` - moved to `IITC.portal.highlighter.add`
  - `window.updatePortalHighlighterControl` - moved to `IITC.portal.highlighter.updateControl`
  - `window.changePortalHighlights` - moved to `IITC.portal.highlighter.change`
  - `window.highlightPortal` - moved to `IITC.portal.highlighter.highlight`
  - `window.resetHighlightedPortals` - moved to `IITC.portal.highlighter.resetAll`

### `IITC.portal.marker` - portal marker creation and styling

- **Moved to `IITC.portal.marker` with renaming:**

  - `window.portalMarkerScale` - moved to `IITC.portal.marker.scale`
  - `window.createMarker` - moved to `IITC.portal.marker.create`
  - `window.setMarkerStyle` - moved to `IITC.portal.marker.setStyle`
  - `window.getMarkerStyleOptions` - moved to `IITC.portal.marker.getStyleOptions`

A new `IITC.portal.marker.scaleSteps` table (separate `mobile`/`desktop` zoom -> scale breakpoints) is exposed so plugins can tweak portal marker scaling by replacing data instead of overriding the `scale()` function.

### `IITC.portal.details` - portal detail cache and requests

- `window.portalDetail` - moved to `IITC.portal.details` (whole namespace: `setup`, `get`, `store`, `isFresh`, `remove`, `request`)

`IITC.portal.details.request(guid)` now returns a native `Promise` instead of a jQuery `Deferred`. For backward compatibility the returned promise is decorated with jQuery-style `.done()`/`.fail()`/`.always()` methods (each returns the same promise, so calls can still be chained as before), while also supporting native `await`/`.then()`. Note that callbacks now always fire on a microtask, unlike jQuery's synchronous `.resolve()`.

For more details, see the documentation: [IITC.portal Documentation](https://iitc-ce.github.io/ingress-intel-total-conversion/IITC.portal.html)



## Chat API

**Planned to be implemented in IITC-CE v0.43.0**

The chat-panel UI framework has moved from the `window.chat` namespace to `IITC.chat`.

As with previous migrations, every old `window.chat.*` member keeps working as a live two-way alias to its new `IITC.chat` counterpart, so existing plugins are not broken, but updating to the new names is recommended.

### Changes to `window.chat` functions and variables

- **Moved to `IITC.chat` without renaming:**

  - `window.chat.addNickname` - moved to `IITC.chat.addNickname`
  - `window.chat.nicknameClicked` - moved to `IITC.chat.nicknameClicked`
  - `window.chat.getActive` - moved to `IITC.chat.getActive`
  - `window.chat.getChannelDesc` - moved to `IITC.chat.getChannelDesc`
  - `window.chat.backgroundChannelData` - moved to `IITC.chat.backgroundChannelData`
  - `window.chat.request` - moved to `IITC.chat.request`
  - `window.chat.needMoreMessages` - moved to `IITC.chat.needMoreMessages`
  - `window.chat.chooseTab` - moved to `IITC.chat.chooseTab`
  - `window.chat.toggle` - moved to `IITC.chat.toggle`
  - `window.chat.show` - moved to `IITC.chat.show`
  - `window.chat.chooser` - moved to `IITC.chat.chooser`
  - `window.chat.keepScrollPosition` - moved to `IITC.chat.keepScrollPosition`
  - `window.chat.addChannel` - moved to `IITC.chat.addChannel`
  - `window.chat.postMsg` - moved to `IITC.chat.postMsg`
  - `window.chat.setup` - moved to `IITC.chat.setup`

### Customizable tab templates

The template strings used to build chat tabs can be edited or replaced:

- `IITC.chat.channelTabTemplate` - template string for a channel's tab link
- `IITC.chat.channelContainerTemplate` - template string for a channel's message container

### Per-channel UI state

`IITC.chat.channelState(element)` holds the panel's internal per-channel UI flags (e.g. scroll-position bookkeeping). Values are mirrored to the element's jQuery `.data()`, so plugins relying on the old `.data()` flags keep working.

For more details, see the documentation: [IITC.chat Documentation](https://iitc-ce.github.io/ingress-intel-total-conversion/IITC.chat.html)



## Map API

**Planned to be implemented in IITC-CE v0.43.0**

The `IITC.map` API replaces the scattered `window.*` map globals with a structured namespace: `IITC.map`, `IITC.map.tiles`, and the classes `IITC.map.Cache`, `IITC.map.Renderer`, `IITC.map.Request` and `IITC.map.DebugTiles`. As with previous migrations, every old `window.*` global keeps working as a live two-way alias, so existing plugins are not broken, but updating to the new names is recommended.

### `IITC.map` - map setup and the live data request

- `window.setupMap` - moved to `IITC.map.setup`
- `window.mapOptions` - moved to `IITC.map.options`
- `window.mapDataRequest` - moved to `IITC.map.request`

### `IITC.map.tiles` - tile parameters and coordinate math

- **Moved to `IITC.map.tiles` without renaming** (e.g. `window.lngToTile` - moved to `IITC.map.tiles.lngToTile`): `lngToTile`, `latToTile`, `tileToLng`, `tileToLat`, `pointToTileId`, `getDataZoomForMapZoom`

- **Moved to `IITC.map.tiles` with renaming:**

  - `window.setupDataTileParams` - moved to `IITC.map.tiles.setupParams`
  - `window.TILE_PARAMS` - moved to `IITC.map.tiles.params`
  - `window.getMapZoomTileParameters` - moved to `IITC.map.tiles.getMapZoomParameters`
  - `window.getDataZoomTileParameters` - moved to `IITC.map.tiles.getDataZoomParameters`

### Map data classes

- `window.DataCache` - moved to `IITC.map.Cache`
- `window.Render` - moved to `IITC.map.Renderer`
- `window.MapDataRequest` - moved to `IITC.map.Request`
- `window.RenderDebugTiles` - moved to `IITC.map.DebugTiles`

The data request's renderer instance is now `IITC.map.request.renderer` (was `mapDataRequest.render`); `.render` stays as a backward-compatible accessor.

### Constants and templates

Default link/field styles are exposed as `IITC.map.Renderer.LINK_STYLE` and `IITC.map.Renderer.FIELD_STYLE`, and HTML strings as overridable templates (`IITC.map.layerOffWarningTemplate`, `IITC.map.osmAttributionTemplate`, `IITC.map.tiles.tileParamsWarningTemplate`).

For more details, see the documentation: [IITC.map Documentation](https://iitc-ce.github.io/ingress-intel-total-conversion/IITC.map.html)



## Smartphone layout changes

**Planned to be implemented in IITC-CE v0.43.0**

The smartphone layout no longer patches other modules at runtime, and its remaining internals left the `window.*` namespace. This adds no new public API: the parts plugins actually reached for are covered by `IITC.utils`, by `window.show` and by a `data-channel` attribute on the pane buttons.

### Changes to `window.*` functions and variables

- **Removed:**

  - `window.runOnSmartphonesBeforeBoot` and `window.runOnSmartphonesAfterBoot` - boot plumbing that only IITC itself ever called, once each. They now live inside the `IITC.smartphone` namespace as internal members and are not part of the public API

- **Deprecated:**

  - `window.smartphone` - kept only as the holder of `mapButton` and `sideButton` (see below)
  - `window.setupStyles` - now empty. The layout rules it used to compute in JS became CSS custom properties long ago, and the last ones left styled an element that no longer exists. It is still called during sidebar setup and remains available as an extension point

### Switching panes instead of clicking the buttons

Plugins that open the map or info pane by clicking the buttons:

```javascript
window.smartphone.mapButton.click();
```

should ask the pane switcher directly instead:

```javascript
window.show('map'); // or window.show('info')
```

Both buttons now carry a `data-channel` attribute, the same way chat tabs do, so the element can also be found without `window.smartphone`:

```javascript
document.querySelector('#chatcontrols a[data-channel="map"]');
```

`window.smartphone.mapButton` and `window.smartphone.sideButton` keep returning jQuery objects, so `.click()` on them still works.

### `window.show` re-applies the pane that is already open

`window.show(id)` used to return immediately when the requested pane was already the current one. It now always re-applies that pane's state, and only skips hiding the other panes and firing the `paneChanged` hook.

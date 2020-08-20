This page is explaining the functionality of the "official" plugins available.
## Uniques
**Uniques** allows to place a checkmark with each portal that ingress has a "unique" listing in the player's statistics.
* [Unique Portals Visited] (Visited)
* [Unique Portals Captured] (Captured)
* [Uniques Scout Controlled] (Scouted)
* [Unique Portals Drone Visited] (Droned)

### Analyzing COMM
**Uniques** will also scan the ALL-Comm and Alerts for messages that indicate a player's action with a portal. Portals, that are visible on the screen will be directly updated. Portals, out of IITC's sight, will be put to a backlog (missed portals). 

When using the plugin **Cache viewed portals on map** the hit-rate will be improved (other plugins might contribute by injecting code to [findPortalGuidByPositionE6]).

It should be noted that selecting captured also means the portal was visited and if you unselect visited, captured will be removed accordingly.

### Maintaining the Backlog
While it would be possible it has been decided not to automatically resolve the portals in the backlog. This is to avoid huge amounts of data unrelated to the current view being requested from the servers. Whenever the user moves to an area and zoomlevel "all" is chosen the list will be checked and updated.

To ease up finding portals from that list their names are displayed in the options dialog.

### Options Dialog
In the upper part of Dialog the number of currently known uniques is displayed.

The next part lists the portal's names found in the backlog. Click on a name and the map will move there. As explained above all portals that are close by and visible in this view will now be resolved and the list gets updated. So just wait a few seconds until "MAP done" for the list to update.

The bottom part has a button for backup and restore. You should use backup regularly! ^^

### SYNC
If the plugin**sync** is installed, uniques will be shared with your other devices, that also have sync active. 
**Please be aware that doing changes on more than one end at the same time is to be avoided. SYNC will only update every 5 minutes and you might do changes on two ends that interfere.**

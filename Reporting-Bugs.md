# A plugin is broken
Plugins from the [Community plugins](https://iitc.app/community_plugins) list and other third-party plugins are made by their authors, not by the IITC team.
If such a plugin stops working, report it to its author: the plugin's page on the website has links to its homepage and issue tracker.

Report here only problems with IITC itself and with the plugins from the [official list](https://iitc.app/userscripts).

# Reporting a bug

**Try these steps before reporting**:
- Update the IITC and all its plugins.
  Then go to the [intel](https://intel.ingress.con/) page and reload it using <kbd>SHIFT+F5</kbd> / <kbd>CTRL+F5</kbd> (Windows/Linux) or <kbd>Cmd+Shift+R</kbd> (MacOS).
- You can also try latest [beta build](https://iitc.app/build/beta/) (with the steps above).
- The issue may be caused by some plugin.
  Try to disable all unrelated plugins to find out which one is the culprit.

If your issue persists, look for [existing issues](https://github.com/IITC-CE/ingress-intel-total-conversion/issues?sort=updated&state=open),
and use the search function; maybe someone else has a similar problem.

If no existing issue found - open a [new issue](https://github.com/IITC-CE/ingress-intel-total-conversion/issues/new)
and provide **all** of the information below:
- Write a **descriptive, specific title**.
- (For desktop) Include **browser, OS, userscript manager and IITC version** info in the description.
- (For IITC Mobile) Include the text from **Debug info** in the application settings in the description. (if you don't have this item, you probably have an outdated version, below 0.37.0)
- Specify link to intel map, where you observe issues.
- Outline the steps that lead to the bug, so we can reproduce the problem.
- Describe _expected_ behavior.
- Describe _actual_ behavior.

IITC version and all installed plugins with their versions can be copied from `About IITC` window.

If asked to “copy console output”, do the following:
- For desktop:
  - open the browser’s console with <kbd>F12</kbd>, then reload the page with <kbd>F5</kbd>.
  - reproduce the bug
  - copy all information in the log
  - paste it (for example) on [pastebin.com](http://pastebin.com) and share the link in the issue
- For IITC Mobile:
  - Go to _Settings -> Advanced Settings -> Configure IITCm menu_
  - Check the _Debug_ checkbox, press _Ok_ and return to the main IITC window
  - Then press the three dots (menu) and select _Debug_.
  - Send a screenshot of the console.
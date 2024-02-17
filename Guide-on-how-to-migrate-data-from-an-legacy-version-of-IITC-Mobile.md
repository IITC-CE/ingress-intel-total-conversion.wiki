If you have previously used IITC Mobile from iitc.me or IITC Mobile v0.32 (the latest, available on Google Play) you may want to keep your data (e.g. Draw Tools schemas) when upgrading to the new version of IITC Mobile. Then this article is for you.

The problem is that since outdated versions fail to authorize, you can't activate the plugin to back up your data. Therefore, you need to enter the backup command in the console. Here's how to do it:

1. Open the legacy IITC Mobile app and go to Settings -> Advanced Settings -> IITCm Menu Settings
<details>
  <summary>Screenshoot</summary>
  ![Screenshot_1](https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/7ae84468-81a0-435a-8182-5913afc9ccf0)
</details>

2. Check the Debug checkbox, press Ok and return to the main IITC window

3. Press the three dots again (menu) and select Debug

4. In the debug console, paste this code:  You will then be presented with a save file window. Choose where to save the backup and memorize that folder.

5. Uninstall the outdated version of IITC Mobile and install the current IITC Mobile from the website or F-Droid

6. Open the new IITC Mobile, authorize through Google and open the plugins

7. Click on the three dots (menu) and click Add plugins by URL

8. Paste the URL of the backup plugin from DanielOnDiordna and activate the plugin

9. Go back to the main window of IITC Mobile, click on the status bar, select the Backup/Restore all data button and Restore

10. In the window that appears, in the file selection field, select your backup file that you created in step 4 and click Restore all
If you have previously used IITC Mobile from iitc.me or IITC Mobile v0.32 (the latest, available on Google Play) you may want to keep your data (e.g. Draw Tools schemas) when upgrading to the new version of IITC Mobile. Then this article is for you.

The problem is that since outdated versions fail to authorize, you can't activate the plugin to back up your data. Therefore, you need to enter the backup command in the console. Here's how to do it:

1. Open the legacy IITC Mobile app and go to Settings -> Advanced Settings -> Configure IITCm menu
    <details>
      <summary>Screenshoot</summary>
      <img src="https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/a00a57ea-03e2-4187-ba8e-9e57ee300b65">
    </details>

2. Check the Debug checkbox, press Ok and return to the main IITC window
    <details>
      <summary>Screenshoot</summary>
      <img src="https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/15eeed86-2d64-4beb-a4dd-e94ce904f93e">
    </details>

3. Press the three dots again (menu) and select Debug
    <details>
      <summary>Screenshoot</summary>
      <img src="https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/685bd8ac-b112-40d3-b0c8-4e5a7aded35e">
    </details>

4. In the debug console, paste this code:

```let data = {}; 
let data = {};
Object.keys(localStorage).sort().forEach(function(key) { 
    data[key] = localStorage.getItem(key); 
}); 
if (!window.app) window.app = android;
app.saveFile("backupfile.txt","application/json",JSON.stringify(data));
```

You will then be presented with a save file window. Choose where to save the backup and memorize that folder.
    <details>
      <summary>Screenshoot</summary>
      <img src="https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/84bc0e91-1f5c-4240-8dce-d20378c6116f">
    </details>

5. Uninstall the outdated version of IITC Mobile and [install the current IITC Mobile from the website or F-Droid](https://iitc.app/download_mobile)


6. Open the new IITC Mobile, authorize through Google and open the plugins
    <details>
      <summary>Screenshoot</summary>
      <img src="https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/759eaf10-e5f8-4f88-999b-a7fe69320024">
    </details>

7. Click on the three dots (menu) and click Add plugins by URL
    <details>
      <summary>Screenshoot</summary>
      <img src="https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/32239657-a70c-4665-a503-78f1a43d8e5e">
    </details>

8. Paste the URL of the backup plugin from DanielOnDiordna `https://raw.githubusercontent.com/IITC-CE/Community-plugins/master/dist/DanielOnDiordna/backup-restore-alldata.user.js` and activate the plugin
    <details>
      <summary>Screenshoot</summary>
      <img src="https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/9776be55-136a-438f-ab9e-f6ef92722599">
    </details>

9. Go back to the main window of IITC Mobile, click on the status bar, select the Backup/Restore all data button and Restore
    <details>
      <summary>Screenshoot</summary>
      <img src="https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/b05c7e41-ee60-4e6d-8f5f-eec82a735b5e">
    </details>

10. In the window that appears, in the file selection field, select your backup file that you created in step 4 and click Restore all
    <details>
      <summary>Screenshoot</summary>
      <img src="https://github.com/IITC-CE/ingress-intel-total-conversion/assets/1785196/72e71f25-f0d3-4d5b-9846-7249af70761c">
    </details>

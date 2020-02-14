# Multi Project Manager 
## Idea (Original Author: Zaso)
The Multi Project Manager allows to create and work with and on different plans, setups or ideas at the same time without leaving IITC or changing into a different browser profile. We call them **projects**.

The plugin **Multi Projects Extension** (MPE) is providing the needed "infrastructure" and the menus. Plugins, that are enabled for Multi Projects Manager will automatically show up in the Manager. The user can decide if the menu items appear in the sidebar, a separate dialogue or both. Switching between projects is completely transparent and any other plugin should not need to know about what project the user is working on (SYNC is a special case, see below).

## Basic Concept
Each plugin that wants to use persistent data across reloads of IITC needs to store that data as a named object in localstorage. To address that storage the plugin uses a pointer. The concept of MPE is to create a second object in localstorage and have the pointer point there. The manager then only changes the pointer and advises the plugin to perform some actions so that the "new" data loaded from the other object gets displayed properly. For more technical details see below (-> Developers).

## Plugins enabled for Multi Projects
The following plugins on http://IITC.APP currently support MPE:
* Drawtools 
* Bookmarks

Additional plugins that support MPE can be found on https://github.com/MysticJay/ZasoItems.CE
* ToDo-List
* Player-ranges
* Layers profile

## Example
See an example https://telegram.me/ZasoItems/19

## Developers
The MPE plugin provides only the interface and the code for its operation. In order to integrate it into third-party plugins, a specific code must be declared in them:

`
    //--------------------------------------------
    // This is an example to implement MPE:
    //--------------------------------------------

    // A function for myPlugin
    window.plugin.myPlugin.initMPE = function(){
      // Not launch che code if the MPE plugin there isn't.
      if(!window.plugin.mpe){ return; }

      // The MPE function to set a MultiProjects type
      window.plugin.mpe.setMultiProjects({
        namespace: 'myplugin',
        title: 'Label for My Plugin',
        // Font awesome css class
        fa: 'fa-star',
        // Function to change a localstorage key
        func_setKey: function(newKey){
            window.plugin.myPlugin.KEY_STORAGE = newKey;
        },
        // Native value of localstorage key
        defaultKey: 'plugin-myplugin',
        // This function is run before the localstorage key change
        func_pre: function(){},
        // This function is run after the localstorage key change
        func_post: function(){
            // Code to:
            // hide/remove elements from DOM, layers, variables, etc...
            // load data from window.localStorage[window.plugin.myPlugin.KEY_STORAGE]
            // show/add/draw elements in the DOM, layers, variables, etc...
        }
      });
    }

    // Insert in the plugin setup
    window.plugin.myPlugin.initMPE();
`


In OctoPrint settings, in the Plugins section -> Print Job History
We can see and set this plugin settings to our needs.

We have 6 sections: General, Camera, Temperature, Export/Import, Storage, Debugging.

Please note that when in doubt, You can always resort to the default settings with the "Reset Settings" button at the bottom of the screen.
(And don't forget to save)

![](https://github.com/SM-26/OctoPrint-PrintJobHistory/blob/master/screenshots/PluginSetupWiki-1.png?raw=true)
 
## General Tab ##

### Capture print history ###
Will let choose history records base on if they succeeded or always (or none it you want to temporarily don't log anything but still keep the plugin active)

### Print Dialog ###
use the checkbox to select if to display it.
and the radio buttons the set a condition for it's appearance.
![](https://github.com/SM-26/OctoPrint-PrintJobHistory/blob/master/screenshots/PluginSetupWiki-Dialog.png?raw=true)


### Filament tracking ###
You can choose to use other plugins like  [SpoolManager-Plugin](https://github.com/OllisGit/OctoPrint-SpoolManager) (Version 1.4.0+) or [FilamentManager-Plugin](https://github.com/OllisGit/OctoPrint-FilamentManager) (Version 1.7.2+).
Please note that the minimum version for each one is mandatory!

### Slicer settings ###
For more info, please look in the [dedicated wiki page](https://github.com/OllisGit/OctoPrint-PrintJobHistory/wiki/Slicer-Settings) for it

This is the default setup
```
;(.*)=(.*)
;   (.*),(.*)
```

### Dependency Check ###
You can toggle the dependency check window upon initial loading with this checkbox

![](https://github.com/SM-26/OctoPrint-PrintJobHistory/blob/master/screenshots/PluginSetupWiki-2.png?raw=true)

## Camera ##
In here you can set the thumbnail for the history log.
you can set it to a camera picture at the end
or use a GCODE thumbnail.
![](https://github.com/SM-26/OctoPrint-PrintJobHistory/blob/master/screenshots/PluginSetupWiki-Camera.png?raw=true)

## Temperature ##
You can use PreHeat-Plugin (if installed) and fallback
and set the default extruder tool 

## Export/Import ##
All of the info is in there.

## Storage ##
Local SQLite3 Database
You can download a backup of your log history.
The location of the default DB will be
`/home/pi/.octoprint/data/PrintJobHistory/printJobHistory.db`
you can not and should not change it, so don't try

## Debugging ##
If you are having some problems,
and you opened an issue and asked to toggle debugging mode in the plugin
this is where you do it.

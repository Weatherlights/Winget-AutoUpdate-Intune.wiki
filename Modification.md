_Please note that this feature is supported from version 1.04.0000 onwards_

# What is a modification
With a modification you can change the behavior of an app before or after it is updated. Winget-AutoUpdate-Configurator provides an easy way to access the Winget-AutoUpdate mode feature by providing a simple JSON notation that can be provided using the **Modification Configuration** policy.

## How to apply a configuration
You can add a modification step by enabling the **Modification Configuration** policy and add a new entry. A entry looks as follows:
* Name `<AppId>-<ModificationPhase>`: The Name field consists out of the AppId of the app during which you want to run your modification step and the phase during which the modification is run. Valid values for ModificationPhase
  * `preinstall`: Runs before upgrade/install.
  * `upgrade` or `install`: Runs during upgrade/install (before install check).
  * `installed`: Runs after upgrade/install has been confirmed.
* Value: This is a single line JSON string with the corresponding modifications that should be run.

## JSON reference
`{
"StopModsProc" : [{"Process" : "Beginning of Process Name to Stop - optional wildcard (*) after, without .exe."}, {"Process" : "somefile" }],
"WaitModsProc" : [{"Process" : "Beginning of Process Name to Wait for to End - optional wildcard (*) after, without .exe."}, {"Process" : "somefile" }],
"UninstallModsApp" : [{"App" : "Beginning of App Name string to Silently Uninstall (MSI/NSIS/INNO/EXE with defined silent uninstall in registry)."}, {"App" : "App Name 2" }],
"RemoveModsLnk" : [{"Process" : "Beginning of Desktop Link Name to Remove - optional wildcard (*) after, without .lnk."}, {"Process" : "somefile" }],

}`
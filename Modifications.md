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
{
### Stop process
  > "StopModsProc" : [{"Process" : "_Beginning of Process Name to Stop - optional wildcard (*) after, without .exe._"}, {"Process" : "somefile" }],
### Wait for process
  > "WaitModsProc" : [{"Process" : "_Beginning of Process Name to Wait for to End - optional wildcard (*) after, without .exe._"}, {"Process" : "somefile" }],
### Uninstall app
  > "UninstallModsApp" : [{"App" : "_Beginning of App Name string to Silently Uninstall (MSI/NSIS/INNO/EXE with defined silent uninstall in registry)._"},{"App" : "App Name 2" }],
### Install app from Winget
  > "InstallWingetID" : [{"wingetid" : "_The Id of the Winget app you want to install_"},{"App" : "MyApp.MyApp" }],
### Uninstall app from Winget
  > "UninstallWingetID" : [{"App" : "_The Id of the Winget app you want to remove_"},{"App" : "MyApp.MyApp" }],
### Remove Shortcut
  > "RemoveModsLnk" : [{"Shortcut" : "_Beginning of Desktop Link Name to Remove - optional wildcard (*) after, without .lnk._"}, {"Shortcut" : "somefile" }],
### Stop service
  > "StopModsSvc" : [{"Service" : "_The name of the service you want to stop._"}, {"Process" : "MyService" }],
### Add/Set Registry key value
  > "AddModsReg" : [{"AddKey" : "_The registry key you want to set. Like HKLM:\SOFTWARE\App\Feature_", "AddValue" : "_The Attribute you want to set._", "AddTypeData" : "_The value for the Attribute you want to set._", "AddType" : "_The datatype of the attribute._" }, {"AddKey" : "HKLM:\SOFTWARE\App\Feature", "AddValue" : "MyAttribute", "AddTypeData" : "MyValue", "AddType" : "string" }],
### Remove registry key value
  > "RemoveModsReg" : [{"DelKey" : "_The registry key of the attribute you want to remove._", "DelValue" : "_The Attribute you want to remove._"}],
### Remove file
  > "RemoveModsFile" : [{"File" : "_Path to the file you want to remove._"}, {"File" : "c:\Myfile.txt"} ],
### Rename file
  > "RenameModsFile" : [{"RenFile" : "_Path to the file you want to rename._", "NewName" : "_The new name of the file._"}],
### Copy file
  > "CopyModsFile" : [{"CopyFile" : "_Path to the file you want to copy._", "CopyTo" : "_The path you want to copy the file to._"}],
### Edit file content
  > "EditModsFile" : [{"File" : "_Path to the file you want edit._", "FindText" : "_A string value of the text that you want to replace within the target file._", "ReplaceText" : "_The string value you want insert._"}]
}

## Sample
The following sample will  close the VLC media player before the app is updated:

`VideoLan.VLC-preinstall`,`{"StopModsProc" : [{"Process":"vlc"}]}`
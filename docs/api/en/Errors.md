[Українська](../Errors.md) · [Русский](../ru/Errors.md) · [English](Errors.md) · [Deutsch](../de/Errors.md) · [Français](../fr/Errors.md) · [Italiano](../it/Errors.md) · [Español](../es/Errors.md) · [繁體中文](../zh-tw/Errors.md) · [日本語](../ja/Errors.md) · [한국어](../ko/Errors.md)

# Manager, client and script errors

Find the number shown with the error and follow the suggested action. If the error returns, keep the number, report ID and the step you took immediately before the error. Review the report before sharing it.

Look up compiler codes such as CS1002 in the IDE diagnostic pane. It identifies the source file and position.

[API](../Overview.md)

| Error number | Cause | What to do |
| --- | --- | --- |
| `MUO-1000` | The exact cause has not been established. | Save an error report and note the action that triggered it. |
| `MUO-1001` | The Manager–SessionHost channel is unavailable. The cause is unknown. | Refresh the profile state. Save a report if the error recurs. |
| `MUO-1002` | Manager could not read a valid status from the session. | Refresh the profile. Save an error report if it happens again. |
| `MUO-1003` | The session or profile state has changed. | Refresh the state and retry the action for the current session. |
| `MUO-1004` | The session did not accept the action. | Check the message and current profile state before trying again. |
| `MUO-1005` | The interface reported an error. The failing action is unknown. | Save an error report and note what you were doing. |
| `MUO-1006` | The game connection closed. The initiator is unknown. | Check the game server and connection logs before reconnecting. |
| `MUO-1007` | The destination refused the connection. | Check the address, port and service availability. |
| `MUO-1008` | The server name could not be resolved. | Check the server name and DNS settings. |
| `MUO-1009` | The request timed out. The cause of the delay is unknown. | Refresh the state and check whether the action completed before retrying. |
| `MUO-1010` | The data failed validation. | Check the selected file and version compatibility. Save a report. |
| `MUO-1011` | A required file or folder was not found. | Check the path and restore the missing file. |
| `MUO-1012` | Windows denied access. | Check permissions for the indicated file or folder. |
| `MUO-1013` | Another operation has locked the file. | Close the application using the file and retry. |
| `MUO-1014` | The application could not allocate memory. | Check available memory and close unused windows. |
| `MUO-1015` | The compiler found an error in the script. | Correct the line shown in the message, save the file and retry. |
| `MUO-1016` | The shared map changed after it was opened. | Refresh the map and apply the edit to the current version. |
| `MUO-1017` | The interface could not start or load in WebView2. | Reopen Manager. Save an error report if it happens again. |
| `MUO-1018` | A background operation ended with an error. | Save an error report if the error repeats or affects your work. |
| `MUO-1019` | Another operation is using the shared C# store. | Retry later. Handle this temporary error in the script. |
| `MUO-1020` | A required setting in this game profile is missing or invalid. | Open the profile settings and correct the field named in the message. |
| `MUO-1021` | The profile, group or saved settings changed after this view was opened. | Refresh the Manager view and apply the change to the current settings. |
| `MUO-1022` | Manager could not open the graphical game window for this session. | Check the message and the current state of the profile, then try to open the window again. |
| `MUO-1023` | The SessionHost needed for this profile could not start or reach a ready state. | Check that the complete Manager package is installed. If the failure repeats, save an error report. |
| `MUO-1024` | The selected graphical client or its matching shared-session component is missing or incompatible. | Select the executable from the complete Full_Client or Client folder for this Manager version. |
| `MUO-1025` | The Manager local service could not bind to the configured port. | Select Auto or use a free local port in the Manager settings. |
| `MUO-1026` | The local IP address configured for Manager is unavailable on this computer. | Select Auto or use a loopback IP address available on this computer. |
| `MUO-1027` | Manager could not finish shutting down one or more sessions or shared services. | Check the displayed reason and the state of any open game or IDE windows, then choose Exit again. |
| `MUO-1028` | The shared script IDE is waiting for a decision about unsaved changes. | Finish the save dialog in the IDE, then choose Exit in Manager again. |
| `MUO-1029` | Manager could not restore the saved window or panel layout. | Reopen the affected panel and arrange it again. Save a report if the failure repeats. |
| `MUO-1030` | Manager could not capture or save the current window or panel settings. | Check that the Manager data folder is writable and has free space. Save a report if the failure repeats. |
| `MUO-1031` | Manager could not open its logs or save the diagnostic report. | Choose a writable destination with enough free space and try saving the report again. |
| `MUO-1032` | The saved password for the profile’s game account or proxy is unavailable. | Enter the requested password in the profile settings and try to connect again. |
| `MUO-1033` | A different Manager version already owns the running session for this profile. | End the session in the previous Manager, then connect or open the game window in this version. |
| `MUO-1034` | The C# runtime for this session is unavailable or still starting. | Check the profile status and start the script again when the session is ready. |
| `MUO-1050` | No registered UO command matches the name and supplied arguments. | Compare the call with the C# API manual. Call a script procedure through its script entry instead of the UO command dispatcher. |
| `MUO-1051` | The shared C# compiler is missing from this installation. | Repair the installation or restore the Compiler folder from the same release. |
| `MUO-1052` | The C# compiler and runtime contracts differ. | Use files from the same release and reopen the affected session. |
| `MUO-1053` | The compiler service did not return the result after the allowed attempts. | Retry the operation. If it recurs, save the error report and restart the compiler service. |
| `MUO-1054` | The cached C# executable could not be verified or acquired. | Retry the script. If it recurs, clear the C# compiler cache from settings and run the script again. |
| `MUO-1055` | The selected AutoLoad file or its folder does not exist. | Select an existing AutoLoad file or restore it to the script folder. |
| `MUO-1056` | The selected AutoLoad file could not be read. | Check that the file is accessible and retry loading it. |
| `MUO-1057` | The selected script has no procedure matching the requested entry name. | Check the name and save the procedure in the selected file. |
| `MUO-1058` | Several procedures match the requested entry name. | Give the procedures distinct names or select the intended declaration. |
| `MUO-1059` | The selected procedure cannot start with the current launch settings. | Check its validation output, visibility and required arguments. |
| `MUO-1060` | A C# dependency changed during compilation. | Save the updated dependencies and retry compilation. |
| `MUO-1061` | The .NET SDK could not build the C# project. | Read the MSBuild output and correct the reported project, SDK or reference error. |
| `MUO-1062` | C# project validation exceeded its time limit. | Check package restore and project build tasks, then retry. |
| `MUO-1063` | The C# IDE could not find a compatible installed Node.js runtime. | Install the supported x64 Node.js runtime and reopen the IDE. |
| `MUO-1064` | The Eclipse Theia backend files required by the IDE are missing. | Repair the installation using the same release. |
| `MUO-1065` | The requested UO command is registered without an implementation in this client. | Check the API manual for a supported command that performs the intended action. |
| `MUO-1067` | The script ended with an unhandled exception. | Inspect the reported exception and the source location in the IDE. |
| `MUO-1068` | The installed dotnet.exe required to launch the compiler was not found. | Repair or install the compatible .NET runtime for this release. |
| `MUO-1100` | The game client stopped on an unexpected engine error. | Save the error report and record what you were doing immediately before the failure. |
| `MUO-1101` | The selected Ultima Online data folder is missing, inaccessible, or does not contain tiledata.mul. | Select the game data folder and verify that tiledata.mul is present and readable. |
| `MUO-1102` | The game client version could not be determined from settings or client.exe. | Set the version required by your server and verify the selected client.exe. |
| `MUO-1103` | The client could not find a required game data file. | Check that the selected game data installation is complete. |
| `MUO-1104` | A game data file could not be read as the expected format. | Verify that the game files are complete and match the selected client version. |
| `MUO-1105` | The client could not read or save a settings file. | Check the folder permissions and restore a valid settings file if it is damaged. |
| `MUO-1106` | The client could not restore a saved window layout or one of its windows. | Restore the character’s gumps.xml from a working copy or arrange the windows again. |
| `MUO-1110` | The client could not initialize the graphical window or renderer. | Check the selected graphics backend and video driver, then reopen the game window. |
| `MUO-1111` | The graphical window failed while drawing a frame or updating its state. | Reopen the graphical window. If the failure repeats, include the action that triggers it in the report. |
| `MUO-1112` | The graphical window reported an error while releasing its resources. | If reopening the window fails, save a report that includes the preceding close operation. |
| `MUO-1113` | The graphical window or its session host stopped responding. The stalled graphics call is unknown. | Record when the window froze and what it was doing. Include any Windows hang report. |
| `MUO-1125` | The client could not load or draw the selected world map. | Check whether the map files are available and note the affected facet if the problem repeats. |
| `MUO-1126` | The screenshot could not be captured or saved. | Check access and free disk space in the screenshot folder, then try again. |
| `MUO-1127` | The BadNewbie Paperdoll background covers the character profile and party scroll icons. | Record the desktop style and affected icons if this recurs. |
| `MUO-1128` | A player or creature silhouette remains after the entity leaves view. | Record which entity left view and when its silhouette stayed on screen. |
| `MUO-1129` | A bound hotkey inserts text or interferes with mouse input while held. | Record the assigned key, the focused field, and how mouse input changed. |

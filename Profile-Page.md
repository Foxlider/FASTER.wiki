## Profile
### Profile Settings

![Page](https://github.com/user-attachments/assets/e54e30f9-d3d3-4640-adc1-6e19c77509e6)

**Profile Name** Updates the profile's name on the bottom of the page and the Profile List

**Server File** Selects the Arma3Server executable. Automatically filled if Arma3 location is filled.

**Port** Specify the Arma3 server port

### Mods
**Load from File** Enable and disable mods from a mod preset file

**Copy Mods keys** Copy the loaded mod keys to the keys folder

**Clear Keys** Clears all keys from the keys folder

**DLC** Select the DLC/s you want loaded onto the server

You can sort the modlist mods by clicking the ID header or the Name header.
You can also copy loaded mods from a modlist by right-clicking the header and selecting "Copy from"
The number of loaded mods is displayed at the bottom of the modlist
 
**ID** The mod's ID
> [!NOTE]
> Local Mods also have an automatically generated ID that do not match the steam Workshop ID

**Server Only** Ticked if the mod is enabled in the Server Only Modlist

**Server + Client** Ticked if the mod is enabled in the Client Modlist

**HC** Ticked if the mod is enabled in the headless Client Modlist

**OPT** Ticked if the mod is enabled in the Optional Modlist

**Name** The mod's name

### Bottom Panel
**Profile Name** You can right click the Profile name at the bottom to display a few options such as : 
- Open File Location : Will open the profile's location on disk
- Delete Profile : Will (obviously) delete the profile
If you hover on the profile name, the profile's ID is displayed  
![profileName](https://github.com/Foxlider/FASTER/assets/78136088/7fc0c66d-a07b-41ce-ba11-b8ae2658da68)

**Save Button** The save button will save the current settings and write the output of the panels into their respective arma3 config files

**Launch Button** This will launch the Arma3 Server and copy the command line to clipboard. If headless clients are activated, they will be launched and their command line copied to clipboard.
> [!NOTE]
> The Launch Button does not update the config files so you can manually edit them if you want. You must press the Save Button to update them (Ex. when changing a mission)

## Missions
![Missions](https://github.com/Foxlider/FASTER/assets/78136088/403f69e0-0571-488d-a0c1-8aa2bc1191a8)

### Missions Panel
![EMS and MO](https://user-images.githubusercontent.com/19773387/95013092-285f3800-063e-11eb-871f-16e1bded1d85.png)

**Mission Selector override** Toggle between the Easy Mission Selection and the Mission Override
> [!NOTE]
> The mission override is the one written in the cfg file. The EMS generates the mission text automatically. You can select the missions you want and switch to MO to edit the parameters

**Refresh Button** Refresh the mission list

**Difficulty Preset** Sets the Difficulty Presets Missions will use by default

**AutoInit** Will start the mission automatically when the server starts
> [!NOTE]
> This option is only enabled if the Persistent Battlefield is enabled

**Persistant Battlefield** When enabled, the mission will keep running after all players have left the server

**AutoSelect mission** Will select the next mission automatically after one is finished

**Random Order** Will randomize the AutoSelect mission order

### Difficulty Settings

All these fields sets the custom Difficulty Settings

### Arma3Profile Output

This panel shows the generated output that will be written in the profile.Arma3Profile. 
The output is regenerated and updated in realtime if a value above is modified.
> [!NOTE]
> You can manually edit the output at your liking and it will be written to the file .The content will only be rewritten if a value above is modified.

## Server
![Server](https://github.com/user-attachments/assets/1020a311-c86d-4bdf-b428-f9f6b8c773ab)

### Server Options

**Server Hostname** Sets the Server's name displayed on the Launcher and Server List

**Password** The server's login password

**Admin Password** The Admin password to login as admin

**BattlEye** Enables or disables BattlEye Anti-Cheat on the server

**Server Ranking** Enabled the player statistics file on the server

**Max Players** Maximum number of players on the server

### Network Settings
**Loopback** Enables LAN only mode

**UPNP** Enables UPNP mode on the server (automatic port forwarding)
> [!NOTE]
> UPNP is not supported on every router.

**Disconnect Timeout** Timeout before kicking a player that lost connection (from 5 to 90 seconds)

**Max Desync** Max Desync value before kicking a player

**Max Ping** Maximum ping of a user before kicking him

**Max Packet Loss** Maximum packet loss before kicking a user

### AntiFlood Settings
![AntiFloodSettings](https://github.com/user-attachments/assets/bc0625aa-bfce-406e-85d5-39ca1488b4e3)

**Enable AntiFlood** Default off

**Cycle Time** Time in seconds for each message check

**Cycle Limit** Maximum messages allowed per cycle

**CycleHardLimit**  Total limit of messages before instant action

**EnableKick**: Kick players who spam. Off to just log the errors to RPT

### Server Advanced
![ServerAdvanced](https://github.com/Foxlider/FASTER/assets/78136088/a326ff04-2526-42a2-a466-2d13eeceafa9)

**Allow File Patching** Sets if File Patching is allowed to All Clients, Headless only or No Clients

**Verify Signatures** Sets the signature verification system (the old Arma2 system is available but not advised)

**Kick duplicates** Kicks users with the same ID

**Kick on slow Network** If enabled, players will be kicked if they trigger one of the max values in [Network Settings](https://github.com/Foxlider/FASTER/wiki/Profile-Page#network-settings). If disabled, a message will be triggered but the player won't be kicked.

**Log Objects Not Founds** To skip logging "Server: Object not found" messages

**Skip Description Parsing** To skip parsing of description.ext/mission.sqm

**Ignore Mission Load Errors** The mission will load no matter the amount of loading errors

**Lobby Idle Timeout** Time a user is able to spend in the lobby before being kicked for inactivity

**Role Idle TimeOut** Role selection timeout

**Debriefing Idle Timeout** How long you can sit in the debriefing screen before timeout 

**Briefing Idle Timeout** How long you can sit in the briefing screen before timeout

**Voting Time Out** How long A vote lasts

**Arma Units Timeout** Defines how long the player will be stuck connecting and wait for [armaUnits data](https://units.arma3.com/). Player will be notified if timeout elapsed and no units data was received

**Queue Size LogG** If a players message queue gets larger then the selected value (Default off unless value is added) and `#monitor` is running, dump their messages to a logfile for analysis

**Steam Protocol Max Data Size** Change this setting if the server info is not correctly displayed on the Launcher (incomplete modlist)
> [!IMPORTANT]
> Some older routers do not support higher values and may cause issues.

**Admin IDs** ID's of server admins. These won't be prompted for a password when logging in as admin

### VON Settings
**On/Off** Enables or disables Voice Over Net

**VoN Codec** Sets the Audio Codec for Voice over Net. Either SPEEX (default) or OPUS

**Codec Quality** Sets the audio quality of VoN

### Voting Settings
**On/Off** Enables or Disables voting on the server

**Min Players** Minimum players for a vote

**Vote threshold** Sets the Threshold of the vote

### Headless Clients
**On/Off** Enables or Disables Headless Clients on server

**Launch HCs** Launch the headless Clients manually

**Headless IPs** IPs of the Headless Clients

**Local Clients** IPs of the Local Clients

**Number of HCs** Sets the amount of Headless Clients to launch
> [!WARNING]
> Only enable headless Clients if your missions support it. This would otherwise cause unwanted network traffic and performance issues. HCs also count in the player count.

### Permissions Settings
**Enable Drawing on Map** Can allow or prevent players from drawing in the map (usually left activated)

**Skip Lobby** Will skip the Mission Lobby
> [!NOTE]
> This setting is not always applied because it can be overwritten by many different settings

**Arma Required Build** Force users to have an Arma build higher that the selected number

### Logging Options 
**On/Off** Enables or disables NetLog
> [!NOTE]
> If you want to disable logging altogether, I'd advise adding `-noLogs` as command parameter

**LogFile name** Sets the name for logfiles

**Timestamp format** Format for timestamps on logs

### Scripting Settings

This is reserved for advanced server managers and should be left untouched if you don't know what it is

### MOTD
**Message of the Day** Sets the message of the day displayed at server start or when users log in

**Delay** Delay in seconds between each MOTD lines

### Server.cfg Output

This panel shows the generated output that will be written in the server.cfg file. 
The output is regenerated and updated in realtime if a value above is modified.
> [!NOTE]
> You can manually edit the output at your liking and it will be written to the file .The content will only be rewritten if a value above is modified.

## Performance
![Performance](https://github.com/user-attachments/assets/4f89cf14-4124-4d8d-9a06-dfa1867162a3)

### Performance Tweaks
These parameters are used to set the Basic.cfg file. The default parameters are the arma3 default and should be enough for most users. 
Don't tweak them unless you know what you are doing as this could cause network issues and performance issues.
Some presets are available depending on your network speed  
![presets](https://user-images.githubusercontent.com/19773387/95013133-7aa05900-063e-11eb-8261-07a6c5bbe5a8.png)

**Server Language** Explanatory 

**Force Maximum Memory** Memory allocation limit to number (in MegaBytes)

**Enable Hyper Threading** Enables the use of hyper-threading CPU cores which might slightly improve performance in certain scenarios.

**Force CPU Count** Define number of CPUs/cores available. 

![ForceCPUCount](https://github.com/user-attachments/assets/cd211a85-3132-4a46-815a-b459dc5e1e68)

**-hugePages** Enables hugepages with the default memory allocator ([malloc](https://community.bistudio.com/wiki/Arma_3:_Custom_Memory_Allocator)) for both client and server.

**-loadMissionToMemory** Server will load mission into memory on first client downloading it. Then it keeps it pre-processed pre-cached in memory for next clients, saving some server CPU cycles. 

**-enableSteamLogs** 

**-bePath** Defines the path to BattlEye Folder

**-keysFolder** Adds folders out of which .bikey files are loaded

    Separated by semi-colons
    Absolute path and multiple stacked folders are possible

Example

`-keysFolder=@modfolder/keys;@othermodfolder/keys;`

Note that by default, the base game "keys" folder is included, but it can be excluded by having `!keys` in the list

`-keysFolder=!keys;@modfolder/keys;@othermodfolder/keys;`


**-exThreads** Option to define extra threads.

    File operations - Use a dedicated thread for file operations (enabled when ExThreads is 1 or 3 or 5 or 7).
    Texture loading - Use a dedicated thread for loading textures (enabled when ExThreads is 2 or 3 or 6 or 7).
    Geometry loading - Use a dedicated thread for loading geometry data (enabled when ExThreads is greater than or equal to 4).

**Command Line arguments** Adds arguments to the auto-generated command line. Arguments you can use and what they do can be found [Startup Parameters](https://community.bistudio.com/wiki/Arma_3:_Startup_Parameters) and [Advanced Parameters](https://community.bistudio.com/wiki/Arma_3:_Launcher_-_Advanced_Parameters)
> [!TIP]
> Ensure you use only arguments for servers

### Basic.cfg Output
This panel shows the generated output that will be written in the basic.cfg file. 
The output is regenerated and updated in realtime if a value above is modified.
> [!NOTE]
> You can manually edit the output at your liking and it will be written to the file .The content will only be rewritten if a value above is modified.
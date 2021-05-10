### FASTER on dedicated server
0. Make sure you have DirectX and the following packages (linked on the bottom [of this page](https://arma3.com/requirements)) installed.
1. Download FASTER and steamCMD
2. Unzip steamcmd and move it to your desired location. This folder is where your steam mods are being saved so make sure you have enough space! 
For this tutorial we are using `S:\Games\Arma3\steamcmd`
3. Unzip the FASTER release.zip and move it to your desired location. 
For this tutorial we are using `S:\Games\Arma3\FASTER_1_7aH3`
4. Start FASTER, in the inital setup screen set your `Steam Username` and `Steam Password` (FASTER won't steal your credentials, I swear!)
5. In the setup window set the steamCMD directory to `S:\Games\Arma3\steamcmd`
Set the Arma server install direcory to your desired location, e.g. `S:\Games\Arma3\Server`

![Initial Setup](https://github.com/MildlyInterested/Arma3-Stuff/blob/8c708aa95517418075201575efeb7b140de271ee/Player_HCs_Server_FPS_Logging/FASTER_pictures/FASTER_initial.png)

6. Click Continue, you will now be on the "Steam Updater" main page. It should look like this:

![Main page Steam updater](https://github.com/MildlyInterested/Arma3-Stuff/blob/a638b0c3283b3ae615a71b7c406167f34f05c323/Player_HCs_Server_FPS_Logging/FASTER_pictures/FASTER_main_updater.png)

7. Click the "update" button at the bottom to download the Arma Server files (~7GB). If you wan't to play missions with GM or S.O.G CDCLs change the "Version" from `Stable` to `Creator DLC`. This will download an additional 7GB.


### Server Profile Setup
1. Do not touch the "Server File" directory, but verify its ending with \arma3server_x64.exe
2. In the "Mods" tab select the mods you want. If you're new to arma hosting ignore the "Server" tab, ALL  mods that should be running are to be selected in the "Client" tab, "Headless" column should be same as "Client" tab. (Simply rightclick on column header and select "copy from client". 
2. In the "Missions" tab select the mission you wan't to run. Depending on the mission you might wanna tick the "AutoInit" and "Persistant Battlefield" checkboxes (the mission maker will tell you), customize your custom difficulty options in the "Difficulty settings" to the right or use one the presets named "Recruit", "Regular" etc. 
3. In the "Server" tab choose a name for your  server, same for passwords, any other settings in there depend on your preferences. Ensure if mods you're running need "Filepatching" (available in "Server Advanced" drop down) or Battleeye (Server Options) enabled. 
4. In the "Performance" tab select the correct preset for your available upload speed (10Mbit upload, use 1Mbit preset and so on), DONT CHANGE ANYTHING ELSE. Ticking the "Hyper threading" checkbox is advisable, you may also add the -limitFPS=120 to the "command line arguments" field.





### FASTER on client pc (don't read this unless you're told so)
1. Download FASTER and steamCMD
2. unzip steamcmd, put it somewhere logical like `S:\Games\Arma3\steamcmd`
3. copy the FASTER.exe somewhere nice too, like `S:\Games\Arma3\FASTER 1.7aH3`
4. start FASTER, set steamCMD directory to S:\Games\Arma3\steamcmd, choose your arma server install directory. e.g. S:\Games\Arma3\Server
5. on the Steam updater main page click the "update" button, it'll download about 10GB
6. go to "Settings" (bottom left), "Folders to search for local mods" and click the plus icon
7. Select the !Workshop folder in your normal arma client install, for me that would be S:\Games\Steam\steamapps\common\Arma 3\!Workshop
8. Now if you go to "Local Mods" main tab you'll have a list of all currently available arma mods
9. Ignore the "Steam Mods" main tab, thats only used for dedicated server installs
10. Under "Server Profiles" click the plus icon and create your profile

`as of FASTER 1.7a H3`

***

### FASTER on dedicated server
0. Make sure you have DirectX and the following packages (linked on the bottom [of this page](https://arma3.com/requirements)) installed.

> **Note:** If you double click the `arma3server_x64.exe` and it boots up fine you have everything installed, if it throws an error you don't.

1. Download FASTER and steamCMD

2. Unzip steamcmd and move it to your desired location. For this tutorial we are using `S:\Games\Arma3\steamcmd`

> **Note:** This folder is where your steam mods are being saved so make sure you have enough space!

3. Unzip the FASTER release.zip and move it to your desired location. 
For this tutorial we are using `S:\Games\Arma3\FASTER_1_7aH3` (its best practice to not have `.` or `spaces` in your file path)

4. Start FASTER, in the inital setup screen set your `Steam Username` and `Steam Password` (FASTER won't steal your credentials, I swear!)

5. In the setup window set the steamCMD directory to `S:\Games\Arma3\steamcmd`
Set the Arma server install direcory to your desired location, e.g. `S:\Games\Arma3\Server`

![Initial Setup](https://github.com/MildlyInterested/Arma3-Stuff/blob/6ad9dd5adbc613ba61b830ceb2660a0e359da261/FASTER_pictures/FASTER_initial.png)

6. Click Continue, you will now be on the "Steam Updater" main page. It should look like this:

![Main page Steam updater](https://github.com/MildlyInterested/Arma3-Stuff/blob/6ad9dd5adbc613ba61b830ceb2660a0e359da261/FASTER_pictures/FASTER_main_updater.png)

7. Click the "update" button at the bottom to download the Arma Server files (~10GB). If you wan't to play missions with the GM or S.O.G CDCL change the "Version" from `Stable` to `Creator DLC`. This will download an additional 7GB.

> **Quick Tip** Loading the latest CDLC (S.O.G) requires you to put `-mod=vn;` into the "Command Line Arguments" located in the "Performance" tab, the other DLCs can be selected in the "Profile" Tab.


### Server Profile Setup
1. Create a new Server Profile, each Profile will be its own server with own settings, modset and ports.

1. On the Profile tab verify that the "Server File" path endsd with `\arma3server_x64.exe`, leave the "Port" at `2302`.

1. To the right of that you can now select the mods you want to run. If you're new to arma hosting ignore the "Server" tab, **ALL** mods that should be running are to be selected in the "Client" tab, "Headless" column should be same as "Client" tab. Simply right click on the column header and select "Copy from Client".

1. In the "Missions" tab select the mission you want to run. Depending on the mission you might wanna tick the "AutoInit" and "Persistant Battlefield" check boxes (the mission maker will tell you). 
Customize your custom difficulty options in the "Difficulty settings" to the right or use one the presets named `Recruit`, `Regular` etc.

3. In the "Server" tab choose a `Server Hostname` (that's what you will see in the ingame server browser) for your server, `Password` and `Admin Password`.
The other settings in there depend on your preferences. Check if the mods you're running need "Filepatching" (available in "Server Advanced" drop down) or Battleeye (Server Options) enabled.

4. In the "Performance" tab select the correct preset for your available upload speed. If there isn't one matching your upload speed select the closest preset that's *below* your upload speed.
**DONT CHANGE ANY OTHER NETWORK SETTING!**
> **Quick Tip** Ticking the "Hyper threading" checkbox is advisable, you may also add the `-limitFPS=500` to the "Command Line Arguments" box.
5. For a complete profile setup check the [Exemplary Mission Setup](https://github.com/Foxlider/FASTER/wiki/Exemplary-Mission-Setup) page.



### FASTER on client pc (if you really want to...)
1. Download FASTER and steamCMD
2. unzip steamcmd, put it somewhere logical like `S:\Games\Arma3\steamcmd`
3. Unzip the FASTER release.zip and move it to your desired location. 
For this tutorial we are using `S:\Games\Arma3\FASTER_1_7aH3` (its best practice to not have `.` or `spaces` in your file path)
4. start FASTER, set steamCMD directory to `S:\Games\Arma3\steamcmd`, choose your arma server install directory. e.g. `S:\Games\Arma3\Server`
5. On the Steam updater main page click the "update" button, it'll download about 10GB
6. On the main page go to "Settings" (bottom left), "Folders to search for local mods" and click the plus icon.
7. Select the !Workshop folder in your normal arma client install, for me that would be `S:\Games\Steam\steamapps\common\Arma 3\!Workshop`
> **Quick Tip** the `!Workshop` folder is hidden by default, make sure your explorer is showing you hidden folders.
8. Now if you go to "Local Mods" main tab you'll have a list of all currently available arma mods
9. Ignore the "Steam Mods" main tab, thats only used for dedicated server installs
10. Under "Server Profiles" click the plus icon and create your profile, the rest is explained in "Server Profile Setup"

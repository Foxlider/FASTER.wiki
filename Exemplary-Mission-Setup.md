### Liberation
> [!TIP]
> **Quick Tip:** Like with every software, remember to click save after every few step or so. (if you don't know what the save symbol is.... god are you young)
#### Basics

1. Get the PBO from the [github releases](https://github.com/KillahPotatoes/KP-Liberation/releases/tag/v0.96.7a) tab. 
If it is a steam mission use [this steam workshop downloader](https://steamworkshopdownloader.io/) to download the mission PBO.

2. Copy the file with `.pbo` ending into the `mpmissions` folder on your server.

3. Now Create a Profile for your Server. Name it appropriately (or not, I don't care).

![Liberation Profile page](https://github.com/MildlyInterested/Arma3-Stuff/blob/main/FASTER_pictures/FASTER_Lib_Profile.png)

#### Mod Setup

4. Mods are next. Create your mod preset in your local Arma launcher and export it, you'll get a HTML file.
Go to the "Steam Mods" Main page and click the page symbol to import the HTML preset into FASTER. Click update all (clock icon) to download all missing mods.

> [!TIP]
> **Quick Tip** If you're looking to create presets from steam collections this [Preset generator](https://armapresetcreator.com/) is a great tool.


![HTML Import](https://github.com/MildlyInterested/Arma3-Stuff/blob/d3cef46bf4551d51217b67654455a740e5cd3853/FASTER_pictures/FASTER_import_HTML.png)

5. The mods are now downloaded on your server install.

6. Back to your Liberation Server Profile. Click the "Load from File" button and import your HTML preset from before. This will select the correct mods to be loaded. You will see checkboxes being ticked in the "CLIENT" mod column. 

> [!TIP]
> If you want to use key verification click the "Copy Mods Keys" button after you have imported your HTML preset.

![Liberation Profile page](https://github.com/MildlyInterested/Arma3-Stuff/blob/main/FASTER_pictures/FASTER_Lib_Profile.png)

7. Ignore the "SERVER" mods column unless you know what you're doing (which, face it, you don't if you're reading this). **All mods should be ticked in the CLIENT column.**

8. Headless clients should be running the same modset, to select the correct checkboxes simply right click on the column header and select "Copy From Client".

![Copy Mods Column](https://github.com/MildlyInterested/Arma3-Stuff/blob/d83f65b6e63d18941568abf0902b6169b39f83dd/FASTER_pictures/FASTER_Lib_CopyModsColumn.png)

9. Mods are done, onto mission setup and server difficulty.

#### Mission rotation & Server difficulty

10. Comparing the suggested difficulty settings from liberation (mentioned [here](https://github.com/KillahPotatoes/KP-Liberation#recommended-difficulty-settings)) we configure our difficulty.

> [!TIP]
> **Quick Tip:** Too see what the 0,1 and 2 mean check the official BI wiki [here](https://community.bistudio.com/wiki/server.armaprofile))

11. Click on "Mission selector override" and paste the Mission rotation from the Liberation github into it 
```
forcedDifficulty = "custom";

class Missions
{
    class kp_liberation
    {
        template = "kp_liberation.Altis";
        difficulty = "custom";
    };
};
```

12. Change the part after `template =` to match your missions file name. So if your mission name is `Mildlysawesome_kp_liberation.Chernarus` you would change the mission selection to:
```
forcedDifficulty = "custom";

class Missions
{
    class kp_liberation
    {
        template = "Mildlysawesome_kp_liberation.Chernarus";
        difficulty = "custom";
    };
};
```

13. Liberation is a persistent mission meaning you want to keep the mission loaded even after everyone disconnects. For that you have to tick the check boxes "Persistant Battlefield" and "AutoInit".

![Lib Missions Tab](https://github.com/MildlyInterested/Arma3-Stuff/blob/08a287c7c12180cd4f5a1001aa482216835391af/FASTER_pictures/FASTER_Lib_MissionTab.png)

#### Hostname & Server config

14. Choose your server name, password (if any) and admin password (strongly suggested). Basically copy all settings seen in the picture below. If you're on a home connection you can tick "UPNP" to enable automatic port forwarding.

> [!TIP]
> Change "Verify Signatures" to "Activated" if you copied mod keys earlier.

You can also add your [Steam64ID](https://steamid.io/) to the "Admin ID" box to save yourself the hassle of typing in the "Adminpassword", simply doing "#login" is enough then.

> [!TIP]
> **Quick Tip:** to login as admin type "#login adminpassword" in chat, for a list of available admin commands see the [BI wiki](https://community.bistudio.com/wiki/Multiplayer_Server_Commands)

![Lib server](https://github.com/MildlyInterested/Arma3-Stuff/blob/c682e41e1d0b17357842365bb17e2a012d4593d6/FASTER_pictures/FASTER_Lib_ServerTab.png)

#### Network config & Command Line arguments

> [!NOTE]
> Quick Disclaimer: these settings should work with a normal 34 player Server. Anything more and you really shouldn't be looking at this guide to get network configs. 

15. Select the correct "load Performance Preset" for your bandwidth (**UPLOAD**). If there is no preset for your bandwidth select the next lowest one.

16. Tick the "enable Hyper Threading" checkbox and add `-limitFPS=500` to "Command Line Arguments"

![Lib perf tab](https://github.com/MildlyInterested/Arma3-Stuff/blob/78a6106a51b07c5c1cf0f73f64ea78e87cc283e7/FASTER_pictures/FASTER_Lib_PerfTab.png)

#### You're done! Click the play button and enjoy!

(17.) You should see three Arma windows open and loading. If someone ever asks for your server logs right click on the profile name at the bottom and select "Open File Location". The latest .rpt file is what you're looking for.

![Lib rightclick](https://github.com/MildlyInterested/Arma3-Stuff/blob/111004afe0d9250199996ce82d795603b4eeb858/FASTER_pictures/FASTER_Lib_rightclick.png)


### Antistasi
Same procedure, just different mission file.

Mission Names of inhouse-supported maps can be found here
https://official-antistasi-community.github.io/A3-Antistasi-Docs/beginners_guide/raw_beginners_guide.html#how-to-set-up-a-game

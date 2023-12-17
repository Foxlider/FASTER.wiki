## How to setup a bat file to schedule the start of the server




### 1. How to get the commandline
Faster will provide you the command lines needed to start the server in two ways:





1. In the Faster Program, in your server profile in the Profile Tab, you can find the commandline in the bottom.
![grafik](https://user-images.githubusercontent.com/56258612/186762325-815907ca-4968-4ff8-b539-5ce16154bf01.png)



2. Everytime you Start the server from the same page, the most recent Command line will be put in your clipboard.
Meaning, when you start the server with headless clients, the commandline for said HC will be provided to you this way.
![grafik](https://user-images.githubusercontent.com/56258612/186762563-087fd7be-f28f-4ec1-ab0c-61c80c40df86.png)






### 2. Create the .bat file

The bat file should look like this
```
@echo off 
start PATHTOSERVER.EXE INSERTCOMMANDLINE HERE
```

Example
```bat
@echo off

start D:\A3\A3_Server\arma3serverprofiling_x64.exe -port=2402 "-config=D:\A3\A3_Server\Servers\_a8b840e3c50a4aa886a92f1a5461b82c\server_config.cfg" "-cfg=D:\A3\A3_Server\Servers\_a8b840e3c50a4aa886a92f1a5461b82c\server_basic.cfg" "-profiles=D:\A3\A3_Server\Servers\_a8b840e3c50a4aa886a92f1a5461b82c" -name=_a8b840e3c50a4aa886a92f1a5461b82c "-mod=@MODSMODSMODS;" -enableHT -netlog

:: start D:\A3\A3_Server\arma3serverprofiling_x64.exe -client -connect=127.0.0.1 -password=SERVERPASSWORD "-profiles=D:\A3\A3_Server\Servers\_a8b840e3c50a4aa886a92f1a5461b82c_hc1" -nosound -port=2402 "-mod=@MODSMODSMODS;" -enableHT

```
`::` is to make a comment - in the example, I initially used hc here but decided against using them temporarily.

### 3. How to schedule execution of this .bat file

The easiest way is to put prevoius made .bat file in your autostart / autorun folder that gets executed everytime, your windows maschine is booting.

You'll be able to find the folder here:

`C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

Alternative you can use the Windows Task Scheduler to start the .bat at given conditions.
The Windows Task Scheduler also allows you to restart the box on a given time if need be.



### 4. Advanced Example BAT File with HC Support

```bat
@echo off

:: ### DEFINE VARIABLES ###
SETLOCAL
	:: Set Server Relevant Information
		set serverpath= D:\serverA3\Server1\arma3server_x64.exe

		set server_cmd_line= -port=2402 "-config=D:\serverA3\Server1\Servers\_d6a879118a724075bb2937a17a1ad6ec\server_config.cfg" "-cfg=D:\serverA3\Server1\Servers\_d6a879118a724075bb2937a17a1ad6ec\server_basic.cfg" "-profiles=D:\serverA3\Server1\Servers\_d6a879118a724075bb2937a17a1ad6ec" -name=_d6a879118a724075bb2937a17a1ad6ec "-mod=gm;@ACE_3_Extension_Animations_and_Actions_;@LAMBS_Danger_fsm;@LAMBS_Suppression;@Death_and_Hit_reactions;@Alternative_Running;@Gruppe_Adler_Trenches;@CVO_Auxiliary_Mod;@ACE_Tracers;@ACE_Particles;@Altis_90_s;@Sullen_Skies__Altis_Stratis_Malden_;@Livonia_Lighting_Replacement;@CBA_A3;@ACRE2;@ace;@Zeus_Enhanced;@ACRE_Animations;@ArmaFXP__Smoke_Edit;@Arganiny_s_Civilian_Project;@Gorkas_n_Gear;@GRAD_Sling_Helmet;@Hate_s_Digital_Camera;@Helicopter_Turbulence;@Immersion_Cigs;@WMO__Walkable_Moving_Objects;@Zeus_Enhanced__ACE3_Compatibility;@VET_Unflipping;@Melee;@Immerse;@EO_GM_GEAR;@Animate;@Align;@ACE_Interaction_Menu_Expansion;@Advanced_Urban_Rapelling_v2_remade_;@Advanced_Vault_System_Remastered;@Breach;@DynaSound_2;@Enhanced_Soundscape;@O_T_Expansion_Eden;" "-serverMod=@Deformer;@Simple_Craters;" -enableHT -netlog -maxMem=15000 -hugepages -enableSteamLogs -bandwidthAlg=2 -limitFPS=1000 -loadMissionToMemory

		set client_cmd_line= -client -connect=127.0.0.1 -password=cheesuschrist "-profiles=D:\serverA3\Server1\Servers\_d6a879118a724075bb2937a17a1ad6ec_hc2" -nosound -port=2402 "-mod=gm;@CBA_A3;@ace;@ACRE2;@Zeus_Enhanced;@WMO__Walkable_Moving_Objects;@ArmaFXP__Smoke_Edit;@Breach;@Animate;@Melee;@Align;@ACRE_Animations;@Helicopter_Turbulence;@Immerse;@Advanced_Urban_Rapelling_v2_remade_;@Immersion_Cigs;@VET_Unflipping;@Advanced_Vault_System_Remastered;@ACE_Interaction_Menu_Expansion;@Enhanced_Soundscape;@Zeus_Enhanced__ACE3_Compatibility;@Hate_s_Digital_Camera;@DynaSound_2;@ACE_3_Extension_Animations_and_Actions_;@Altis_90_s;@Sullen_Skies__Altis_Stratis_Malden_;@Livonia_Lighting_Replacement;@ACRE2_Global_Mobilization_Compatibility;@Arganiny_s_Civilian_Project;@Gorkas_n_Gear;@EO_GM_GEAR;@ACE_Compat__GM;@LAMBS_Danger_fsm;@LAMBS_Suppression;@Death_and_Hit_reactions;@Alternative_Running;@O_T_Expansion_Eden;@Gruppe_Adler_Trenches;@GRAD_Sling_Helmet;@CVO_Auxiliary_Mod;" -maxMem=15000 -enableHT -hugepages -enableSteamLogs -bandwidthAlg=2 -limitFPS=1000 -loadMissionToMemory

		set /A HC=2
		set /A delay=30

	:: Set Meta Data
		set game=ArmA3
		set modset=HAM Altis 90

:: ### START of CODE ###

Echo (%DATE% %TIME%) [ServerStart] [%game%] [%modset%] [HC: %HC%] Starting Dedicated Server...


start %serverpath% %server_cmd_line%

if %HC% GTR 0 FOR /L %%i IN (1,1,%HC%) DO call :Start_HC %%i

Echo.
Echo.
Echo (%DATE% %TIME%) [ServerStart] [%game%] [%modset%] [HC: %HC%] Done.

pause
goto:eof


:: ### END of CODE ###

:: ### DEFINE FUNCTIONS ###
:Start_HC
	timeout /t %delay%
    echo.
	Echo (%DATE% %TIME%) [ServerStart] [%game%] [%modset%] Starting Headless Client Nr. %~1 of %HC% ...
	start %serverpath% %client_cmd_line%
```
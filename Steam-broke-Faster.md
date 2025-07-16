# Steam broke Faster (again) - How to update Mods?

### Why does this happen?

TLDR: Faster uses a reverse Engineered Library called Bytex. Since its reverse engineered, it will have issues any time, steam changes something in their API (SteamCMD).

<details>
<summary>Trivia</summary>
<br>

```
Father Zorn:
  silly idea, but would it be sensible to have a setting somewhere in the faster settings to say "use bytex" or "use steam API".
  so people can temporarily use steamapi to update their servers until bytex is fixed or something?
Keelah:
  Short : no
  Long : SteamCMD is a piece of crap and is such a hellish thing to manage I wanted to find a backup and Bytex was it. 
  Note : I assume you meant SteamCMD not API because FASTER never used the api directly
  Bytex is a wrapper around SteamKit2, a library used for dotnet stuff related to Steam
```

</details>


# How can I update my mods while Faster is getting fixed?

## 1. The old way: Manual Upload

<details>
<summary>How To</summary>
<br>

- manually uploading the individual mods from your gaming pc to faster mod staging folder
- Can take ages
- Tedious

</details>

## 2. Batch File by Discord User `LEO`
Discord User `LEO` made a Batch script to manually downloading your mods through steamCMD

<details>
<summary>The Batch Script</summary>
<br>

```
Instructions:

Make a .bat file and paste the below, you'll need to use SteamCMD for it. 
This temporary solution should work for yall to download mods manually then copy pasta to mod staging directory...
1- Create a .bat file and paste the script below
2- Set your steam cmd path / a folder for where the mods will be downloaded / steam username / the mod you want to download (One mod only)
3- Run the .bat file and you will be asked to type your password. (should get cached for future downloads)
```

```bat
@echo off
setlocal

:: ========== CONFIGURATION ==========
set STEAMCMD_PATH=C:\steamcmd\steamcmd.exe
set MODS_DIR=D:\Arma3Server\mods
set STEAM_USERNAME=your_steam_username
set MOD_ID=450814997
:: ===================================

:: Download the mod
%STEAMCMD_PATH% +login %STEAM_USERNAME% %STEAM_PASSWORD% +workshop_download_item 107410 %MOD_ID% +quit

:: Copy mod folder with same name (MOD_ID) – no renaming
xcopy /E /I /Y "V:\2nd-arma3\steam\steamcmd\steamapps\workshop\content\107410\%MOD_ID%" "%MODS_DIR%\%MOD_ID%" >nul

exit
```
Disclaimer: This did not work for me personally, but results may vary


</details>


## 3. `Ajelando`: I dont know how but i found a workaround

<details>
<summary>How To</summary>
<br>

```
  I dont know how but i found a workaround
  I used SteamCMD to re-download ACE and CBA and update Arma 3,
  pasted the "a bunch of number" folder mod into the faster's mod staging folder,
  and launched the server closing my eyes (i think you can do it with your eyes open too)
```


</details>


## Got other suggestions?
Ping People with the Wiki Contributer Role on faster Discord


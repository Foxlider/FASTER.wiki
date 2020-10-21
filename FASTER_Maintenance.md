## FASTER Maintenance Module

### Main Menu
As of 1.7, there are a few options available for Maintenance.
FASTER will be released with the `FASTER_Maintenance.exe` executable. 
Just press the number of the menu on you keyboard to access the option

1. [FASTER Settings Backup](https://github.com/Foxlider/FASTER/wiki/FASTER_Maintenance#faster-settings-backup)
2. [Steam CMD Cleanup](https://github.com/Foxlider/FASTER/wiki/FASTER_Maintenance#steamcmd-cleanup)
3. [Set Install Environment Variable](https://github.com/Foxlider/FASTER/wiki/FASTER_Maintenance#set-install-environment-variable)
4. // UNUSED YET //
5. [Migration to FASTER 1.7](https://github.com/Foxlider/FASTER/wiki/FASTER_Maintenance#migration-to-faster-17)  
0. Quit

***

### FASTER Settings Backup
A little MessageBox will appear. You will have to select a folder for you to backup your files. 
You can select whatever folder you want and create your own folders.

After that, every files in `%localappdata%\FoxliCorp` will be copied in the folder you selected, in a subfolder named by date
> __Example :__ You chose the folder `C:\\User\Documents\FASTER_Backups` then it will create the following folder structure :   
> ```
> FASTER_Backups\
> └─BACKUP-15-10-2020\
>   └─1.5.4.0\
>     └─user.config
>   └─1.6.1.0\
>     └─user.config
>   └─1.6.2.0\
>     └─user.config

### SteamCMD Cleanup
Is not yet supported (sorry :x)

### Set Install Environment Variable
A little MessageBox will appear. You will have to select the location for .NET installation on your computer/server.
After selecting it, the Environment Variable will be set and FASTER should be in this folder from now on.

### Migration to FASTER 1.7
The migration process is a bit more complicated. 
First, you will be prompted if you want to backup your settings. If yes, please refer to the [Backup Process](https://github.com/Foxlider/FASTER/wiki/FASTER_Maintenance#faster-settings-backup)

After that, you will be prompted to select the FASTER version to migrate from. 
The program will provide you with each detected version with the date of last update.
Each profile registered in the previous version will be converted to the new system.  
![migration progress](https://user-images.githubusercontent.com/19773387/95339800-c2301a80-08b4-11eb-92f1-538395999fec.png)

> __WARNING :__ Not all values can be converted and it's highly advised that you check again the values after conversion. For example, your profiles and names will be converted but not modlists and missions. Most values are converted but some could not.

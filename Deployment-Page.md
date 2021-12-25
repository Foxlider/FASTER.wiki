This page details the new Mod Deployment system since 1.8 

![Page](https://user-images.githubusercontent.com/19773387/147383875-3eb63a32-ada4-4faa-a283-e4ae2b023fc9.png)

### Top Panel

The selected Arma Directory is located at the top. Click the Folder button to select any directory.   
**Deploy All** : Deploy all available mods to the folder  
**Clean** : Remove all symlinks from the folder  

### Modlist

**Checkmark** : Indicated if the mod is linked in the directory  
**Link/Unlink Icon** : Click to create or remove a symlink between your mod and the arma directory  
  
**Browser Icon** : Open the mod workshop page  
**Folder Icon** : Open the location of the mod  
  
## How does it work

![Diag](https://user-images.githubusercontent.com/19773387/147383835-630a350b-a4c0-4a46-bf4b-db20e621808c.png)

Mods are all stored in a Staging Directory. Each mod is stored by an ID : 
- Workshop mods are identified by their Workshop ID
- Local mods are identified by a generated ID that should not collide with any Workshop mod

The Deployment process will create a symlink in the selected directory.  
When changing directory, linked mods will be scanned and refreshed.  


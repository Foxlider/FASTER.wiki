# Common Issues and How to Avoid them

## 1. Do not put your Mod Staging Folder in the same Folder as your Arma3 Server Folder
This can cause Issues, especially with local mods being placed there.

### Why?
To Deploy Mods with Faster, Faster creates a SymLink Folder of the **Deployed** Mods inside the Arma3Server Folder and links them to the associated mod folder in the Mod Staging Folder.

![grafik](https://user-images.githubusercontent.com/56258612/227086930-913cfa66-4360-411a-b5bc-352ae0bf0b80.png)

If you now instead, mods directly into the `A3_server` folder, espl with local mods that have a `@modname` like this, it creates a SymLink Folder with the same Name and overwrites your original, local mod folder, resulting in the data being nuked.


### Best Practise
#### **Arma Install Directory**
> `D:\A3\A3_Server\`

Here, Faster will keep the Arma3server.exe and all the files needed to run the basic arma3 Server, including Profiles etc.

#### **Mod Staging Directory**
> `D:\A3\A3_Mods\`

Here, Faster will store Mods which are managed by itself via the `Faster/Mods Tab`, added via `Steam Workshop ID` or `preset.html`.

#### **Local Mods**
> `D:\A3\A3_ModsLocal\`

This (optional Folder) should be place where you, as the server admin, can manage any local mods by yourself. You can add mods from this folder as `Local Mods` but those will not be updated by faster.


## 2. Here is another Thing you should not do
### Why

### Do this instead.


## 3. Here is another Thing you should not do
### Why

### Do this instead.
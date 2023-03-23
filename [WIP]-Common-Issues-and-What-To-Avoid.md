# Common Issues and How to Avoid them

## Do not put your Mod Staging Folder at the Root of your Arma3 Server Folder
This can cause Issues, especially with local mods being placed there.

### Why?
To Deploy a Server with Faster, it best prac
To Deploy Mods with Faster, it creates a SymLink Folder inside the Arma3Server Root Folder and links them to the associated mod folder in the Mod Staging Folder.


### Example

**Arma Install Directory** - Here
> `D:\Server_A3\Server\`

**Mod Staging Directory** - Here, **Faster** will store Mods which are managed by itself via the `Faster/Mods Tab`, added via Steam Workshop ID / `preset.html`
> `D:\Server_A3\ModStaging\`
Manually create a seperate Folder where you can manage your Local Mods
> `D:\Server_A3\ModStagingLocal\`
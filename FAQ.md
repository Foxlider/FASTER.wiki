```as of 1.7a H5```
1. [I clicked launch for the first time and nothing happens.](https://github.com/Foxlider/FASTER/wiki/FAQ#i-clicked-launch-for-the-first-time-and-nothing-happens)
2. [Do my mods go into the server only or server + client column?](https://github.com/Foxlider/FASTER/wiki/FAQ#should-i-tick-my-mods-in-the-server-only-server--client-or-headless-column)
3. [How do I become server admin?](https://github.com/Foxlider/FASTER/wiki/FAQ#how-do-i-become-server-admin)
4. [Mod download timeout?](https://github.com/Foxlider/FASTER/wiki/FAQ#my-mod-downloads-keep-timing-out)
5. [How do I backup FASTER?](https://github.com/Foxlider/FASTER/wiki/FAQ#how-do-i-backup-my-faster-data)
6. [I added my steam ID but I'm not admin!](https://github.com/Foxlider/FASTER/wiki/FAQ#i-addded-my-steam64id-to-the-admin-ids-but-im-not-admin)
7. [Signature Mismatch while joining server!](https://github.com/Foxlider/FASTER/wiki/FAQ#signature-mismatch-while-joining-server)
8. [Weird server name.](https://github.com/Foxlider/FASTER/wiki/FAQ#why-is-my-server-name-called-random-long-string)
9. [Show launch parameters.](https://github.com/Foxlider/FASTER/wiki/FAQ#show-launch-parameters)
10. [Can't edit mission parameters.](https://github.com/Foxlider/FASTER/wiki/FAQ#i-cant-edit-the-missions-parameters-in-the-role-selection-screen)
11. [Where are my server logs?](https://github.com/Foxlider/FASTER/wiki/FAQ#how-do-i-find-my-server-logs)
12. [Mod download incomplete/missing addons.](https://github.com/Foxlider/FASTER/wiki/FAQ#faster-says-my-mods-are-up-to-date-but-the-folder-is-emptyserver-complains-about-missing-addons)
12. [LAN server with multiple instances](https://github.com/Foxlider/FASTER/wiki/FAQ#why-is-my-lan-server-showing-me-two-or-more-instances)

### I clicked launch for the first time and nothing happens.
Go install DirectX and any other missing drivers. See Step by Step instructions for specifics.

### Should I tick my mods in the "Server Only", "Server + Client" or "Headless" column?
**Golden rule "Server + Client" column** unless you know. To be specific "Server + Client" is for `-mod=`, "Server Only " for the `servermod=` parameter.

### How do I become server admin?
Connect to server and type `#login adminpassword` in chat.
### My mod downloads keep timing out!
For known big ones you should click "update" on them indiviually. It times out roughly every 1GB of data so just keep clicking that update button.

### How do I backup my FASTER data?
It's stored in `C:\Users\USERNAME\AppData\Local\FoxliCorp`.

### I addded my steam64id to the admin IDs but I'm not admin!
You still need to type `#login` in chat.

### Signature Mismatch while joining server!
Either set "Verify Signatures" to `disabled` (can be found in the Server tab under "SERVER ADVANCED") or click `Copy Mod Keys` ion the Profile tab. Some mods provide correct incorrect and/or outdated `bikey` files or none at all. In that Case you can fix it with `Bisign2Bikey` yourself: https://github.com/wrdg/Bisign2Bikey

Keep in mind to copy the newly created bikey file to the servers `keys` folder or create a `keys` folder inside the mod. Then FASTERs `Copy Mod Keys` function works as well.

### Why is my folder name called `random long string`?
By design and can't be changed. Yes, really. This doesn't affect how the server is named as this is set in the server config.

Why tho? - Because Arma can have a severe hissy-fit if it encounteres 2 profiles with the exact same name. To avoid this, a really long and random string is being used every time a faster-serverProfile is created to identify it.

### Show launch parameters?
Once you click launch they will be copied to your clipboard. If you have HCs enabled it'll be their launch parameters so turn them off momentarily.

### I can't edit the missions parameters in the role selection screen!
Either untick the `AutoInit` checkbox in the "Missions" tab or restart the mission by tpying `#reassign` in chat.

### How do I find my server logs?
Rightclick on the profile name which is in the bottom center (not the list on the left). The latest .rpt file in there is your server log.
-> [more infos can be found here](https://github.com/Foxlider/FASTER/wiki/Server-RPT-%E2%80%90-What-and-Where)


### FASTER says my mods are up to date but the folder is empty/server complains about missing addons!
You will have to force download the mods again by clicking on each mods "Update" button **individually**.  
There's also [this way](https://github.com/Foxlider/FASTER/wiki/Force-Recheck-of-all-mods) but you might break your FASTER config... 

### Why is my LAN server showing me two or more instances?
When you see two instances and you are on the same network as your server then you see the LAN connection and the Internet connection to your server.

More can be visible depending if you have headless client/s active as well.







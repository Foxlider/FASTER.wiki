## What are Headless Clients?

Headless Clients are Arma's way to implement Multicore/Multi-Threading support on Dedicated Servers.

Using Headless Clients is the tool to offload AI Calculations, which could otherwise overload the dedicated server itself to another process, the "dedicated client" and therefore, use a seperate CPU Core instead.

Ideally runs on the same mashine as the server to avoid any latency.

![](https://cdn.discordapp.com/attachments/602087451279884298/1058834047318630451/mstsc_bDNnKNGCKI.png)

## Mission Requirement
The mission needs to have a Headless Client Module present. Without it, the client cannot connect and wont do anything.
Most missions like Antistasi, Hearts and Minds, will come with HC slots already built-in.

## How to set up Faster

### 1. ServerProfile->Profile->Mods

The HC needs to load the same mods like any player client would, but there are a few exceptions:

For example, User Interface Mods, Sound Mods, etc like JSRS or DUI/ShackTac Hud, can be neglected by the headless client - its not needed to calculate AI behavior.

Rule of thumb: whatever you can run as an optional mod can be ignored. If in doubt, just load it on the hc as well.

![](https://cdn.discordapp.com/attachments/602087451279884298/1058834096941445140/mstsc_PTOdSxaX4B.png)

### 2. ServerProfile-> Server-> Headless Clients

![grafik](https://github.com/Foxlider/FASTER/assets/56258612/9dec609c-a6e8-42e1-8e39-6b0097b91c58)


Turn them on, Headless IP should default to 127.0.0.1 if they run on the same mashine. (ideal case, avoid network delay!)
Select Number of HCs.
Save Profile, Run, Done.


## How to handle HCs in a Bat File
If you want to autostart/schedule the server start in any way, you can use the HC command line that will be put in your clip-board when you start the server via faster. See Example:

![](https://cdn.discordapp.com/attachments/602087451279884298/1058834284934352926/mstsc_HKFFV0kHA5.png)

[More Infos on how to auto start an server with a .bat file](https://github.com/Foxlider/FASTER/wiki/Autostart-the-server-via-.bat-file)


## Additional Resources


Detailed Guide on how to setup HCs for server admins and mission makers
[Dropbox](https://www.dropbox.com/s/1n5a8entg3hvj5z/A3_hc_tutorial.pdf?dl=0)

some more techinical server side details
[Bis Wiki](https://community.bistudio.com/wiki/Arma_3:_Headless_Client)
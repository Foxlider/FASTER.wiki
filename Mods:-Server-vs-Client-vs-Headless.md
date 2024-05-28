
# Mods: When to load a Mod as `Server`, `Client` or `Headless`

![grafik](https://github.com/Foxlider/FASTER/assets/56258612/766822d9-a48e-4893-9ee0-db2c48790b4d)


After you deployed the mods you have to select which mods are to be loaded for the server profile.
Here you have to decide if you want load the mods as `SERVER`, `CLIENT` or `Headless`, but what does this actually mean?

## The short answer is:

In 95% of cases, you only need to select the desired mods in the `CLIENT` collumn which stands for "load the mod on both, the Server and clients".
If you plan to use a headless client, you can simply copy the mods from client to headless.

![grafik](https://github.com/Foxlider/FASTER/assets/56258612/c315fc43-9d6c-4fd3-8f00-d6d6cdc750e1)

## The Long Answer: It Depends...

### Client

This is the most common, default case. 

When a mod is selected in the `Client` column, it means it will be loaded on **both, the server and the clients**.

For example, if you want to load a mission that uses certain units, vehicles etc, you need to have those assets available on the server and on the client. Same goes for mods like ACE, TFAR and most other mods.

If Key Verification is enabled, these mods will be required to load via the launcher.
(as long they have a biskey file and you didn't forget to copy the keys).

### Server

When a mod is selected in the `Server` column, it will be loaded **only on the server**.

Examples usually are mods that are focused heavily on scripts that only run on the server, but will never be executed on the client.

Examples for these are: Simple Craters, Advanced Towing, Advanced Sling Loading, or other mods that might affect AI behavior.

The simple rule of thumb here: 
Unless you really know what you're doing, for example due to the mod description or other indicators, you will not need to load a mod as a "Server Only" Mod.


### Headless

Headless Clients are the arma-way of multi-threading for servers.
A headless client will offload AI Calculations like Line of Sight, path finding etc. off to another process, allowing it to be calculated on another cpu core, to do that, it needs access to all the regular mods like the client and server does.

There are a few mods that can be omitted, like HUD- or sound- mods. 
Examples here are: ShackTac Hud, DUI, JSRS, ...



## Optional Mods
introduced in `1.9.5.1`

Useful for any mod that can be client-side, adding it to the keys on the server for clients to use if wanted rather then forced

## Key Verification
FASTER is only dealing with the key verification that is in Arma. ACE whitelist is a different systems and requires you to put your `Optional Mods` in the `PBO whitelist` still.
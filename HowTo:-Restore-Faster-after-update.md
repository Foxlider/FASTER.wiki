# How to restore Faster settings and Profiles after updating left your faster seemingly wiped

Faster stores the Data in your window users localAppData

`C:\Users\{USER}\AppData\Local\FoxliCorp\FASTER_StrongName_{longrandomstring}`


![grafik](https://github.com/Foxlider/FASTER/assets/56258612/8bdeb0ca-5303-4922-beb1-36c528b5b463)


Here, you try to restore the old settings from the previous version by coping the folders content into the folder of the new/current version.

⚠️⚠️⚠️⚠️ 
> NOTE: This MUST be done with Faster CLOSED or the config will not 'take' and will simply be overwritten with data from the open instance of Faster.

⚠️⚠️⚠️⚠️

![grafik](https://github.com/Foxlider/FASTER/assets/56258612/75f8420d-3cec-446a-b470-637b69ef814b)

The file specifically needed is the `config.user` file.

The `Sentries` contains steam auth tokens and stuff like this, which you should not need to copy.

![grafik](https://github.com/Foxlider/FASTER/assets/56258612/3b191b5e-3fa6-4aa2-b46e-86294d03cc63)

If this doesnt work, your profile might be corrupted. Press F.

*the end*


# IF YOUR FASTER KEEPS RESETTING AFTER EACH START:

backup your settings you wanna keep from the previous version - try re-installing faster.
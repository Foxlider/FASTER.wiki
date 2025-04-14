## Do you wish to use Faster on your gaming PC to run a dedicated server and have steam manage your mods?

This is the wiki page for you!

### But first, a few notes and caveats:

> [!CAUTION]
> While possible, Faster is not made for this usecase! Mistakes can cause a variety of wild issues, including the loss of your mod folder and worse!

> [!IMPORTANT]
> Most people active in the Faster Community do not use faster that way and there cannot recommend using faster this way and that’s why there is a lack in documentation.

> - faster creates symlinks from the faster selected modstage folder to the arma3(server).exe folder
> - Steam does it somewhat similar, but not exactly.

> - its recommended to least work with a separate install of the arma3server files through faster.
>  - faster does handle some things different then Steam/Arma3 itself does. (serverprofile paths and whatnot).
>    - 1. Install arma server through faster  to seperate location, like `D:\serverArma`
>    - 2. identify the steam workshop folder for the arma mods and define that as your local mods within faster.

Keeping these points in mind, here are the basic steps to achieve said goal - **at your own risk**.


## How to add Steam Workshop Mods as Local Mods to Faster

### 1. Under MAIN (top left) > select Mods
![image](https://github.com/user-attachments/assets/29d70bd1-d57d-44e4-9e7f-fb98118ef15f)

### 2. In the mod window > select Add Local Mod
![image](https://github.com/user-attachments/assets/fa8c0f70-c6cd-4e90-8fcb-d2e260561eb3)

### 3. In the browser window that opens > navigate to your Steam ARMA3 installation folder
![image](https://github.com/user-attachments/assets/9d5b7936-fa92-4c7f-bab0-63dda4706f2f)

> [!NOTE]
> When using a custom directory for arma mods (defined through the arma 3 launcher) you have to take that directory and potentially skip step 3 and 4.

### 4. Once there > add \!Workshop to the location in the address bar and press enter
![image](https://github.com/user-attachments/assets/a4127a57-469d-415e-8c9c-a4bb8d1ce825)

### 5. You should now be looking at a folder full of linked folders with mod names
![image](https://github.com/user-attachments/assets/c65fc33e-62a7-4213-930a-dbb7509cdc52)

### 6. In the bottom right > click Select folder
![image](https://github.com/user-attachments/assets/3e99d24d-8da7-4fd3-9bf0-200dfb73cf04)

### 7. FASTER should now take a few moments to import all Steam workshop mods as local mods
![image](https://github.com/user-attachments/assets/7d729481-4991-4640-9f1c-e95540a1e95a)
> [!NOTE]
> Faster creates a custom ID for Local Mods to replace the Steam Workshop ID.

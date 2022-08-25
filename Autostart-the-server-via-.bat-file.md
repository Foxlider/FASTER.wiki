## How to setup a bat file to schedule the start of the server




### 1. How to get the commandline
Faster will provide you the command lines needed tostart the server in two ways:





1. In the Faster Program, in your server profile in the Profile Tab, you can find the commandline in the bottom.
![grafik](https://user-images.githubusercontent.com/56258612/186762325-815907ca-4968-4ff8-b539-5ce16154bf01.png)



2. Everytime you Start the server from the same page, the most recent Command line will be put in your clipboard.
Meaning, when you start the server with headless clients, the commandline for said HC will be provided to you this way.
![grafik](https://user-images.githubusercontent.com/56258612/186762563-087fd7be-f28f-4ec1-ab0c-61c80c40df86.png)






### 2. Create the .bat file

The bat file should look like this
```
@echo off 
start PATHTOSERVER.EXE INSERTCOMMANDLINE HERE
```

Example
```bat
@echo off

start D:\A3\A3_Server\arma3serverprofiling_x64.exe -port=2402 "-config=D:\A3\A3_Server\Servers\_a8b840e3c50a4aa886a92f1a5461b82c\server_config.cfg" "-cfg=D:\A3\A3_Server\Servers\_a8b840e3c50a4aa886a92f1a5461b82c\server_basic.cfg" "-profiles=D:\A3\A3_Server\Servers\_a8b840e3c50a4aa886a92f1a5461b82c" -name=_a8b840e3c50a4aa886a92f1a5461b82c "-mod=@MODSMODSMODS;" -enableHT -netlog

:: start D:\A3\A3_Server\arma3serverprofiling_x64.exe -client -connect=127.0.0.1 -password=SERVERPASSWORD "-profiles=D:\A3\A3_Server\Servers\_a8b840e3c50a4aa886a92f1a5461b82c_hc1" -nosound -port=2402 "-mod=@MODSMODSMODS;" -enableHT

```
`::` is to make a comment - in the example, I initially used hc here but decided against using them temporarily.

### 3. How to schedule execution of this .bat file

The easiest way is to put prevoius made .bat file in your autostart / autorun folder that gets executed everytime, your windows maschine is booting.

You'll be able to find the folder here:

`C:\Users\USERNAME\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

Alternative you can use the Windows Task Scheduler to start the .bat at given conditions.
The Windows Task Scheduler also allows you to restart the box on a given time if need be.
# Table of Contents
- [Getting Started](#getting-started)
- [Disclaimer](#disclaimer)
- [Safety Measures](#safety-measures)
- [Running the game without EAAC](#running-the-game-without-eaac)
- [Installing FIFA 23 Live Editor](#installing-fifa-23-live-editor)
- [Launching FIFA 23 Live Editor](#launching-fifa-23-live-editor)

# Getting Started
This is a brief walk-through tutorial that illustrates how to run and use FIFA 23 Live Editor. 

[Video](https://youtu.be/GuJR8lP1UcM) that you can follow if you need to

In case of any problems check [Troubleshooting](https://github.com/xAranaktu/FIFA-23-Live-Editor/wiki/Troubleshooting)

# Disclaimer
This year the game is protected with brand new EA Anticheat. Using the tool may flag your account and EA may ban it later on.
You are using the tool at your own risk.

# Safety Measures

- Turn off game updates, so if EA will update the game you still will be able to use the tool.
- Go offline mode on Origin, or turn off your internet if you can

# Running the game without EAAC
First things first, to run the game without EA Anticheat you need to turn it off (it's that simple!)

1. Go to your game install dir -> `__Installer`
2. Open `installerdata.xml` with notepad
3. Edit line `89` (for trial it's line `61`), change:
```
<filePath>[HKEY_LOCAL_MACHINE\SOFTWARE\EA Sports\FIFA 23\Install Dir]EAAntiCheat.GameServiceLauncher.exe</filePath>
```
To:
```
<filePath>[HKEY_LOCAL_MACHINE\SOFTWARE\EA Sports\FIFA 23\Install Dir]FIFA23.exe</filePath>
``` 
4. Save the file
5. If you are using EA App - Clear Cache

![](https://i.imgur.com/lXnfemG.png)

# Installing FIFA 23 Live Editor
To "install" FIFA 23 Live Editor you need to download [latest version of it](https://www.patreon.com/xAranaktu/posts?filters%5Btag%5D=Live%20Editor%2023)
Simply click on the link to .zip at the bottom of the post

![](https://i.imgur.com/GkMlT7b.png)

__IF YOU RUN IT WITHOUT UNZIPPING IT WILL NOT WORK__

Make sure your antivirus isn't blocking the Live Editor.

Then uznip the file using [Winrar](https://www.rarlab.com/download.htm) or [7zip](https://www.7-zip.org/) or anything other you have on your PC.
After unziping/installing your folder with the tool should look like this:

![](https://i.imgur.com/DSj0UYv.png)

# Launching FIFA 23 Live Editor
1. Run `Launcher.exe`
2. Make sure `Auto Inject` is checked
3. Press `Run Game` or manually run game from Origin/EA App
4. After the game initialise it will try to connect to EA servers. You need to cancel the connection as the game never will be able to reach the servers with the Live Editor.

![](https://i.imgur.com/vVMi9ye.png)

5. The Live Editor menu should appear withing a few seconds after you enter main menu. (Press F9 to hide it, or go to View -> Hide Live Editor)

![](https://i.imgur.com/dNvLNyP.png)

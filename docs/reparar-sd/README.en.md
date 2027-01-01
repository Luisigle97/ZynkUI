# How to use ZynkUI Reparar SD

**[Download for Windows](https://github.com/Luisigle97/ZynkUI/releases/latest/download/ZynkUI_Reparar_SD.exe)** · [By hand](#by-hand-without-the-program) · [Español](README.md) · [Back to ZynkUI](../../README.en.md)

A Windows 10 and 11 program for the SD card of the console. There is nothing to install: it is a single .exe file. Tested by the creator of ZynkUI with their own SD card: it works well. Before it changes anything it keeps a copy of those files, so you can go back.

You need a 3DS or 2DS that already has custom firmware (Luma3DS).

<img src="estado-en.png" alt="Status page of the program" width="700">

## Open it

1. Turn the console off, take the SD card out and put it in the PC.
2. Open the .exe from the PC, not from the SD card itself.
3. If “Windows protected your PC” appears, press “More info” and “Run anyway”. It appears because the program is not signed.
4. If your card is not shown at the top, press “Find cards”.

## Install or update ZynkUI

1. Go to “Versions” and press “Install” on the one marked “Latest”.
2. Wait for the message “The SD card is ready”.
3. Press “Eject”, put the SD card in the console and turn it on.
4. The first time, ZynkUI also installs ZynkUI Manager and the console restarts by itself. Do not turn it off.

If Luma3DS is missing or old, the program adds the official 13.5. The console may then show its settings screen the first time: tick “Enable game patching” with A and press START.

On an SD card that the console has not used yet to install applications, ZynkUI Manager cannot be left ready. ZynkUI works all the same. If you want it, install cias/ZynkUI_Manager.cia with FBI.

## Go back to an earlier version

In “Versions”, press “Go back to this” on the one you want. Your folders, account and settings stay.

## What is copied before a change

You do not need to copy the whole SD card. Before each change, the program keeps the files it is going to touch, and only those. They stay on the card, in `3ds/ZynkUI_copias`, in a folder with the date and time. They usually take about 16 MB. If they do not fit on the card, they stay on the PC. ZynkUI Manager does the same since 5.9.2.

To go back, open “Copies” and press “Undo”. Start with the most recent one.

Your games, your saves and the `Nintendo 3DS` folder are not touched. If you also want your own copy on the PC, this is enough (it is normal if something on the list is missing):

- `boot.firm` and `boot.3dsx`
- `luma/config.ini` and the `luma/titles` folder
- the `3ds/ZynkUI` folder
- `cias/ZynkUI_Manager.cia`

Do not share the `3ds/ZynkUI` folder: your Plaza account is inside.

If Windows says the card has errors, copy your saves too before you use “Look for errors”, because that repair can remove damaged files.

## By hand, without the program

You need Luma3DS 13.5 and FBI on the console.

**Install or update**

1. Make the copy of the list above.
2. Download `ZynkUI_Manager.cia` from the [latest version](https://github.com/Luisigle97/ZynkUI/releases/latest).
3. Put it in the `cias` folder of the SD card. If there is none, create it.
4. Eject the card, put it in the console and turn it on.
5. Open FBI, go to SD > cias, choose the file and press “Install CIA”.
6. Open ZynkUI Manager and choose «Instalar el menu HOME» (install) or «Actualizar el menu HOME» (update).
7. Press R to restart.

If Nintendo's menu still opens, turn the console on holding SELECT, tick “Enable game patching” with A and press START.

**Go back to an earlier version**

Do the same with the `ZynkUI_Manager.cia` of the [version you want](https://github.com/Luisigle97/ZynkUI/releases). In ZynkUI Manager the option may be called «Volver a la version de este Manager».

**Go back to Nintendo's menu**

- From the console: turn it on holding L + R + START, or choose «Volver al menu de Nintendo» in ZynkUI Manager.
- From the PC, if it stays on the logo: go to `luma/titles` and find the folders that have `zynkui.txt` inside. In each one, rename `code.bin` to `code.bin.off` and `exheader.bin` to `exheader.bin.off`. Always rename both: with only one, the console may not start. To use ZynkUI again, remove `.off` from both.

**Undo a change by hand**

1. In `3ds/ZynkUI_copias`, open the most recent folder and then `copia.txt`. If a line starts with M, do not go on by hand: use the program.
2. Delete from the card the files of the lines that start with N. They did not exist before.
3. Copy everything inside the `sd` folder to the root of the card and accept to replace. Always copy all of it, never a single file.
4. To go further back, repeat with the folder before it, in order.

## What each page does

- **Status:** checks the card, Luma3DS and ZynkUI. “Repair all” fixes what can be fixed automatically.
- **Versions:** installs the latest version, goes back to an earlier one or uses a ZynkUI_Manager.cia you already have.
- **Menu at power on:** chooses whether the console opens ZynkUI or Nintendo's menu, without deleting anything.
- **Copies:** before each change, only the files that will change are kept, in 3ds/ZynkUI_copias on the card. “Undo” puts them back. It also works for changes made by ZynkUI Manager since 5.9.2.
- **Tools, Look for errors:** uses the Windows checker to fix the card. It asks for administrator permission.
- **Tools, Clear the cache:** helps when icons are missing or the list of games is wrong.
- **Tools, Save a report:** makes a text to ask for help on Discord. It has no accounts or keys, but it does have the codes of the games you opened.

## Remove ZynkUI

In “Status” or “Menu at power on”, press “Remove ZynkUI”. Nintendo's menu comes back. Your games, saves and photos are not touched, and your Plaza account and the save copies made by ZynkUI stay. Delete the ZynkUI Manager icon on the console: System Settings > Data Management > Nintendo 3DS > Software.

## If something fails

- **The card cannot be written to:** slide the LOCK tab of the adapter up.
- **The card is exFAT:** the console only reads FAT32. Copy everything to the PC and format it as FAT32.
- **Windows did not let a file change:** it may be the antivirus or the folder protection. Allow the program and try again.
- **It still fails:** save a report in Tools and send it in the support channel on Discord.

# How to use ZynkUI Reparar SD

**[Download for Windows](https://github.com/Luisigle97/ZynkUI/releases/latest/download/ZynkUI_Reparar_SD.exe)** · [Español](README.md) · [Back to ZynkUI](../../README.en.md)

A Windows 10 and 11 program for the SD card of the console. There is nothing to install: it is a single .exe file.

> ✅ **Tested on a real console.** Luisigle97, the author of ZynkUI, used it with their own SD card and all went well. Every card is different, so copy what matters to the PC first.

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

<div align="center">

<a href="https://zynkui.online/en/"><img src="docs/readme/cover-en.webp" alt="ZynkUI: your 3DS, with a new look. Free HOME menu for Nintendo 3DS and 2DS" width="100%"></a>

<br>

<a href="https://github.com/Luisigle97/ZynkUI/releases/latest/download/ZynkUI_Manager.cia"><img src="docs/readme/b-download.png" alt="Download ZynkUI" height="44"></a>
<a href="https://zynkui.online/discord"><img src="docs/readme/b-discord.png" alt="Join the Discord" height="44"></a>
<a href="https://zynkui.online/en/"><img src="docs/readme/b-web.png" alt="Website" height="44"></a>
<a href="README.md"><img src="docs/readme/b-espanol.png" alt="Leer esta página en español" height="44"></a>

<a href="https://github.com/Luisigle97/ZynkUI/releases/latest"><img src="https://img.shields.io/github/v/release/Luisigle97/ZynkUI?label=version&color=39bf73" alt="Latest version"></a>
<a href="https://github.com/Luisigle97/ZynkUI/releases"><img src="https://img.shields.io/github/downloads/Luisigle97/ZynkUI/total?label=downloads&color=22b6e6" alt="Downloads"></a>
<img src="https://img.shields.io/badge/Luma3DS-13.5-f26a4c" alt="Needs Luma3DS 13.5">

**[Install](#install) · [What's new](#new-in-592) · [Features](#what-you-can-do) · [Discord](#community) · [Español](README.md)**

</div>

ZynkUI replaces your console's HOME menu. Press **HOME** to pause a 3DS game, chat or browse homebrew, and go back to your game right where you left it.

## What you can do

<table>
<tr>
<td width="50%" valign="top"><img src="docs/readme/carpetas.webp" alt="Folders showing their games on the cover"><br><b>📁 Organize your games</b><br>Folders with colors, plus each game's logo, background and sound.</td>
<td width="50%" valign="top"><img src="docs/readme/chat.webp" alt="A chat room with reactions"><br><b>💬 Chat</b><br>GIFs, drawings, reactions, replies and private messages.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/readme/salas.webp" alt="Rooms with the flag of their language"><br><b>🌎 Find your room</b><br>In Spanish, English and Portuguese, each with its flag.</td>
<td width="50%" valign="top"><img src="docs/readme/tienda.webp" alt="The homebrew store"><br><b>🛍️ Download homebrew</b><br>Keep using the menu while it installs.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/readme/drive.webp" alt="Google Drive backup"><br><b>☁️ Back up your saves</b><br>Copies in your own Google Drive, photos and videos too. <a href="https://zynkui.online/drive-setup.html">Guide (Spanish)</a></td>
<td width="50%" valign="top"><img src="docs/readme/galeria.webp" alt="Photo gallery"><br><b>📷 Camera and gallery</b><br>Filters, zoom, timer, videos and a QR reader.</td>
</tr>
</table>

<details>
<summary><b>See more screens</b></summary>
<br>

<table>
<tr>
<td align="center"><img src="docs/pantallas/pausa.webp" alt="Paused game" width="260"><br><b>Paused game</b></td>
<td align="center"><img src="docs/pantallas/wifi.webp" alt="Wi-Fi screen" width="260"><br><b>Wi-Fi</b></td>
<td align="center"><img src="docs/pantallas/ficha.webp" alt="Game page" width="260"><br><b>Game page</b></td>
</tr>
<tr>
<td align="center"><img src="docs/pantallas/plaza.webp" alt="The Plaza" width="260"><br><b>Plaza</b></td>
<td align="center"><img src="docs/pantallas/tarjetas.webp" alt="Friends and their cards" width="260"><br><b>Cards and status</b></td>
<td align="center"><img src="docs/pantallas/sd.webp" alt="SD card files" width="260"><br><b>SD card files</b></td>
</tr>
</table>

</details>

## Install

<table>
<tr>
<td width="200" align="center"><img src="docs/qr-zynkui-manager.png" alt="Installer QR code" width="180"><br><sub>Scan it with <b>FBI</b>,<br>not with your phone</sub></td>
<td>

1. In FBI, open **Remote Install**, then **Scan QR Code**. Scan the code and press **A** to install.
2. Open **ZynkUI Manager** and choose **Instalar el menú HOME** (install the HOME menu).
3. Press **R** to restart.

Can't scan it? Copy [`ZynkUI_Manager.cia`](https://github.com/Luisigle97/ZynkUI/releases/latest/download/ZynkUI_Manager.cia) to the `cias` folder on your SD card and install it with FBI.

</td>
</tr>
</table>

| | |
|---|---|
| **Consoles** | Every 3DS and 2DS, Old and New |
| **You need** | Luma3DS 13.5 and FBI |
| **Where it lives** | On the SD card. It doesn't modify the internal memory |
| **Back to Nintendo's menu** | From ZynkUI Manager, or hold **L + R + START** while turning on the console |
| **Manager language** | ZynkUI Manager is in Spanish. This page gives its options as they appear on screen |

> [!NOTE]
> DS and GBA games can't be paused: the console restarts to open them. On Old 3DS and 2DS, ZynkUI was tested in an emulator, not yet on a real console.

## Repair the SD card from your PC

**ZynkUI Reparar SD** is a program for Windows 10 and 11. It installs or updates ZynkUI, repairs it if the console is stuck on the logo, and goes back to an earlier version. The author tested it with their own SD card and all went well.

1. Turn the console off and put the SD card in the PC.
2. Download [`ZynkUI_Reparar_SD.exe`](https://github.com/Luisigle97/ZynkUI/releases/latest/download/ZynkUI_Reparar_SD.exe) and open it from the PC. Windows may show a warning because it is not signed: press **More info** and **Run anyway**.
3. In **Status**, press **Repair all**. To install or change version, go to **Versions**.
4. Press **Eject** and put the SD card back in the console.

You don't need to copy the whole card: before each change, the program saves only the files it will touch in `3ds/ZynkUI_copias`. To go back, open **Copies** and press **Undo**.

**[Read the full tutorial](docs/reparar-sd/README.en.md)** · **[Do it by hand, without the program](docs/reparar-sd/README.en.md#by-hand-without-the-program)**

## New in 5.9.4

- 🖼️ **Covers and screens**: no more coloured dots or black screens after closing and opening the lid.
- 🎮 **New games** installed with FBI or another app show up when you return to ZynkUI, no restart needed.
- 🛡️ **Safer updates**: a cut update leaves no mixed files. If ZynkUI fails to start three times in a row, Nintendo's menu comes back by itself so you can repair it from ZynkUI Manager.
- 🔧 **Luma3DS out of date notice**: it asks before updating and keeps a copy.
- 👥 **Pretendo friends** (being tested): in the Plaza, Friends tab, press SELECT.
- 📁 **Folders with their own background**, and drag icons to the edge to change page.
- 💬 **Chat**: earlier messages, apps you can download and easier reading.

<details>
<summary><b>Also in 5.9.2</b></summary>

- 📶 **Wi-Fi at power on**: it asks for the connection while the logo plays and tries again right away.
- 🔄 **A safer updater**: it tries again by itself, goes on from where it stopped and has a second server. If it fails in your older version, install the latest with the QR code above.
- 💾 **Copies on the SD card**: before each change, the Manager saves only what it will change in `3ds/ZynkUI_copias`. [ZynkUI Reparar SD](https://zynkui.online/en/#reparar) restores them.
- 🛡️ **Uninstalling keeps** your Plaza account and your save copies.
- 📢 **News room** in the Plaza, and a background for each room.

</details>

<details>
<summary><b>Also in 5.9.0</b></summary>

- 🌎 **Flags on the chat rooms**, one for each language.
- 🔑 **SteamGridDB key**: add, change or delete it from Settings. [Guide](https://zynkui.online/en/steamgriddb.html).
- 📖 **Tutorial** that always opens the first time.

</details>

<details>
<summary><b>Also in 5.8.9</b></summary>

- Faster startup, and less waiting to open DS games.
- Rooms by language, GIFs (Powered by KLIPY), reactions, replies, read receipts and typing indicators.
- Photo and video backup to Google Drive that resumes if the connection drops.
- DS, DSiWare and TWiLight Menu++ appear in the menu.
- Wi-Fi shows when it is off and lets you turn it on.
- A notice at startup when there is a new version.

</details>

Every version is in [Releases](https://github.com/Luisigle97/ZynkUI/releases).

## Community

<a href="https://zynkui.online/discord"><img src="docs/readme/discord-en.webp" alt="Join the ZynkUI Discord" width="100%"></a>

On [Discord](https://zynkui.online/discord) you'll find downloads, the tutorial in Spanish and English, betas and support. You can also [report a bug here](https://github.com/Luisigle97/ZynkUI/issues/new/choose).

> Download ZynkUI only from **zynkui.online** or this page. Every version publishes its SHA-256 hash so you can check the file.

## Credits

ZynkUI is created, designed and maintained by **[Luisigle97](https://github.com/Luisigle97)**. Thanks to everyone who makes 3DS homebrew possible:

<details>
<summary><b>See all credits</b></summary>
<br>

- **[Luma3DS](https://github.com/LumaTeam/Luma3DS)** (LumaTeam) and **[Luma3DS-Spanish](https://github.com/LopezTutoriales/Luma3DS-Spanish)** (Spanish translation by LopezTutoriales). The code of our changes is in [`luma3ds-patch`](luma3ds-patch), under GPLv3.
- **[devkitPro](https://devkitpro.org)**: devkitARM, libctru, citro2d and citro3d.
- **[Universal-Updater and Universal-DB](https://db.universal-team.net/)** (Universal-Team), store catalog.
- **[SteamGridDB](https://www.steamgriddb.com/)** and **[Libretro Thumbnails](https://thumbnails.libretro.com/)**, covers, logos and backgrounds.
- **[ThemePlaza](https://themeplaza.art/)** and the authors of each badge.
- **[Pretendo Network](https://pretendo.network/)**.
- **[3DSident](https://github.com/joel16/3DSident)** (Joel16) and **[CyberCamera](https://github.com/Taifuoguru/CyberCamera)** (Taifuoguru), reference for the console information and the camera.
- **[Checkpoint](https://github.com/BernardoGiordano/Checkpoint)** (Bernardo Giordano, FlagBrew) and **[JKSM](https://github.com/J-D-K/JKSM)** (J-D-K), compatible save folders.
- **[3dsdb](https://github.com/hax0kartik/3dsdb)** (hax0kartik).
- **[quirc](https://github.com/dlbeer/quirc)** (Daniel Beer), **[stb_image](https://github.com/nothings/stb)** (Sean Barrett), **[curl](https://curl.se/)**, **[Mbed TLS](https://github.com/Mbed-TLS/mbedtls)** and **[zlib](https://zlib.net/)**.
- **[KLIPY](https://klipy.com/)**, chat GIFs.
- **[country-flag-icons](https://github.com/catamphetamine/country-flag-icons)** and **[i18n-iso-countries](https://github.com/michaelwittig/node-i18n-iso-countries)** (MIT), flags and country names.
- **[Twemoji](https://github.com/jdecked/twemoji)** (emoji graphics, CC-BY 4.0).
- **[Mozilla root certificates](https://curl.se/docs/caextract.html)** (MPL 2.0), for secure connections.
- **[OoT3D_Randomizer](https://github.com/gamestabled/OoT3D_Randomizer)**, public research used as reference for the achievements, and the **[Inter](https://github.com/rsms/inter)** font (SIL OFL 1.1).
- **[makerom](https://github.com/3DSGuy/Project_CTR)** (3DSGuy) and **bannertool** (Steveice10).

</details>

## Legal

Unofficial project, not affiliated with Nintendo. Nintendo, Nintendo 3DS, Nintendo 2DS and the names of the games are trademarks of their owners.

- **No piracy.** ZynkUI does not include or offer games, keys or Nintendo firmware. Use only copies of games that you own.
- **Game images.** The ones in the screenshots belong to their owners and only show how the menu works.
- **At your own risk.** ZynkUI is provided as is, without warranty. Modifying the console may void its warranty or break Nintendo's terms.
- **Rights holders.** To ask for something to be removed, write to contacto@zynkui.online.

[Authorship and terms](NOTICE.md) (in Spanish) · [Licenses of other projects](LICENCIAS.md) · [Legal notice](https://zynkui.online/en/legal.html)

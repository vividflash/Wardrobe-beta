# Wardrobe (beta)

Outfit switching for PRISM models in VTube Studio (Steam version).

This repository only hosts the beta downloads. **Download the newest build from [Releases](https://github.com/vividflash/Wardrobe-beta/releases).**

> **Always start VTube Studio from Wardrobe.** Close VTube Studio, open Wardrobe and click **Connect VTube Studio**. Wardrobe then adds its swap hotkeys to your models and starts VTube Studio for you. Only then do pinned items load already locked in place, which makes swaps about twice as fast, and newly added swap hotkeys work right away. See [Setup](#setup).

## What it does

- **Fast swaps:** other outfit switchers take 6 to 10 seconds per swap. Wardrobe needs about half that, and about a quarter or less when VTube Studio is started from Wardrobe (pinned items then load already locked in place).
- **Outfit tabs** for Body, Accessories, Tails, Wings and your other assets: click a card to put it on, with filters, favorites, sorting and Recently Used.
- **Presets:** save the current outfit and apply it with one click, from the tray menu, or with Ctrl+1 to Ctrl+9. Undo steps back through earlier outfits, and Random Outfit picks one for you.
- **Remembers your outfit:** the last outfit goes back on when the head loads again, and VTube Studio can start with it already on.
- **Head switching** that keeps your outfit and, if you want, the model's position.
- **Hotkeys:** toggle and favorite the expressions of the head and worn items, and add missing expression hotkeys.
- **Customization Editor** with a live preview: create new expressions, edit existing ones, and in **Model Defaults** set the colours and parameters an item or a whole category starts with.
- **Card icons:** Render All Icons draws a picture for every card that has none; run it once after setup.
- **API access** (optional, Settings, Advanced): lets other programs and buttons swap items, apply presets, undo, lock and unlock, and show what is worn. Every URL and how to set it up: [PUBLIC_API.md](PUBLIC_API.md) (also in the zip).
- **Edit Placement:** place any item (Live2D, picture, GIF or animation) on the head by hand with snapping guides, zoom and rotation; layers and saved spots reach VTube Studio.
- **Lock In Place and Unlock Items:** lock items where they are, or make them movable again, also with VTube Studio closed.
- **Rename File, Copy File Name and Show File in Explorer** for items: Rename changes the item's file and every place that uses it, with a backup.
- **Preview** of the head with the whole outfit, also while VTube Studio is closed.
- **Works offline:** with VTube Studio closed you can still prepare the outfit for the next start and edit rules, defaults and expressions.
- **Backups:** every VTube Studio file is backed up before Wardrobe writes it, and the Backups page restores them.
- Five themes (Dark Rose, Light Rose, Midnight, Arctic Fox, Gothic), tray mode and keyboard shortcuts.

## Which download?

- **`Wardrobe-beta-...-standalone.zip`**: runs as it is, nothing else to install. Pick this one if you are unsure.
- **`Wardrobe-beta-...-needs-dotnet10.zip`**: smaller download, but you must first install the ".NET Desktop Runtime 10" (x64) from Microsoft: https://dotnet.microsoft.com/download/dotnet/10.0

## Setup

1. Unzip the folder anywhere (for example your Desktop) and run `Wardrobe.exe`. Keep all files of the zip together in one folder.
2. Windows may show a blue "Windows protected your PC" box because the exe is not signed. Click "More info", then "Run anyway".
3. Close VTube Studio if it is open, then click **Connect VTube Studio** in Wardrobe. Wardrobe finds VTube Studio through Steam by itself, adds its swap hotkeys to your models and then starts it. **Start VTube Studio this way from now on**: if VTube Studio was already open when Wardrobe added the hotkeys, the fast swaps only work after VTube Studio has been restarted once.
4. In VTube Studio, make sure the plugin API is on (Settings, "Start API"; the default port is 8001). If you had to turn it on, click Connect VTube Studio again.
5. The first time Wardrobe connects, VTube Studio asks whether to allow the plugin. Click Allow.
6. Click **Render All Icons** once (in the outfit tab toolbar) so every card gets a picture.

## Your data

Wardrobe stores its settings, Loading Settings, presets and backups in `%APPDATA%\Wardrobe`. Before changing a VTube Studio file, Wardrobe saves a copy to the backups folder there.

To remove Wardrobe, delete its folder and `%APPDATA%\Wardrobe`.

## Reporting problems

Please post in #bug-reports on the [Wardrobe Discord](https://discord.gg/nujf4yk33b) (or open an issue here), with what you did, what you expected, and what happened instead. Screenshots help. If you can, attach the newest file from `%APPDATA%\Wardrobe\logs`.

## Terms

Free to use, not to re-upload or modify. See [TERMS.txt](TERMS.txt). Open-source parts Wardrobe uses are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

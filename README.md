# Wardrobe (beta)

Outfit switching for PRISM models in VTube Studio (Steam version).

This repository only hosts the beta downloads. **Download the newest build from [Releases](https://github.com/vividflash/Wardrobe-beta/releases).**

> **Always start VTube Studio from Wardrobe.** Close VTube Studio, open Wardrobe and click **Connect VTube Studio**. Wardrobe then adds its swap hotkeys to your models and starts VTube Studio for you. Only then do pinned items load already locked in place, which makes swaps about twice as fast, and newly added swap hotkeys work right away. See [Setup](#setup).

## What it does

- **Fast swaps:** the default outfit switcher takes 6 to 10 seconds per swap. Wardrobe needs about half that, and about a quarter or less when VTube Studio is started from Wardrobe (pinned items then load already locked in place).
- **Outfit tabs** for Body, Accessories, Tails, Wings and your other assets: click a card to put it on, with filters, favorites, sorting and Recently Used.
- **Presets:** save the current outfit with the expressions that are on and apply it with one click, from the tray menu, or with Ctrl+1 to Ctrl+9. Undo steps back through earlier outfits, and Random Outfit picks one for you.
- **Remembers your outfit:** the last outfit goes back on when the head loads again, and VTube Studio can start with it already on.
- **All Models page:** mark each model as Head, Custom Model (for example head and outfit in one), Part Model (tails, wings) or Static Model (nothing to customize), so Wardrobe knows what can wear outfits and what you can customize.
- **Loading Settings** per item: tab, pin, layer order, Allow Multiple, Behind Body and more, plus extra copies of the same item.
- **GIFs and frame animations** animate in VTube Studio instead of showing as a still picture, and common items come with preset positions and layers.
- **Retextures on one card:** items and whole models that differ only in their textures share one card. Pick the texture with a small button; all of them use the same saved placement and Loading Settings.
- **Mix and Match:** make a copy of an outfit with only the parts you pick, for example a skirt or a second hair style, and wear it next to another outfit.
- **Mix Builder:** take single parts out of a PRISM outfit, like only the skirt, and wear them as an item of their own.
- **VTuber Builder:** put clothes from the PRISM outfits Original, Xmas, Miko, Sports, Techwear, Valentine, Elf, Idol, Punk, Witch, WuXia and Pajama together, add tails, wings, a halo, accessories like hats and glasses and things to hold, choose which part lies over which, and make one complete model with your PRISM head. Several skirts, tops or coats fit into one model, with hotkeys to switch.
- **Slim Copy:** makes a lighter copy of a head or outfit without the parts you never see. The original stays as it is.
- **Item Resolution:** show both, only 2K or only 4K copies of items and models.
- **Head switching** that, if you want, keeps the model's position. A preset puts your outfit back on with one click.
- **Hotkeys:** toggle and favorite the expressions of the head and worn items, and give them their own keys with **Set Keys**.
- **Customize** with a live preview: create new expressions, edit existing ones, find any slider with the filter, and in **Model Defaults** set the colours and parameters an item or a whole category starts with.
- **Hide Creator Marks:** hides the logo and credit text on items that have them. Wardrobe asks once before it changes anything.
- **Card icons:** Make All Icons draws a picture for every card that has none; run it once after setup.
- **API access** (optional, Settings, Advanced): lets other programs and buttons swap items, apply presets, undo, lock and unlock, switch heads and expressions, and show what is worn. Every URL and how to set it up: [PUBLIC_API.md](PUBLIC_API.md) (also in the zip).
- **PRISM outfits on other models:** clothes and accessories also fit models that are not PRISM, in the size of that model, and hats and bows follow the head. Set it to **Head** on the **All Models** page.
- **Edit Placement:** place any item (Live2D, picture, GIF or animation) anywhere on the canvas, relative to the head, with snapping guides, zoom and rotation; layers and saved spots reach VTube Studio.
- **Lock In Place and Unlock Items:** lock items where they are, or make them movable again. Unlock Items also works with VTube Studio closed.
- **Rename File, Copy File Name and Show File in Explorer** for items: Rename changes the item's file and every place that uses it, with a backup.
- **Preview** of the head with the whole outfit, also while VTube Studio is closed.
- **Works offline:** with VTube Studio closed you can still prepare the outfit for the next start and edit Loading Settings, defaults and expressions.
- **Backups:** every VTube Studio file is backed up before Wardrobe writes it, and the Backups page restores them.
- **Updates itself:** tells you when a new version is out and installs it with one click.
- Six themes (Dark Rose, Light Rose, Midnight, Arctic Fox, Gothic, Christmas), tray mode and keyboard shortcuts.

## Updates

Wardrobe checks for a new version each time it starts, and asks you once which ones you want:

- **Stable:** delayed checkpoints. A **New Version** button appears at the top of the window: click it, then **Update Now**.
- **Unstable:** the newest features right away. New versions install by themselves when Wardrobe starts.

Both start with 0.2.1. Wardrobe restarts after an update, and your settings stay. In Settings, Advanced you can change your choice, **Check for Updates** right away, skip the check for the next 14 launches, or turn on **Never Check for Updates** so Wardrobe only contacts GitHub when you ask it to.

## Setup

1. Download `Wardrobe-<version>.zip` from [Releases](https://github.com/vividflash/Wardrobe-beta/releases). It runs as it is, nothing else to install.
2. Unzip the folder anywhere (for example your Desktop) and run `Wardrobe.exe`. Keep all files of the zip together in one folder.
3. Windows may show a blue "Windows protected your PC" box because the exe is not signed. Click "More info", then "Run anyway".
4. Close VTube Studio if it is open, then click **Connect VTube Studio** in Wardrobe. Wardrobe finds VTube Studio through Steam by itself, adds its swap hotkeys to your models and then starts it. **Start VTube Studio this way from now on**: if VTube Studio was already open when Wardrobe added the hotkeys, the fast swaps only work after VTube Studio has been restarted once.
5. In VTube Studio, make sure the plugin API is on (Settings, "Start API"; the default port is 8001). If you had to turn it on, click Connect VTube Studio again.
6. The first time Wardrobe connects, VTube Studio asks whether to allow the plugin. Click Allow.
7. Click **Make All Icons** once (in the outfit tab toolbar; after the first run it moves into the **...** menu) so every card gets a picture.

## Your data

Wardrobe stores its settings, Loading Settings, presets and backups in `%APPDATA%\Wardrobe`. Before changing a VTube Studio file, Wardrobe saves a copy to the backups folder there.

To remove Wardrobe, delete its folder and `%APPDATA%\Wardrobe`.

## Reporting problems

Please post in #bug-reports on the [Wardrobe Discord](https://discord.gg/nujf4yk33b) (or open an issue here), with what you did, what you expected, and what happened instead. Screenshots help. If you can, attach the newest file from `%APPDATA%\Wardrobe\logs`.

## Terms

Free to use, not to re-upload or modify. See [TERMS.txt](TERMS.txt). Open-source parts Wardrobe uses are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

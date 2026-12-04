# Wardrobe (beta)

Outfit switching for PRISM models in VTube Studio (Steam version).

This repository only hosts the beta downloads. **Download the newest build from [Releases](https://github.com/vividflash/Wardrobe-beta/releases).**

## Which download?

- **`Wardrobe-beta-...-standalone.zip`**: runs as it is, nothing else to install. Pick this one if you are unsure.
- **`Wardrobe-beta-...-needs-dotnet10.zip`**: smaller download, but you must first install the ".NET Desktop Runtime 10" (x64) from Microsoft: https://dotnet.microsoft.com/download/dotnet/10.0

## Setup

1. Unzip the folder anywhere (for example your Desktop) and run `Wardrobe.exe`. Keep all files of the zip together in one folder.
2. Windows may show a blue "Windows protected your PC" box because the exe is not signed. Click "More info", then "Run anyway".
3. Wardrobe finds VTube Studio through Steam by itself.
4. In VTube Studio, turn on the plugin API (Settings, "Start API"; the default port is 8001).
5. The first time Wardrobe connects, VTube Studio asks whether to allow the plugin. Click Allow.

## Your data

Wardrobe stores its settings, rules, presets and backups in `%APPDATA%\Wardrobe`. Before changing a VTube Studio file, Wardrobe saves a copy to the backups folder there.

To remove Wardrobe, delete its folder and `%APPDATA%\Wardrobe`.

## Reporting problems

Please open an issue here with what you did, what you expected, and what happened instead. Screenshots help. If you can, attach the newest file from `%APPDATA%\Wardrobe\logs`.

## Terms

Free to use, not to re-upload or modify. See [TERMS.txt](TERMS.txt). Open-source parts Wardrobe uses are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

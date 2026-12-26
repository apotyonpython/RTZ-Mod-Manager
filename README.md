# RTZ Mod Manager

**Download, install, update, and remove RTZ mods and tools in one place.** RTZ Mod Manager is a Windows app for GTA VI Story Mode players using VISE. Pick a mod from the library and the manager puts its files in the right folders.

![RTZ Mod Manager showing QuickCMD, RTZ Target, and the RTZ PolyZones preview in the mod library](RTZ-Mod-Manager.png)

[Windows downloads and release notes](https://github.com/apotyonpython/RTZ-Mod-Manager/releases)

## Get started

You'll need 64-bit Windows, .NET Framework 4.8, and a compatible VISE installation. Use the manager for offline Story Mode.

1. Close the game and AmericasLauncher.
2. Extract the Windows ZIP outside your game folder and run `RTZ-Mod-Manager.exe`.
3. Check **Game directory**. If the detected folder is wrong, open **Settings** and choose **Select folder**, then pick `vise.ini` in your active VISE installation.
4. Pick **Install** next to a mod. Review the destination and confirm. If the manager recognizes a supported existing installation, choose **Import** instead.

## Manage your mods

- **Update automatically.** With auto-update enabled, the manager checks GitHub on launch and every hour while open. It applies compatible, verified stable updates when the game and launcher are closed.
- **Update manually.** Select **Check for updates**, then update one mod or use **Update all**. You can turn off automatic updates for individual mods.
- **Disable temporarily.** Flip a mod's switch to turn it off without losing your settings. Disabled mods stay disabled after updates.
- **Remove a mod.** Open **Manage** or the three-dot menu and choose **Remove**. The manager restores any originals it backed up and keeps your configuration and saved zones.

## Mod library

| Mod | What it does |
| --- | --- |
| [QuickCMD](https://github.com/apotyonpython/QuickCMD---Vise--Mod-Menu-PC--) | Run slash commands from an in-game console. The QuickCMD build must match your VISE version. |
| [RTZ Target](https://github.com/apotyonpython/RTZ_Target) | Interact with vehicles through a contextual action menu. Requires the VISE Luau plugin. |
| RTZ PolyZones | Draw, edit, and save interaction zones. The local ZIP preview requires RTZ Target v0.1.5. |

**Already using Target and PolyZones?** Choose **Import existing zones** to register a supported installation. The preview shares a script with Target, so remove PolyZones before changing or removing Target.

Check **Coming soon** for feature announcements and **Activity** for recent changes or installation errors.

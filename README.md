# FolderIconEditor

Choose how folder thumbnails look in Windows 11. FolderIconEditor swaps the folder "mask" icon that Windows uses to draw thumbnails, so you can pick the full-size style, the standard half-cover style, or any custom style you add yourself.

> Based on [FolderThumbnailFix](https://github.com/LesFerch/FolderThumbnailFix) by LesFerch. See [Credits](#credits).

<!-- To add a screenshot, upload it to the repo (e.g. picker.png) and uncomment the next line:
![The style picker](picker.png)
-->

## Features

- **Style picker** showing every available style as a tile, with previews.
- **Built-in styles:** *Full size* (transparent mask) and *Half cover* (the Windows look).
- **Your own styles:** drop any `.ico` file into `AppParts\Icons` and it appears in the picker. Add a PNG with the same name (`MyStyle.ico` and `MyStyle.png`) to use it as the preview image.
- **Restore Default:** puts back the real Windows file from your backup, if you have one for your current Windows build. Without a backup, it applies the half-cover icon instead.
- **Back Up Default:** saves a copy of the unmodified Windows file, so Restore Default can put it back exactly.
- **Command line** for scripting (see below).

## Requirements

- Windows 11
- Administrator approval (a UAC prompt appears when a style is applied)

## How to use

1. Download the latest release zip from the **Releases** page and extract all files (`FolderIconEditor.exe` and the `AppParts` folder).
2. Right-click `FolderIconEditor.exe`, choose **Properties**, tick **Unblock** if you see it, and click OK. (Otherwise, in the SmartScreen window click **More info**, then **Run anyway**.)
3. **Before you apply anything,** make sure your folders currently show the Windows default, then use **Back Up Default**. If you skip this, the app offers to do it the first time it opens for each Windows build.
4. Pick a style and click **Apply**, then accept the UAC prompt.

Explorer is closed and restarted while the change is made, so the taskbar and your screen will flicker for a moment, and sometimes longer. If it hasn't come back after a minute, press `Ctrl+Alt+Del`, open Task Manager, and start `explorer.exe` from **Run new task**.

If folder thumbnails don't change, sign out and back in and look again. Existing folders can keep showing old thumbnails until Windows rebuilds its cache.

## Folder layout

```
FolderIconEditor.exe
AppParts\
  FolderIconEditor.ico     the app's own window icon
  BuiltIn\                 Transparent.ico, HalfMask.ico and their preview images
  Icons\                   your own .ico styles (and optional matching .png previews)
  Backup\                  backups of the Windows default file, one per Windows build
  ResourceHacker\          Resource Hacker, used to swap the icon
```

## Making your own styles

Put an `.ico` file in `AppParts\Icons` and reopen the app. The icon replaces the folder mask icon in Windows, so build yours like the built-in `HalfMask.ico` and `Transparent.ico`: the same sizes, with transparency. An icon built differently may look wrong or not work at all.

## Backups and Windows updates

FolderIconEditor works by modifying a protected Windows system file, `C:\Windows\SystemResources\imageres.dll.mun`. Keep these points in mind:

- A backup only fits **one exact Windows build**. After a Windows update, the build number changes and the app won't use the old backup. Back up again while your icons are at the Windows default.
- The app refuses to back up a file that it patched itself, so a modified file can't be saved as your "default". It recognizes files by their hash, so this keeps working after updates and `sfc` repairs.
- It is a good idea to press **Restore Default** before installing a major Windows update, then re-apply your style afterward.
- Windows updates and `sfc /scannow` can replace the file and undo your style. Just apply it again.
- If something goes wrong, `sfc /scannow` from an administrator Command Prompt asks Windows to repair the file.

## Command line

| Command | What it does |
| --- | --- |
| `FolderIconEditor.exe /apply MyStyle.ico` | Applies a style. A bare file name is looked up in `AppParts\Icons`, then `AppParts\BuiltIn`. |
| `FolderIconEditor.exe /install` | Applies the full-size (transparent) style. |
| `FolderIconEditor.exe /remove` | Applies the half-cover style. |
| `FolderIconEditor.exe /backup` | Saves a backup of the Windows default file for the current build. |
| `FolderIconEditor.exe /restore` | Restores the backed-up Windows default file. |

Only `.ico` files inside `AppParts\Icons` or `AppParts\BuiltIn` can be applied.

## Building from source

The project is a C# Windows Forms app for .NET Framework 4.8. Open `FolderIconEditor.sln` in Visual Studio and build the Release configuration, or let the included GitHub Actions workflow build it and download `FolderIconEditor.exe` from the run's artifacts. The `AppParts` folder is not part of the build output and needs to be placed next to the exe.

## Disclaimer

This tool changes a protected Windows system file. Use it at your own risk, make a backup first, and try it on a test machine or virtual machine if you can.

## Credits

- Based on [FolderThumbnailFix](https://github.com/LesFerch/FolderThumbnailFix) by LesFerch ([project page](https://lesferch.github.io/FolderThumbnailFix)).
- [Resource Hacker](http://www.angusj.com/resourcehacker/) by Angus Johnson is used to replace the folder mask icon.

See the [LICENSE](LICENSE) file for license terms.

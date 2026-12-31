<p align="center">
  <img src="images/banner.png" alt="FreshKit. Reset your PC. Get your apps back.">
</p>

<p align="center">
  <a href="https://github.com/PxalFPS/FreshKit/releases/latest/download/FreshKit.exe"><img src="https://img.shields.io/badge/Download_for_Windows-364FEB?style=for-the-badge" height="42" alt="Download FreshKit for Windows"></a>
</p>

<p align="center">Windows 10 and 11, 64-bit · one file, about 17 MB · nothing to install</p>

FreshKit gets your apps back after you reset your PC. Pick the ones you want and press one button. It downloads the newest installers from their official sites and runs them for you.

![FreshKit's library in dark mode, with six apps selected](images/library.png)

## What it does

- **Installs everything in one go.** Select your apps and press **Install selected**, or **Install all**. Most need no more clicks than Windows' own permission prompt.
- **Always the newest version.** Installers come straight from each publisher, never from a copy kept somewhere else.
- **Your own apps too.** Add any app with its name and a direct link to its installer.
- **Backup and restore.** Save your app list to a small file before a reset. Open it afterwards and everything is selected again.
- **Three downloads at once,** with progress, cancel and retry for each.
- **Download only, if you prefer.** Untick **Install apps after downloading** and FreshKit just collects the installers in a folder.
- **Dark and light mode.**
- **Automatic updates.** FreshKit downloads new versions of itself in the background. Press **Update** when it appears, or the update is put in place when you close FreshKit.

No account, no ads and no tracking.

## Apps included

| Games | Chat and media | Tools | From PxalFPS |
| --- | --- | --- | --- |
| Steam | Discord | Visual Studio Code | [Clipo](https://github.com/PxalFPS/clipo) |
| Epic Games | Discord Canary | WinRAR | [Orbit](https://github.com/PxalFPS/Orbit) |
| Rockstar Games | Spotify | Logitech G HUB | [Rove](https://github.com/PxalFPS/Rove) |
| FiveM | OBS Studio | | [SoundShift](https://github.com/PxalFPS/SoundShift) |

![Three apps downloading and three finished](images/downloads.png)

## Get started

1. [Download FreshKit.exe](https://github.com/PxalFPS/FreshKit/releases/latest/download/FreshKit.exe) and put it in a folder you'll keep, such as Documents.
2. Open it. FreshKit isn't code signed yet, so Windows may say **Windows protected your PC**. Select **More info**, then **Run anyway**.
3. Select your apps and press **Install selected**. Select **Yes** when Windows asks for permission.

**Before you reset your PC,** open **Back up & restore** and save your list. Keep that file and FreshKit.exe on a USB drive or in the cloud.

![The Back up and restore window](images/backup.png)

## Good to know

- Discord and FiveM show their own progress while they install. Epic Games and apps you added open their installer for you to follow.
- Clipo, Orbit, Rove and SoundShift aren't code signed yet, so Windows may ask before it runs them. Every other included app must have a valid digital signature, or FreshKit won't run it.
- FreshKit checks that a link is secure and leads to a Windows program. It can't tell whether an app you add yourself is safe, so only use links you trust.
- This is the first version. It has been tested on Windows 11. It's built for Windows 10 too, but hasn't been tried on one yet.
- If the window looks wrong on a PC without a graphics driver, start it with `FreshKit.exe --software-rendering`.

<details>
<summary>Light mode</summary>

![FreshKit in light mode](images/light.png)

</details>

<details>
<summary>Check your download</summary>

Run this in PowerShell from the folder with the file, and compare the result with the SHA-256 in the [release notes](https://github.com/PxalFPS/FreshKit/releases/latest):

```powershell
Get-FileHash .\FreshKit.exe
```

</details>

Found a problem? [Open an issue](https://github.com/PxalFPS/FreshKit/issues) and say which version of Windows you use.

## Licence

FreshKit is free to use. See [LICENSE.md](LICENSE.md). App names and icons belong to their owners.

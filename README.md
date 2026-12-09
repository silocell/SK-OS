# SK OS

**A free FlowOS alternative: Linux with a Windows-style desktop that runs apps from every system.** Made by Chausima Systems.

## [Download SK OS → chausima.com/os](https://chausima.com/os)

- **Base:** Ubuntu 24.04 LTS packages (stable, long support, huge software choice)
- **Desktop:** Cinnamon, set up like Windows: taskbar, Start menu, system tray, dark Arc theme, Papirus icons
- **Apps from every system open with a double-click** (`sk-os-open`):
  - Windows `.exe` `.msi` `.bat` - Wine (newest stable from WineHQ), Winetricks, Bottles
  - Android `.apk` - Waydroid (Android in a container; downloaded on first use)
  - Mac `.dmg` `.pkg` - opened as a folder to get the files out; Darling if it installs (experimental: few Mac apps run)
  - Linux `.deb` `.rpm` `.AppImage` `.flatpakref`, and Java `.jar`
- **Games, like SteamOS:** Steam with Proton switched on for every game, Heroic (Epic, GOG, Amazon) and Lutris one click
  away, GameMode, MangoHud, 32-bit Vulkan drivers, SteamOS's memory settings, compressed memory (zram), the newer
  (HWE) kernel, and a one-click graphics-driver installer for NVIDIA
- **More apps:** Flatpak + Flathub in Software, plus everything in Ubuntu's archive (apt)
- **Included:** Firefox (from Mozilla, not a snap), LibreOffice Writer/Calc, VLC, GIMP, a terminal, file manager, disk tools
- **Installer:** Calamares (install alone or next to Windows)

A pure OS: no ads, no tracking, no accounts, nothing pushed at you. It's your computer: root access with `sudo`, tinker with anything.

**Needs:** a 64-bit PC, 4 GB RAM (8 GB for Android apps and Windows games), 25 GB of disk to install.
Write the ISO to a USB stick (Rufus, balenaEtcher or Ventoy), boot from it and try SK OS without installing; the
desktop has **Install SK OS** when you're ready. If it won't boot, turn off Secure Boot.

## Licence

SK OS is **free to download and use**, at home or at work. Its own code, settings and artwork are **all rights
reserved**: please don't copy, re-upload or re-brand it - send people to [chausima.com/os](https://chausima.com/os).
The open-source programs inside SK OS keep their own licences. See [LICENSE](LICENSE).

Problems or ideas: open an issue here.

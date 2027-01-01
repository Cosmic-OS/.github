<div align="center">

<img src="https://raw.githubusercontent.com/Cosmic-OS/.github/main/profile/header.png" alt="Cosmic-OS Halley, Android 17" />

**Explore the cosmos.**

Android 17 with a sky behind everything: eight living themes, real glass, and one look from the lock screen to the last settings page.

![Android](https://img.shields.io/badge/Android-17-5B3DF5?style=flat-square)
![Release](https://img.shields.io/badge/Release-Halley%2017.0-E0B656?style=flat-square)
![Base](https://img.shields.io/badge/Base-LineageOS-167C80?style=flat-square)
![Status](https://img.shields.io/badge/Status-In%20development-C2410C?style=flat-square)

<a href="https://www.youtube.com/watch?v=JHCuxEsx6AM"><img src="https://raw.githubusercontent.com/Cosmic-OS/.github/main/profile/film.jpg" alt="Halley is here. Play the film on YouTube" /></a>

**[Watch the film on YouTube](https://www.youtube.com/watch?v=JHCuxEsx6AM)**

<a href="https://github.com/Cosmic-OS/.github/tree/main/screenshots"><img src="https://raw.githubusercontent.com/Cosmic-OS/.github/main/profile/screens.webp" alt="The home screens of all eight themes" /></a>

**[See all screenshots](https://github.com/Cosmic-OS/.github/tree/main/screenshots)**

</div>

> [!NOTE]
> **Halley is in development.** There are no official devices or downloads yet. The source is open, so you can build it yourself.

## Highlights

- **Eight themes that change the whole phone.** Launchpad, Voyager, Europa, Lyra, Cassini, Olympus, Umbra and Cygnus each bring their own sky, icons, dock, widgets and accent.
- **Skies that live.** The sun flares, planets turn, and the sky rests when nobody is looking, to spare the battery.
- **Glass that bends light.** Panels refract what is behind them, in the launcher, the notification drawer, Settings and our apps.
- **A lock screen and Always-On Display of your own,** with scenes, clocks, colours and an editor.
- **The Island.** Calls, timers, music, recordings, rides and deliveries live around the camera.
- **Galaxy.** One place for everything that Cosmic-OS adds. What Android has stays in Settings.
- **Our own apps.** Gallery with search that runs on the phone, Calendar, Music, Phone, Contacts, Messages, Clock and Calculator, all in your theme.
- **Google apps, kept to a minimum.** Google Play, the Google app with its assistant, and what they need, set up in the look of your theme.

## Releases

| Release | Android | Branch | Status |
|---|---|---|---|
| **Halley 17.0** | 17 | [`halley-release`](https://github.com/Cosmic-OS/platform_manifest/tree/halley-release) | In development |

## Build it

You need a Linux machine with about 400 GB of free disk space and, going by Google, 64 GB of memory. With less it works too, if you add swap. Google explains [how to set it up](https://source.android.com/docs/setup/start/requirements).

```bash
repo init -u https://github.com/Cosmic-OS/platform_manifest -b halley-release --git-lfs
repo sync -c --no-tags --no-clone-bundle -j8

source build/envsetup.sh
brunch <codename>
```

To try it without a phone, build the emulator:

```bash
breakfast sdk_phone_x86_64
m emu_img_zip
```

## Maintain a device

Official devices live in [`platform_vendor_ota`](https://github.com/Cosmic-OS/platform_vendor_ota/tree/halley-release). Its README explains how to make a device official, publish a build with its changelog, and send the update to phones, all with a pull request.

## Where things are

| | |
|---|---|
| [Manifest](https://github.com/Cosmic-OS/platform_manifest/tree/halley-release) | Everything that makes up Cosmic-OS |
| [Skies and glass](https://github.com/Cosmic-OS/platform_frameworks_libs_systemui/tree/halley-release) | The theme engine that the whole system shares |
| [Launcher](https://github.com/Cosmic-OS/platform_packages_apps_Launcher3/tree/halley-release) | Home screens, app drawer and themes |
| [Galaxy](https://github.com/Cosmic-OS/platform_packages_apps_Galaxy/tree/halley-release) | Our settings |
| [Device updates](https://github.com/Cosmic-OS/platform_vendor_ota/tree/halley-release) | Official devices, builds and changelogs |

## Thanks

To [LineageOS](https://github.com/LineageOS), which Cosmic-OS is built on, to the [Android Open Source Project](https://source.android.com), and to [MindTheGapps](https://github.com/MindTheGapps) for the Google apps. Everybody whose work we use is named as the author of their commits.

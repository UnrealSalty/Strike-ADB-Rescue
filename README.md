<div align="center">

<img src="art/logo.png" alt="Strike ADB Rescue" width="160">

# Strike ADB Rescue

**Keeps ADB on for BYD.**

Some head units switch USB debugging off when they restart.
Strike ADB Rescue switches it back on, so ADB keeps working without installing Strike.

[![Latest car release](https://img.shields.io/github/v/release/UnrealSalty/Strike-ADB-Rescue?style=flat-square&label=car%20release&color=2b6cff)](https://github.com/UnrealSalty/Strike-ADB-Rescue/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/UnrealSalty/Strike-ADB-Rescue/total?style=flat-square&label=downloads&color=2b6cff)](https://github.com/UnrealSalty/Strike-ADB-Rescue/releases)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/DTBZRgHX3s)

[**Car APK**](https://github.com/UnrealSalty/Strike-ADB-Rescue/releases/latest) &nbsp;&middot;&nbsp; [**Install guide**](docs/installation.md) &nbsp;&middot;&nbsp; [**Strike**](https://github.com/UnrealSalty/Strike) &nbsp;&middot;&nbsp; [**Website**](https://strikebyd.com)

<img src="art/screenshots/rescue-dark.webp" alt="Strike ADB Rescue keeping ADB on, with USB debugging, the ADB service, network ADB and recent activity" width="900">

</div>

> **Release status:** The first public release is being prepared. Until it is published,
> the **Car APK** link opens an empty Releases page.

## What it does

| | What Strike ADB Rescue does |
| --- | --- |
| **USB debugging** | Switches it back on as soon as the car turns it off, including at every restart. |
| **ADB service** | Switches USB debugging off and on again when the setting is on but ADB has stopped. |
| **Network ADB** | When port 5555 closes, asks the car to reopen it. On Android 11 and newer, it can also reopen it through wireless debugging while the car is on Wi-Fi. |
| **Starts with the car** | Starts on its own after a restart. While it has ADB, it also allows itself in the car's own start controls where the firmware has them. |
| **One screen** | Shows USB debugging, the ADB service, network ADB and what the app did recently. English and French, light and dark. |

That is all it does. There is no recording, no account, no cloud and no analytics.
Strike ADB Rescue is an independent project and is not affiliated with BYD.

## Strike or Strike ADB Rescue

Strike already does this with **Settings → General → Restore ADB after a restart**.
If you use Strike, you do not need this app.

Strike ADB Rescue is that one setting on its own, for cars that keep ADB for
other tools. It uses the same restore code as Strike.

## Get started

1. [Install the car APK through authorized ADB access](docs/installation.md). ADB has to work once.
2. Open **Strike ADB Rescue**. It connects to the car's own ADB on port 5555.
3. On the **Allow USB debugging?** prompt, tick **Always allow from this computer**, then tap **Allow**.
4. The app grants itself the permission to change USB debugging and sets itself to start with the car.
   **Keep ADB on** stays switched on.

If the app cannot reach ADB on port 5555, grant the permission from the computer
you installed it with. The app shows the command:

```sh
adb shell pm grant com.strike.adbrescue android.permission.WRITE_SECURE_SETTINGS
```

<table>
<tr>
<td width="50%" valign="top"><img src="art/screenshots/rescue-light.webp" alt="Strike ADB Rescue in the light theme with ADB on" width="440"><br><b>Keeping ADB on</b><br><sub>Each row shows its state; Recent lists what the app saw and did.</sub></td>
<td width="50%" valign="top"><img src="art/screenshots/access.webp" alt="Strike ADB Rescue asking for ADB access, with the command for a computer" width="440"><br><b>Setting up</b><br><sub>When the app cannot set itself up, it shows the command to run from a computer.</sub></td>
</tr>
</table>

<sub>Screens from the Android emulator.</sub>

[**Full installation guide**](docs/installation.md)

## Compatibility

The app needs a **BYD head unit running Android 9 or newer** where ADB has worked
at least once. Installing Strike ADB Rescue does not unlock ADB. If access is
locked, see [Strike's ADB access help](https://strikebyd.com/unlock).

Reopening network ADB through wireless debugging needs **Android 11 or newer** and
the car on **Wi-Fi**. The car may ask once to allow wireless debugging on that network.

It has been tested on Android 9 and Android 15 emulators. Results depend on the
head unit and firmware: please report what works on yours in a
[bug report](https://github.com/UnrealSalty/Strike-ADB-Rescue/issues) or on
[Discord](https://discord.gg/DTBZRgHX3s).

## Privacy

Everything stays on the head unit. The app keeps its settings, its recent activity
and its ADB key on the car, and connects only to the car's own ADB.

The app is listed under **Accessibility**. That entry only starts it with the car;
it reads nothing on the screen. Switching **Keep ADB on** off removes it.

## Guides and support

- [Install and update Strike ADB Rescue](docs/installation.md)
- [Strike, the full dashcam and sentry app](https://github.com/UnrealSalty/Strike)
- [Discord community](https://discord.gg/DTBZRgHX3s) and [bug reports](https://github.com/UnrealSalty/Strike-ADB-Rescue/issues)
- [Support development](https://buymeacoffee.com/unrealsalty)

## Project and third-party components

This public repository hosts official car releases, documentation, screenshots
and issue reports. Application development is maintained in a private repository.

Third-party components retain their upstream licenses, all Apache-2.0
([license text](licenses/APACHE-2.0.txt)):

- [dadb](https://github.com/mobile-dev-inc/dadb), for the one ADB connection that sets the app up.
- [Okio](https://github.com/square/okio), used by dadb.
- The [Kotlin](https://github.com/JetBrains/kotlin) standard library.

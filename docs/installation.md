# Install Strike ADB Rescue

[Download StrikeADBRescue.apk](https://github.com/UnrealSalty/Strike-ADB-Rescue/releases/latest) · [Strike](https://github.com/UnrealSalty/Strike) · [Website](https://strikebyd.com) · [Back to Strike ADB Rescue](../README.md)

This guide installs the official APK through an authorized ADB connection to the
car's head unit. It works from Windows, macOS, Linux, or an Android phone with a
network-capable ADB client.

## Before you start

- Keep the car parked and its head unit on throughout installation.
- Strike ADB Rescue needs Android 9 or newer and ADB that has worked at least once.
  See [compatibility](../README.md#compatibility).
- Put the car and your computer or Android phone on the same network.
- Download **StrikeADBRescue.apk** from the [latest release](https://github.com/UnrealSalty/Strike-ADB-Rescue/releases/latest).
  Choose the APK asset, not GitHub's source-code ZIP or TAR archive.

**ADB access must already be enabled on the head unit.** Installing Strike ADB
Rescue does not unlock it; it keeps it on once it works. If access is locked, see
[Strike's ADB access help](https://strikebyd.com/unlock). The available method
depends on the head unit and firmware.

ADB means Android Debug Bridge: the tool used here to connect to the head unit
and install the APK. Google provides it in [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools);
Android Studio is not required.

## Connect and install from a computer

Download Platform-Tools for your computer and extract the ZIP. Open a terminal
in the extracted `platform-tools` folder. Find the car's IP address in its
Wi-Fi or network information.

In the commands below, replace **`CAR_IP`** with that address. Use the same
address in every command, including the `-s` device selector.

### Windows PowerShell

Connect and check the device:

```powershell
.\adb.exe connect CAR_IP:5555
.\adb.exe devices
```

If the car shows **Allow USB debugging?**, allow this computer. The prompt can
appear even though the connection is over Wi-Fi. Run `devices` again after
approving it. The car's entry must show **`device`**, not `unauthorized` or
`offline`.

Install the APK:

```powershell
.\adb.exe -s CAR_IP:5555 install -r "$HOME\Downloads\StrikeADBRescue.apk"
```

If you saved the APK elsewhere, replace the quoted file path with its actual
location. Wait for **`Success`**.

### macOS or Linux

Connect and check the device:

```sh
./adb connect CAR_IP:5555
./adb devices
```

Allow this computer on the car if prompted. Run `devices` again; the car's entry
must show **`device`** before installing.

```sh
./adb -s CAR_IP:5555 install -r "$HOME/Downloads/StrikeADBRescue.apk"
```

Replace the quoted file path if needed, and wait for **`Success`**. If you already
have `adb` on your PATH, you can use `adb` instead of `./adb`.

## Install from an Android phone

Use an ADB client that supports network connections and APK installation. Connect
to the car's IP address on port **5555**, approve the debugging prompt on the car,
then select the downloaded **StrikeADBRescue.apk** in the client's install action.

In a command-line client with `adb` available, the equivalent commands are:

```sh
adb connect CAR_IP:5555
adb devices
adb -s CAR_IP:5555 install -r "/sdcard/Download/StrikeADBRescue.apk"
```

Use the APK's actual path and grant your ADB client access to that file. Continue
only when the device is authorized and installation reports **`Success`**.

## Set up Strike ADB Rescue

1. Open **Strike ADB Rescue** on the car. It connects to the car's own ADB on
   port 5555 straight away.
2. The car shows **Allow USB debugging?** for the app. Tick **Always allow from
   this computer**, then tap **Allow**. Approving your computer earlier does not
   approve the app's own connection.
3. The app grants itself the permission to change USB debugging and sets itself
   to start with the car. The status line reads **ADB is on**.
4. Leave **Keep ADB on** switched on.

If the prompt was dismissed, tap **Try again**. If the app cannot reach ADB on
port 5555, grant the permission from the computer instead, using the same
`CAR_IP` as above:

```sh
adb -s CAR_IP:5555 shell pm grant com.strike.adbrescue android.permission.WRITE_SECURE_SETTINGS
```

The app notices the permission within a few seconds and finishes its setup.

If the head unit has a **Disable Autostart** list, make sure Strike ADB Rescue is
not disabled there. In a list with that title, enabling the disable switch blocks
autostart.

<img src="../art/screenshots/access.webp" alt="Strike ADB Rescue asking for ADB access, with the command for a computer" width="760">

## Check it after a restart

Restart the head unit, wait for it to finish starting, then open Strike ADB Rescue.
**Recent** lists what happened: for example **USB debugging is off** followed by
**Switched USB debugging back on**. **Starts with the car** should read **Yes**.

## Update or remove

Download the newer official **StrikeADBRescue.apk** and repeat the same
`install -r` command above. The `-r` option replaces the installed app while
keeping its app data. The new APK must use the same signing key as the installed
version.

To stop keeping ADB on, switch **Keep ADB on** off. To remove the app:

```sh
adb -s CAR_IP:5555 uninstall com.strike.adbrescue
```

Removing the app leaves USB debugging as it is at that moment.

## If something fails

| What you see | What to check |
| --- | --- |
| `adb` is not recognized | Open the terminal in `platform-tools`; use `.\adb.exe` on Windows or `./adb` on macOS/Linux. |
| Connection refused or timed out | Check the current car IP, the shared network, and that ADB is enabled on port 5555. Some hotspots or guest networks block traffic between connected devices. |
| `unauthorized` | Approve the debugging prompt on the car, then run `devices` again. |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | The installed app and new APK use different signing keys. Confirm the APK's source before taking any action that could erase app data. |
| Android says the app was built for an older version | Tap **OK**. Android shows this once. |
| **USB debugging is off** during setup | Turn on USB debugging in the car's developer options, then tap **Try again**. |
| **ADB is not on port 5555** | Grant the permission from a computer with the `pm grant` command above. |
| **ADB did not let the app in** | The prompt was dismissed or timed out. Tap **Try again** and allow it. |
| **Starts with the car** reads **No** | Switch **Keep ADB on** off and on again, and check the car's **Disable Autostart** list. |
| **Network ADB comes back once the car is on Wi-Fi** | Connect the car to Wi-Fi. Reopening port 5555 through wireless debugging needs Android 11 or newer. |

For an unresolved problem, include the car model, Android version, the app's
**Recent** list and the exact error in a [bug report](https://github.com/UnrealSalty/Strike-ADB-Rescue/issues)
or on [Discord](https://discord.gg/DTBZRgHX3s).

The connection and installation commands follow Google's [ADB documentation](https://developer.android.com/tools/adb).

# adb-device

Run a task on a connected Android device: simulate process death for your app on any device, or cold boot an emulator.

```bash
adb-device -k -p com.example.app
```

## Usage

```
adb-device [-k | -b] [-p package] [-n]
```

adb-device picks a device first, then runs a task on it. Leave out `-k` and `-b` to choose the task from a menu. The menu only offers tasks that work on that device: a real device gets process death, and an emulator gets process death and cold boot.

| Option | What it does | Default |
| --- | --- | --- |
| `-k` | [Process death](#process-death): send the app to the background, kill its process the way Android does to free memory, then reopen it and report the screen it comes back on. Any device. Needs a package. | |
| `-b` | [Cold boot](#cold-boot): shut the emulator down and start it again without loading its snapshot. Emulators only. | |
| `-p package` | The app for process death. | The `package` setting, or none |
| `-n` | Process death: don't reopen the app. Reopen it yourself from Recents. | Reopen it |
| `-h` | Show help. | |

adb-device takes no arguments other than options.

## Examples

```bash
adb-device                        # pick a device, then a task from the menu
adb-device -k -p com.example.app  # process death for this app
adb-device -k                     # process death for the package in the config file
adb-device -k -n                  # kill it, then reopen it yourself (say, to attach a debugger first)
adb-device -b                     # cold boot the emulator
adb-device -k -n -p com.example.app   # every process death option
```

## Process death

Android kills a backgrounded app's process when it needs the memory. It keeps the app's task, back stack and saved instance state, so when the user comes back the app has to rebuild the screen from that saved state. Bugs show up here: lost form input, a crash on a missing singleton, a screen that comes back empty.

Before you run it, open the app on the device and go to the screen you want to test.

```
com.example.app is running as process 5167 on Pixel Tablet [emulator-5554].
On screen: com.example.app/.MainActivity
Sent it to the background.
Killed process 5167 with am kill. Android kept its task and saved state.

Reopened in com.example.app/.MainActivity, cold start, 392 ms, process 5342.
Same activity as before. In a single-activity app, check the screen inside it is the one you left.
```

1. **Checks the app.** It must be installed and running. If it isn't running, there is nothing to kill, so adb-device stops and asks you to open it.
2. **Notes the screen** on top, if it belongs to the app.
3. **Presses Home**, so the app goes to the background and saves its state.
4. **Kills the process with `am kill`.** This only kills processes that are safe to kill, the same rule Android uses under memory pressure. Straight after Home the app is still stopping and `am kill` leaves it alone, so adb-device tries again for up to 5 seconds.
5. **If `am kill` never works**, something is keeping the app alive, such as a foreground service. On a debuggable build, adb-device kills the process with `run-as <package> kill -9`, which Android also treats as the process dying. On a release build it stops and says so.
6. **Reopens the app** with its launcher intent, the same as tapping its icon or its card in Recents. This brings back the existing task. Android reports the activity it opened and whether it was a cold start.
7. **Compares the screens.** A different activity means the back stack wasn't restored. The same activity is a good sign, but in a single-activity app (most Compose apps) the screen inside it can still be wrong, so look at the device.

The last line tells you what to check:

| Last line | Meaning |
| --- | --- |
| `Same activity as before...` | The app came back to the activity it was on. In a single-activity app, check the screen inside it on the device. |
| `It was on <activity> before...` | It came back somewhere else. If it should return to the screen you left, its back stack or saved state wasn't restored. |
| `Check the screen on the device...` | The app wasn't on screen when you started, or Android didn't say which activity was, so there is nothing to compare. |

**This is not `am force-stop`.** Force-stop also clears the task and saved state, like the user swiping the app away, so the app starts fresh and nothing is restored. It doesn't test process death.

**"Don't keep activities"** in Developer options is a different test. It destroys activities but keeps the process alive, so objects held in memory outside the activity survive. Process death loses them too.

## Cold boot

Restarts an emulator from scratch, not from its Quick Boot snapshot. Use it when an emulator has got into a strange state, or to test what happens on a real first boot.

```
Shutting down Pixel_Tablet [emulator-5554].
Starting Pixel_Tablet without its snapshot. Emulator log: /var/folders/.../adb-device-Pixel_Tablet.log
Pixel_Tablet [emulator-5554] booted from scratch in 48 seconds.
```

1. Asks the emulator's console for its AVD name.
2. Shuts it down with the console's `kill` command and waits for it to leave `adb devices`, up to `shutdown_timeout` seconds (1 minute by default). An emulator with Quick Boot on saves a snapshot first, which took more than 10 seconds on a Pixel Tablet image.
3. Starts the same AVD again with `emulator -avd <name> -port <port> -no-snapshot-load`. The port is the same as before, so the serial (`emulator-5554`) doesn't change. The emulator runs on its own, apart from adb-device, and its output goes to the log file named above.
4. Waits for `sys.boot_completed` to be `1`, up to `boot_timeout` seconds (5 minutes by default).

Limits:

- **Needs `emulator`.** adb-device looks on your PATH, then in `$ANDROID_HOME/emulator` (or `~/Library/Android/sdk/emulator` if `ANDROID_HOME` isn't set). The [Toolbox README](../README.md#1-android-sdk-tools-on-your-path) shows how to add it to your PATH.
- **The emulator comes back in its own window.** If you ran it inside Android Studio's Running Devices panel, it won't go back there.
- **Only the AVD and port carry over.** Any other options the emulator was started with, such as `-writable-system`, are not used again.
- **Real devices can't be cold booted** this way. `-b` on a real device stops with an error.

## Changing the defaults

The built-in defaults are the block at the top of the script:

```bash
package=""        # app for process death, e.g. com.example.app
reopen=1          # 1 = reopen the app after killing it, and report the screen
boot_timeout=300  # seconds to wait for a cold-booted emulator to finish booting
shutdown_timeout=60  # seconds to wait for an emulator to shut down before a cold boot
```

To change them for good, use the config file below. Don't edit the script: your edits get in the way when you update. Command-line options override both for a single run.

## Config file

adb-device reads `~/.config/android-tools/adb-device.conf` after its built-in defaults, or the same path under `$XDG_CONFIG_HOME` if you set it. `adb-device -h` prints the exact path. The file is optional. Updates and `install.sh` never create, change or remove it.

```
# ~/.config/android-tools/adb-device.conf
package=com.example.app
reopen=1
boot_timeout=180
```

- One `NAME=value` per line. Blank lines and lines starting with `#` are skipped. Comments go on their own line, not after a value.
- Names are the ones in the block above. Anything else is an error.
- Quotes around a value are optional. `~/`, `$HOME/` or `${HOME}/` at the start of a value means your home folder. Nothing else is expanded, and the file is never run as a script.
- A bad line stops adb-device with a message naming the file, the line and the setting.

## How it works

**Picks a device.** One device attached: it's used. More than one: you choose from a list showing model name, serial and whether it is a real device or an emulator. With [fzf](../README.md#4-fzf-optional) installed you type to filter; without it you get a numbered menu (or set `ANDROID_TOOLS_NO_FZF=1`). Esc cancels.

**Tells emulators from real devices** by the serial. A local emulator's serial is `emulator-<port>`, and only those can be reached through the emulator console that cold boot uses.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `adb not found on PATH` | Add `$ANDROID_HOME/platform-tools` to PATH (see the [Toolbox README](../README.md#setup)). |
| `No devices connected` | Run `adb devices`. If it says `unauthorized`, unlock the phone and accept the USB debugging prompt. |
| `Process death needs a package` | Use `-p com.example.app`, or set `package=` in the config file. |
| `<package> isn't running` | Open the app on the device and go to the screen you want to test, then run adb-device again. |
| `Android wouldn't kill <package>` | Something keeps the app alive, usually a foreground service. Stop it in the app, or use a debuggable build so adb-device can kill it with `run-as`. |
| `Cold boot is for emulators` | You picked a real device. Pick the emulator instead. |
| `emulator not found` | Add `$ANDROID_HOME/emulator` to PATH, or set `ANDROID_HOME`. |
| `The emulator stopped while booting` | The end of the emulator's log is printed above the message. A common cause is another emulator already using the same AVD. |
| `still running N seconds after being told to shut down` | The emulator is still saving its snapshot, or is stuck. Wait for it to close, or raise `shutdown_timeout` in the config file. If it never closes, quit it from its window. |
| `hasn't finished booting after N seconds` | The emulator is still starting. Check its window, or raise `boot_timeout` in the config file. |

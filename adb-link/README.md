# adb-link

Fire a deeplink at an Android device and see what happens: which app and screen opened it, whether it was a cold or warm start, or why nothing opened.

```bash
adb-link "myapp://product/123?ref=push"
```

## Usage

```
adb-link [-p package | -a] [-b] [-c] [-r | -R] [-s desc] [link]
```

| Option | What it does | Default |
| --- | --- | --- |
| `link` | The deeplink: a custom scheme (`myapp://...`) or an `https://` URL. Leave it out to [pick a saved link](#saved-links). | |
| `-p package` | Send the link to this app only, so no other app or chooser can take it. | None: Android picks the app |
| `-a` | Any app: ignore the `package` setting from the config file for this run. | |
| `-b` | Add the `BROWSABLE` category, as when a link is tapped on a web page. | Off |
| `-c` | Cold start: force-stop the app first. Needs a package. | Off |
| `-r` | Don't open the link. List the apps that would, and for an `https` link with `-p`, that app's App Links verification state. | |
| `-R` | [Record the screen](#recording-the-screen) with adb-record while the link opens. Press Enter (or Ctrl+C) to stop. Needs exactly one connected device. | |
| `-s desc` | Save the link to your list with a short description (`''` for none), then carry on. With `-r` it saves without opening. | |
| `-h` | Show help. | |

Options go before the link. **Quote the link.** `&`, `?` and `#` mean something to your shell, so an unquoted link is cut short or split.

## Examples

```bash
adb-link "myapp://product/123?ref=push"                 # Android picks the app
adb-link -p com.example.app "myapp://basket"            # only this app may take it
adb-link -c -p com.example.app "myapp://basket"         # from a cold start
adb-link -b "https://example.com/offers/summer"         # as if tapped in a browser
adb-link -r "https://example.com/offers/summer"         # which apps would open it?
adb-link -r -p com.example.app "https://example.com/"   # plus App Links verification
adb-link -s "Basket, 2 items" "myapp://basket?items=2"  # save it to your list, then fire it
adb-link                                                # pick a saved link
adb-link -R -c -p com.example.app "myapp://basket"      # record the screen while it opens
adb-link -a -b -c -r -s "Offers" -p com.example.app "https://example.com/?a=1&b=2"   # every option: options first, link last
```

`-a` and `-p` together: the last one wins. `-c` is ignored with `-r`, since nothing is opened. `-r` and `-R` can't be used together.

## What you see

adb-link prints Android's own report, then one line saying what it means:

```
Starting: Intent { act=android.intent.action.VIEW dat=myapp://basket/... pkg=com.example.app }
Status: ok
LaunchState: COLD
Activity: com.example.app/.MainActivity
TotalTime: 241
WaitTime: 243
Complete

Opened in com.example.app/.MainActivity, cold start, 241 ms.
```

| Last line | Meaning |
| --- | --- |
| `Opened in <activity>, cold/warm/hot start, N ms.` | The link started that screen. The time is how long it took to draw. |
| `Opened in <activity>, app was already open (link sent to the running screen).` | That screen was already on top, so Android handed it the link (`onNewIntent`) instead of starting it again. |
| `Android showed the app chooser...` | More than one app handles the link and none is the default. Use `-p` to pick one, or `-r` to see them. |
| `Nothing opened it: no installed app handles this link.` | No intent filter matched. Exit code 1. |

Android hides most of the link in `dat=...` for privacy. The full link is sent; only the printout is shortened.

## Saved links

Keep the links you test often in the [config file](#config-file), one `link=` line each, with an optional short description before ` | `:

```
link=Basket, 2 items | myapp://basket?items=2
link=Logged-out home | myapp://home?guest=1
link=https://example.com/offers/summer
```

Run `adb-link` with no link to pick one. With fzf you type to filter; without it you get a numbered menu:

```
Select a link:
1) Basket, 2 items  myapp://basket?items=2
2) Logged-out home  myapp://home?guest=1
3)                  https://example.com/offers/summer
>
```

The other options still apply to the picked link, so `adb-link -c -r` picks a link and then resolves it.

**To add a link without editing the file,** use `-s` with a description:

```bash
adb-link -s "Basket, 2 items" "myapp://basket?items=2"     # save, then fire it
adb-link -r -s "Basket, 2 items" "myapp://basket?items=2"  # save, only list the handlers
```

- `-s` appends one `link=` line and creates the file if needed. It saves before talking to the device, so the link is kept even if no device is connected.
- A link that is already in the list is not added again. adb-link says so and shows its description.
- The description can't contain ` | ` or start with `"`, `'`, `~` or `$`, since those would be read differently from the file.
- To change or remove a saved link, edit the file. `adb-link -h` prints its path.

## Recording the screen

`-R` records the screen with [adb-record](../adb-record/README.md) while the link opens, so you get a video of the transition:

```bash
adb-link -R "myapp://basket"                         # record, send the link, press Enter to stop
adb-link -R -c -p com.example.app "myapp://basket"   # the same, from a cold start
adb-link -R                                          # pick a saved link, then record it
```

1. With `-c`, the app is force-stopped first, so the video starts with it closed.
2. adb-record starts recording. Once `screenrecord` is running on the device, adb-link waits one more second, so the video shows the screen before the link, then sends it and prints the usual report.
3. Press **Enter** (or **Ctrl+C**) when you've seen enough. adb-record pulls the video to your Mac and deletes it from the device.

**The video's name** comes from the link's saved description, in place of adb-record's `screenrecord` prefix. For a link saved as `Basket, 2 items`, the video is `basket-2-items-<model>-<timestamp>.mp4`. The description is lowercased, and anything other than letters and digits becomes `-`. A description given with `-s` counts too. A link with no description gets adb-record's usual name, `screenrecord-<model>-<timestamp>.mp4`.

**Video settings** (show taps, time limit, where it's saved) come from adb-record's built-in defaults and [config file](../adb-record/README.md#config-file). adb-link has no options of its own for them.

Limits:

- **One device only.** `-R` stops with an error if more than one device is connected, because adb-record would show its own device picker and could record a different device. [Issue #23](https://github.com/chris-sloan/android-tools/issues/23) tracks lifting this.
- **adb-record must be on your PATH.** `install.sh` links it alongside adb-link.
- If you stop the recording before the link is sent, adb-link says so, keeps the video and exits 1. It also exits 1 if nothing opened the link, after saving the video.

## How it works

1. **Picks a device.** One device attached: it's used. More than one: you choose from a list showing model name and serial. With [fzf](../README.md#4-fzf-optional) installed you type to filter; without it you get a numbered menu (or set `ANDROID_TOOLS_NO_FZF=1`). Esc cancels.
2. **Quotes the link for the device.** `adb shell` hands the phone's shell one command line, which splits it again. adb-link wraps the link in single quotes (and escapes any `'` inside), so `&`, `?`, `;`, `#` and spaces reach the app untouched. Typing `adb shell am start -d myapp://a?x=1&y=2` by hand loses everything after `&`.
3. **With `-c`,** runs `am force-stop <package>` so the app starts from nothing.
4. **Sends the link** with `am start -W -a android.intent.action.VIEW -d '<link>' [package]`. `-W` waits until the screen has drawn and reports which activity it was.
5. **Reads the result** and prints the summary line. It checks for an `Error:` line as well as the exit code, because older Android versions exit 0 even when nothing started.

With `-r` it runs `pm query-activities` with the same intent instead, which opens nothing. For an `https` link with a package, it also runs `pm get-app-links <package>`.

## Custom schemes and App Links

- **Custom schemes** (`myapp://`) open whichever app declares that scheme in an intent filter. If two apps declare it, you get the chooser.
- **`https` links** on Android 12 and later open the app directly only if it is a **verified App Link** for that domain (`autoVerify="true"` and a valid `assetlinks.json`). Otherwise they open in the browser. `adb-link -r -p <package> <url>` shows each domain's state: `verified` is what you want; `none` or `legacy_failure` means verification failed.
- **`-b` (BROWSABLE)** matches how a link tapped in a browser, email or chat app arrives. Without it, `am start` also matches intent filters that lack `BROWSABLE`, so a link can open from adb-link and still fail from a web page. Test with `-b` before you call a link done.

## Changing the defaults

The built-in defaults are the block at the top of the script:

```bash
package=""    # app to send links to, e.g. com.example.app (empty = let Android pick)
browsable=0   # 1 = add the BROWSABLE category, like a link tapped on a web page
cold=0        # 1 = force-stop the app first, to test a cold start (needs a package)
links=()      # links to pick from when run with no link. In the config file this
              # is "link", one line per link, with an optional short description:
              # link=Basket with 2 items | myapp://basket?items=2
```

To change them for good, use the config file below. Don't edit the script: your edits get in the way when you update. Command-line options override both for a single run.

## Config file

adb-link reads `~/.config/android-tools/adb-link.conf` after its built-in defaults, or the same path under `$XDG_CONFIG_HOME` if you set it. `adb-link -h` prints the exact path. The file is optional. Updates and `install.sh` never create, change or remove it; only `adb-link -s` adds to it, and only when you ask.

```
# ~/.config/android-tools/adb-link.conf
package=com.example.app
browsable=1
link=Basket, 2 items | myapp://basket?items=2
link=Logged-out home | myapp://home?guest=1
```

- One `NAME=value` per line. Blank lines and lines starting with `#` are skipped. Comments go on their own line, not after a value.
- Names are the ones in the block above, with `link` for `links`. Anything else is an error. `link` can appear any number of times; each line adds one [saved link](#saved-links).
- Quotes around a value are optional. `~/`, `$HOME/` or `${HOME}/` at the start of a value means your home folder. Nothing else is expanded, and the file is never run as a script.
- A bad line stops adb-link with a message naming the file, the line and the setting.
- With `package` set, use `-a` for a run where Android should pick the app.

## Notes and limits

- **Only `VIEW` links.** Push notification payloads and other intents with extras are not covered.
- **The device must be unlocked** for the screen to open. A locked phone may report success while showing the lock screen.
- **Requirements:** `adb` on your PATH and USB debugging turned on for the device.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `adb not found on PATH` | Add `$ANDROID_HOME/platform-tools` to PATH (see the [Toolbox README](../README.md#setup)). |
| `No devices connected` | Run `adb devices`. If it says `unauthorized`, unlock the phone and accept the USB debugging prompt. |
| `Too many arguments` | The link wasn't quoted. Put it in double quotes. |
| `Nothing opened it: no installed app handles this link` | Check the scheme, host and path against the app's `<intent-filter>`. With `-p`, check the app is installed. `adb-link -r` lists what matches. |
| An `https` link opens the browser, not the app | The app isn't a verified App Link for that domain. Run `adb-link -r -p <package> <url>`. |
| `-R needs exactly one connected device for now` | Disconnect the other devices (or stop other emulators) and try again. |
| `-R needs adb-record on PATH` | Run `install.sh` from the Toolbox folder. |
| Works from adb-link, fails when tapped on a web page | The intent filter is missing `android.intent.category.BROWSABLE`. Retry with `-b` to confirm. |

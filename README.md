# pwnfox-for-chromium

**Multi-profile color-coded browser launching for Open Suite.** A
functional port of the Burp Suite extension
[PwnFox For Chromium](https://github.com/PortSwigger/pwnfox-for-chromium)
(which itself ports [PwnFox](https://github.com/yeswehack/PwnFox) to
Chromium-based browsers) to Open Suite's extension API.

pwnfox-for-chromium lets you:

- Set up a Chromium browser to fully work with the suite's proxy in a couple of clicks
- Launch Chromium directly from the suite
- Manage 8 separate Chromium user profiles for ease of multi-account   testing
- Clearly distinguish profiles through unique Chromium themes and  color-coded HTTP traffic in the proxy history
- Rename profiles to keep track of which account is logged in where
- Settings persist between sessions and only have to be configured once
- Works on Linux, macOS and Windows

## What you get

- A **pwnfox for chromium** tab with 8 profile buttons — Blue, Cyan, Green, Yellow, Orange, Red, Pink, Magenta — each launching a browser instance tied to that profile. Each profile uses its own user data directory (`<profiles>/browser-data/<color>`), so cookies, sessions and history stay isolated.
- Every launched browser loads three embedded extensions:
  - a **header extension** that stamps every request with     `X-Pwnfox-Color: <profile>`,
  - a **proxy settings editor** (click its icon in the browser toolbar)   to configure the proxy — scheme, host, port, bypass list, on/off    toggle — preconfigured to the suite's proxy listener,
  - a **theme** that colors the browser window frame with the profile    color, so you always know which window you are in.
- Requests carrying `X-Pwnfox-Color` are highlighted with the matching  color in the proxy history — the exact behavior of the Burp versions.
- Click a profile button to launch; **Ctrl+Click** (⌘+Click on macOS) a  button to rename the profile inline — the name shows on the button and in the browser window title.
- **Settings** at the bottom of the tab: path to the browser executable  and path to the profile data directory, both validated live (green field = valid, red = invalid), both persisted. A **locate suite browser** button finds the suite's bundled browser automatically. 
- All browsers launched by the extension are closed when the extension is unloaded or the suite exits (gracefully first, then forced).

## Requirements

- Open Suite, the **2026-12-18 build or newer** (the extension API first   appears in that build).
- A Chromium-based browser: the suite's own bundled browser (found  automatically), or any Chrome/Chromium/Brave/Edge you have installed.

## Install

1. Download `pwnfox-for-chromium.jar` from Releases 
2. In Open Suite: **Extensions > Installed > Add**, and choose the jar.
3. Open the **pwnfox for chromium** tab and click a color.

Or you can build them yourself as described below 

## Profile data

Browser data lives in `~/.PwnChromiumData` by default (created on first
load, exactly like the original extension). Point the profile data
directory setting somewhere else to keep each engagement's sessions
separate. If you used PwnFox For Chromium with Burp Suite before, the
same directory is reused — your existing profiles carry over.

## Building from source

Open Suite ships a complete JDK 25 (`runtime/bin/javac`), so you need no
other toolchain. The suite's classes are Java 25, so any JDK older than
25 cannot compile against them — use the bundled one, or a JDK 25 of
your own.

### Windows, with the build script

```bat
build.bat "C:\path\to\OpenSuite"
```

or set `OSROOT` once and run it bare:

```bat
set OSROOT=C:\path\to\OpenSuite
build.bat
```

### Linux / macOS, with the build script

```sh
./build.sh /path/to/OpenSuite
```

or set `OSROOT` once and run it bare:

```sh
export OSROOT=/path/to/OpenSuite
./build.sh
```

If your browser downloaded the script rather than running it, mark it
executable first: `chmod +x build.sh`.

### Any platform, manually

From the repository root, `OS` being your Open Suite folder:

```bat
set OS=C:\path\to\OpenSuite
"%OS%\runtime\bin\javac.exe" -cp "%OS%\app\*" -d build src\pwnfox\PwnFox.java
mkdir build\META-INF\services
echo pwnfox.PwnFox> build\META-INF\services\opensuite.core.ToolModule
"%OS%\runtime\bin\jar.exe" --create --file pwnfox-for-chromium.jar -C build .
```

Linux / macOS, with the bundled JDK or any JDK 25+:

```sh
OS=/path/to/OpenSuite
"$OS/runtime/bin/javac" -cp "$OS/app/*" -d build src/pwnfox/PwnFox.java
mkdir -p build/META-INF/services
printf 'pwnfox.PwnFox\n' > build/META-INF/services/opensuite.core.ToolModule
"$OS/runtime/bin/jar" --create --file pwnfox-for-chromium.jar -C build .
```

Then load your `pwnfox-for-chromium.jar` under **Extensions > Installed > Add**.

## How it works

The extension declares its suite tab and keeps everything else to the suite's context. Browsers are launched with `ProcessBuilder` using the same argument set as the original (certificate errors ignored, crash reporting off, sync off, and the rest), a per-profile user data directory, and `--load-extension` pointing at the three materialized browser extensions. Every request the browser makes carries `X-Pwnfox-Color: <profile>`; the extension listens to the suite's message store and, for every entry whose request carries that header, sets the entry's highlight to the profile color before it renders in the proxy history — the same place and colors Burp's PwnFox uses. Browsers started by the extension are tracked, and `shutdown` plus a JVM exit
hook close them all.

## Credits

- [PwnFox For Chromium](https://github.com/PortSwigger/pwnfox-for-chromium) by Maksym Vatsyk (MIT), of which this is a similar
- [PwnFox](https://github.com/yeswehack/PwnFox) by yeswehack, the original Burp Suite extension this whole family descends from.
- Open Suite's Extender APIs panel, which documents the whole extension contract in-app.



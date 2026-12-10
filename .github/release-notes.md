Early alpha. Read *Known gaps* in the README first.

**New in 0.8.16: Live Voice Chat (Beta), and Enki no longer takes over your image files.** You can now talk to Enki's AI out loud. Live Voice is optional and off until you set it up: connect it to OpenAI Realtime, click *Test connection*, then *Save*. *Start voice* only turns on after a successful test and save, and anything Enki does from voice still goes through the same Act safety confirmations as typed requests. Live Voice is marked Beta.

On Windows and macOS, installing Enki no longer registers it as the app for SVG and other image file types, so double-clicking an image opens it in your usual viewer again.

Enki Shield is now version 1.2.11.

**Updates:** Linux builds, and signed auto-update for Windows, work as before: Windows installs on 0.8.11 or later update to 0.8.16 on their own.

**Private windows:** Private windows don't block ads or trackers unless you allow uBlock Origin Lite in Incognito. To turn it on, go to the extensions page, open uBlock Origin Lite's *Details*, and switch on *Allow in Incognito*. While Enki AI setup is still pending, the side panel also offers *Open uBlock settings* as a shortcut.

**Known issue:** video that needs DRM (Netflix, Crunchyroll, Disney+) does not play yet, because the Widevine component is not included. An opt-in download is planned; until then, watch those in another browser.

**Windows** — run `EnkiBrowserSetup-<version>.exe` (it also upgrades older installs, keeping your profile). The Windows installer is now signed, with verified publisher Danilo De Souza. For the first few days SmartScreen may still show a warning, until the signature builds reputation. Without an installer: the `windows-x64.zip` is the same browser, portable; or with Scoop:
`scoop install https://github.com/danilogiles/enki-browser/releases/latest/download/enki-browser.json`

**macOS 12+** — `macos-arm64.dmg` for Apple silicon (M1 and later), `macos-x64.dmg` for Intel. Drag Enki Browser to Applications. Not notarized yet: the first time, open System Settings → Privacy & Security and click *Open Anyway* (README, "macOS").

**Linux (x86_64)** — Ubuntu/Debian: `sudo apt install ./enki-browser_<version>_amd64.deb`. Any distro, no root: extract the `linux-x64.tar.gz` and run `./enki-browser/install.sh`, or in one line:
`curl -fsSL https://raw.githubusercontent.com/danilogiles/enki-browser/main/packaging/linux/get-enki-browser.sh | bash`

Check every download against its `.sha256`. Windows installs update themselves with signed releases; on macOS and Linux, install the new release the same way.

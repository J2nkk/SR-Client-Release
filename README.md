# SR Client

A fast native Krunker client for competitive and custom lobbies. It is a real Windows program, not a browser.

## Download and play
1. Go to **[Releases](../../releases/latest)** and download `SR-Client-x.y.z.zip` (installer, README and undo files).
2. Extract it and run `SR-Client-Setup-x.y.z.exe`. No administrator needed.
3. Press **Login**, sign in to Krunker, paste a lobby invite and press **Join**. Or press **Host game**.

No installer wanted? Take `SR-Client-Portable-x.y.z.zip`, extract it anywhere and run `sr_client.exe`.

**Already on SR?** Press Update when SR offers it. Your settings stay.

## What it does
- **Its own engine**, the same on every graphics card. Measured on an RTX 5080 with a Ryzen 7 9800X3D at 1920x1080: about 36,000 FPS on an empty map and about 28,000 with 7 players. Other PCs get less.
- **Plays like Krunker:** movement, shooting and guns are checked against Krunker's own numbers. Colours, light and fog are compared side by side.
- **Your settings:** import and export Krunker's settings, also for every single weapon.
- **Comp:** host, join, teams, classes, loadout, player list, end screen, mods, weapon skins, kill streaks.
- **Updates itself:** new versions with one click; Krunker's new guns, classes and skins arrive by themselves.
- **Finds good settings** for your PC, with undo.

## Match reports
SR asks once whether it may send a report after each match: FPS, delays, crashes, your PC's parts and settings. They are read with the help of AI to fix slow PCs and crashes. Never sent: chat, account, password, keys you press, files. Your Krunker name only if you choose it. Settings > Client > Send match reports.

## Best experience
Play in Fullscreen (Settings > Display) and turn off NVIDIA Instant Replay (Alt+Z).

## Problems
- **SR does not start:** it says why and writes `SR-engine-problem.txt` into your Downloads.
- **Tearing or a frozen stream picture:** Settings > Client > "A real swap for every picture" on.
- **Does not start after "better settings":** run `SR-undo.bat`.

**Needs:** Windows 10 or 11 and a graphics card with OpenGL 4.5. AMD and Intel cards are new for this engine: please allow reports. The Krunker login window uses Microsoft's WebView2, which almost every PC already has.

SR Client is closed source. This repository only hosts the downloads.

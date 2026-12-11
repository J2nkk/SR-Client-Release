# SR Client

A native Krunker client for competitive and custom lobbies. The game runs as a real desktop program, not inside a browser.

## Download & play
1. Go to **[Releases](../../releases/latest)** and download `SR-Client-Setup-x.y.z.exe`.
2. Run it. SR Client installs for your user (no admin) and starts.
3. Press **Login**, sign in to Krunker, paste a lobby invite and press **Join**.

Prefer no installer? Download `SR-Client-Portable-x.y.z.zip`, unzip anywhere and run `sr_client.exe`.

**Updates:** from 0.74.39 on, SR updates itself (Update/Later popup, installs in the background). Krunker's gun, class and skin values update automatically after Krunker updates.

**Best experience:** play in Fullscreen or Borderless (Settings > Display > Video mode). Turn off NVIDIA Instant Replay (Alt+Z) for the best FPS.

## What's new in 0.74.39
- Looks and works like Krunker: settings window, comp lobby (click a class, then anywhere to play), end screen, Player List, Loadout, Host Game and menu sounds.
- Krunker's sensitivity 1:1 (X/Y/Aim, All or Per Weapon), or cm/360 under Experimental.
- Mods window in game (change mods without leaving), players' equipped weapon and knife skins.
- Auto-update for SR and for Krunker's game values; "Invalid Version" fixes after Krunker updates.

Requirements: Windows 10/11 and a GPU with Vulkan 1.3 (older GPUs use OpenGL 4.5 automatically). The Krunker login window uses Microsoft's WebView2 runtime, which is already installed on almost every PC.

SR Client is closed source. This repository only hosts the downloads.

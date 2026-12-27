# Bifold: a 3DS emulator for iOS, with multiplayer

**English** · [简体中文](README.zh-CN.md)

An iOS app built on [Azahar](https://github.com/azahar-emu/azahar) 2126.2, the official successor to Citra. Azahar does the emulation; Bifold adds what iOS needs:

- a native SwiftUI interface
- Vulkan → Metal rendering (MoltenVK)
- a multi-touch virtual controller, plus game controllers, keyboards and the gyroscope
- JIT support on iOS 17–26
- three ways to play together

> The app's interface is currently in **Simplified Chinese only**; menu names below are given in English with the Chinese label the app shows.
>
> The name deliberately avoids "3DS" and "Nintendo", which are Nintendo trademarks.

## Features

| | |
|---|---|
| Game formats | `.3ds/.cci`, `.cxi`, `.3dsx`, `.elf`, `.app`, `.cia` (installed to the virtual SD card), and Azahar's compressed `.zcci/.zcxi/.z3dsx/.zcia`. Games must be **decrypted**: Azahar no longer runs encrypted games. |
| Graphics | Vulkan (MoltenVK), 1×–6× internal resolution, async shader compilation, disk shader cache, texture filters, several portrait and landscape dual-screen layouts, screen swap |
| Controls | Multi-touch virtual buttons (slide between A/B/X/Y, analog stick, haptics), touch on the bottom screen, MFi/Xbox/PlayStation/Switch controllers, Bluetooth keyboards, gyroscope motion |
| Other | 10 save-state slots, fast-forward, screenshots, the software keyboard applet, game icons and titles, a data folder visible in the Files app |
| **Multiplayer** | ① Joins Azahar rooms, so you can play with Azahar on PC and Android; ② automatic discovery on the same Wi-Fi (Bonjour); ③ your own server: lobby plus dedicated rooms, one-command Docker deployment |
| JIT | Detected at run time in the sideload build; on iOS 26 TXM devices (A15 and newer) it uses the dual-mapped memory of StikDebug's universal script; falls back to the interpreter when JIT is not available |
| Included games | Six free, open-source homebrew games (2048, Anarch, Craftus Reloaded, HexIsoPath, StarCruiser7, Yahtzee3DS; about 2.5 MB in total), playable right after installing |

## Download and install

[Releases](https://github.com/Bifold-Emu/Bifold/releases) has an **unsigned** IPA (the sideload build, with JIT support). iOS will not install an unsigned app: sign it with your own Apple ID or certificate, for example with [SideStore](https://sidestore.io), [AltStore](https://altstore.io) or Sideloadly, or build it yourself on a Mac (see [Building](#building-needs-a-mac)). Apps signed with a free Apple ID have to be re-signed every 7 days.

- The minimum system version is iOS 16, but it has only been tested on iOS 26 (iPhone 14 Pro Max). For 3D games, an A15 or newer device is recommended.
- Every release has a tag of the same name in this repository, and its IPA is built from that tag's source.
- This project does not provide any games, system files or keys. Import games you legally own (see [Importing games](#importing-games)).

### JIT

JIT translates the 3DS's ARM code into native code, usually several times faster than the interpreter.

| How it is installed | JIT | Notes |
|---|---|---|
| Xcode / SideStore / AltStore (development certificate) | ✅ | Enable it with [StikDebug](https://github.com/StephenDev0/StikDebug): in Settings, tap 用 StikDebug 开启 JIT (Enable JIT with StikDebug); the app opens StikDebug with `script-name=universal.js`. iOS 17.4–18 uses the classic mode; iOS 26 on A15 and newer needs the universal script. StikDebug has been reported unstable on iOS 26.4. |
| TrollStore | ✅ | Only on older iOS versions that TrollStore supports. Choose the classic JIT mode. |
| **Enterprise certificate** | ❌ | Enterprise profiles lack `get-task-allow`, so no debugger can attach and only the interpreter runs. Apple's enterprise agreement also forbids public distribution. |
| App Store | ❌ | The App Store does not allow JIT; the `appstore` build compiles it out. |

**Is it playable without JIT?** Yes, even 3D games such as Pokémon Sun:

- Settings › Performance › CPU clock (设置 › 性能 › CPU 频率) defaults to Auto: 50% without JIT, 100% with JIT.
- Measured on an iPhone 14 Pro Max (Pokémon Sun, no JIT, default settings, phone already warm): 18 minutes of walking the overworld averaged 96–106% per minute (100% overall), and a full battle ran at 99–107%, about 30 fps.
- Why 50%: Azahar counts one clock cycle per instruction, so at 100% games get more compute than on real hardware. At 25% the game's loading threads starve and the opening camera cuts freeze for 1–8 seconds; at 50% they don't.
- 100% also runs at full speed now (100.7% over 18 minutes), at the cost of more heat and battery.
- The interpreter got much faster in October 2026: translated code is no longer thrown away on every switch between emulated cores (about 1.6×); VFP floating point runs on the phone's hardware FPU and is decoded at translation time (about 1.4×); tail-call dispatch, block linking, specialized handlers for the most common instruction forms and return-address prediction added roughly another 25–30%.

**Could it go on the App Store?** Apple has allowed emulators since 2024 (guideline 4.7), but an App Store build has no JIT, may not bundle games, BIOS or keys, and must be GPLv3 open source like the rest of the app. GPL and the App Store terms have a long history of conflict, and Azahar's contributors could in theory ask for a takedown. Talk to the Azahar team first.

## Importing games

The app's folder shows up in three places:

- **On the iPhone:** Files › On My iPhone › Bifold.
- **Mac:** connect the phone, then Finder sidebar › the phone › Files tab › Bifold.
- **Windows:** iTunes or the Apple Devices app › File Sharing › Bifold.

Drop files in. When the app opens or comes back to the foreground it handles them:

| What you drop in | What happens |
|---|---|
| Cartridge and program files (`.3ds`, `.cci`, `.cxi`, `.3dsx`, …) in the top folder | Moved into `Games`; they appear in the library |
| `.cia` / `.zcia`, in the top folder or anywhere under `Games` | Installed to the emulated SD card. On success the file moves to `Games/已安装的 CIA` (installed CIAs; Settings can delete it instead); on failure it moves to `Games/安装失败` (failed) with the reason |

You can also tap **+** in the library, or use "Open with Bifold" from another app. Files still being copied (changed in the last 3 seconds) wait for the next scan, and nothing is installed while a game is running.

**Updates and DLC:** install their `.cia` files, in any order. Updates (`0004000E…`) are applied automatically when the base game starts, whether the base game is an installed CIA or a cartridge file; DLC (`0004008C…`) is read by the game while it runs. The library shows the base game with "Update v1.2.0 · DLC" under its icon.

**Encrypted CIAs cannot be installed.** Azahar only accepts decrypted content and Bifold says so. Bifold has no built-in keys, and imported keys cannot be used to install encrypted CIAs either. Dump decrypted CIAs from your own 3DS (for example with GodMode9).

## Multiplayer

Multiplayer emulates the 3DS's **local wireless** (for example Pokémon trading and battles, or Monster Hunter's gathering hall). Everyone runs the same game and version and chooses local/nearby play in the game.

1. **Same Wi-Fi** (simplest): one player creates a room under Multiplayer › Create room (联机 › 创建房间); the others tap it in the LAN (局域网) tab. A host's personal hotspot works too.
2. **Direct:** enter the host's IP and port (24872 by default). Over the internet the host's router must forward the UDP port to their phone; option 3 is easier.
3. **Your own server:** on a VPS, `cd Server && docker compose up -d --build`, then set the lobby address `http://your-server:5000` in Settings. The public lobby lists every public room, including rooms opened by Azahar on PC and Android. See [Server/README.md](Server/README.md) (in Chinese).

The protocol is Azahar's `network_version 4`, compatible with Azahar desktop and Android builds of the same protocol version.

## System files and keys

Some games need system files dumped from **your own** 3DS (`aes_keys.txt`, shared fonts, system archives and so on). Import them in Settings › Console & system files (设置 › 主机与系统文件), or put them in `Bifold/Azahar/sysdata/` with the Files app. This project neither provides nor downloads any system files or games.

No build of Bifold includes Azahar's built-in AES keys (`ENABLE_BUILTIN_KEYBLOB=OFF`). Decrypted games don't need keys. Keys are needed for local play with devices that have keys (such as Azahar on PC), amiibo, download play, Mii QR codes and some games' network features. You can dump `aes_keys.txt` from your own 3DS with GodMode9's DumpKeys script and import it; the app explains how in Simplified Chinese, Traditional Chinese, Japanese and English. Two Bifold installs without keys can play together: a full Pokémon Sun link battle between two keyless iPhones completed.

## Building (needs a Mac)

Requires Xcode 16+ and `brew install cmake ninja xcodegen`.

```bash
./scripts/bootstrap.sh                          # fetch Azahar 2126.2 + submodules (~1.5 GB) and apply the patches
./scripts/build-core-ios.sh                     # device: build/ios-sideload/lib/libAzaharCore.a + MoltenVK
./scripts/build-core-ios.sh --sdk simulator     # simulator: build/ios-sim-sideload/… (Apple silicon Macs)
xcodegen generate                               # creates Bifold.xcodeproj
open Bifold.xcodeproj
```

**Device:** choose your Team in Xcode, change the bundle ID to your own, and run.

**Simulator:** run on any iPhone simulator (arm64 only, so Apple silicon Macs). The simulator build uses the **software renderer**, because the simulator's Metal driver lacks the texel buffers MoltenVK needs and creating the Vulkan renderer crashes in `MTLSimDriver`. It is good for UI and multiplayer work, not for 3D games. `Core/tests/elf/paint.elf` draws color bars; put it in Bifold › Games to see output. `scripts/tools/mkcia.py` packs such test programs into unencrypted test CIAs (base, update, DLC) for testing installation.

For an App Store build, run `./scripts/build-core-ios.sh --flavor appstore` and archive the `Bifold-AppStore` scheme.

### Layout

```
Core/        C++ frontend layer (AzaharCore C API): session, input, config, multiplayer, JIT detection, host tests
  include/AzaharCore.h   the C interface Swift imports directly
App/         SwiftUI app (library, game screen, virtual controller, multiplayer, settings)
patches/     iOS patches for Azahar, dynarmic and oaknut
scripts/     bootstrap.sh, build-core-ios.sh, run-host-tests.sh
Server/      self-hosted lobby (Python) + dedicated room (azahar-room) + docker-compose
project.yml  XcodeGen project spec
```

## Testing status

The Chinese README has the detailed log. In short:

**Verified:**

- On Linux: the C++ frontend builds against the real Azahar 2126.2 core, and the integration tests in `scripts/run-host-tests.sh` pass (boot, input, software rendering, CIA install with updates and DLC, rejection of encrypted CIAs, save states without leaks, joining an official `azahar-room`, lobby registration). The six included homebrew games each draw frames.
- On the iOS simulator: the full core builds; the library, test rendering, CIA import and room hosting with Bonjour work.
- On two iPhone 14 Pro Max (iOS 26): Vulkan rendering at 120 Hz; the interpreter and the debugger-script JIT; automatic CIA import; a dynarmic crash fixed (stale return-stack buffer after a mid-run cache flush) and three save-state memory problems fixed.
- With a real game (the developer's own dump of Pokémon Sun): many hours of play across several sessions, including about 3.5 hours in one process and a 1 h 47 min run without JIT at 3× fast-forward, with in-game saves, battles and dozens of save states, without crashes.
- The self-hosted server: both Docker images (lobby and dedicated room) build from a fresh clone and run, and the room shows up in the lobby (2026-12-27, Docker on a Mac).
- Multiplayer between two iPhones: LAN discovery, joining, chat, a full Pokémon Sun link battle (with and without keys), lobby rooms, and local wireless (UDS) homebrew play over Wi-Fi only (Yahtzee3DS rounds; HexIsoPath turns in both directions, with pixel-identical boards on both phones).

**Not verified yet:**

- Compatibility with more commercial games.
- Multiplayer across the internet (through NAT).
- Drag-and-drop through the Finder, iTunes or Files app UI (only simulated by writing files directly).
- Real game updates and DLC (only tested with generated test CIAs).
- The real StikDebug (only emulated with `scripts/jit/jitd.py`, which follows the same protocol).

## License

**GNU GPL version 3 or later** (GPL-3.0-or-later, see `LICENSE.txt`). If you distribute a built app (including an IPA), you must also provide the complete corresponding source.

- Why GPLv3: most of Azahar 2126.2 is "GPLv2 or any later version", but some files (such as `src/core/core.cpp`) are "GPLv3 or any later version", and Azahar as a whole is GPL-3.0; the app also links Apache-2.0 MoltenVK, which is compatible with GPLv3 but not GPLv2. Bifold's own code is also released under GPL-3.0-or-later.
- Third-party libraries and their licenses are listed in `THIRD_PARTY_NOTICES.md`, with full texts in `App/Licenses/` and in the app under Settings › About Bifold › Open-source licenses (设置 › 关于 Bifold › 开源许可). SoundTouch and OpenAL Soft are LGPL and statically linked; since the whole app is GPL, you can get all of the source to rebuild and relink.
- This repository contains only Bifold's code and patches for Azahar and its submodules (`patches/`). `scripts/bootstrap.sh` downloads Azahar at a pinned version and applies the patches, so the source of an app version is this repository at the same commit plus the Azahar version named in bootstrap.
- The six included homebrew games (`App/Bundled/`) are published by their authors under open licenses and shipped unchanged: 2048 (MIT), Anarch (CC0), Craftus Reloaded (MIT; textures by XSSheep, CC BY-SA), HexIsoPath (MIT), StarCruiser7 (MIT), Yahtzee3DS (GPL-3.0). Authors, license texts and source links are in `App/Bundled/catalog.json` and `App/Bundled/licenses/`, and in the app under Settings › Included homebrew games (设置 › 预置自制游戏). Apart from these, the project does not include or download any games, system firmware or keys.
- Nintendo 3DS is a trademark of Nintendo. This project is not affiliated with, authorized or endorsed by Nintendo.

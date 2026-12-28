# Hungry Dragon 5.7 — PortMaster Port (beta, unofficial)

Running the Android version of Hungry Dragon on a Linux aarch64 handheld using the [portmaster-unity](https://github.com/wild1walker/portmaster-unity) runtime: the game's native libraries are loaded directly (so-loader), without an Android emulator.

> This port is not affiliated with Ubisoft. The repo and releases **do not contain game files**.
> You must provide your own APK.

## Status

| Page | Description |
|---|---|
| Tested Device | Anbernic RG35XXH, muOS |
| Menus and gameplay | Running, around 30 fps |
| Sound | Running |
| Graphics | Level 2 (the game's limit on this device) |
| RAM | Around 610 MB used out of 1 GB |
| Ads | Not available |
| Online features (login, events, purchases) | Not tested / may not work |
| Other devices and CFW | Not tested |

## Requirements

- Handheld aarch64 (64-bit ARM) with PortMaster
- Hungry Dragon APK 5.7 with `lib/arm64-v8a` (if split APK, merge it first)
- Wi-Fi during first play (the game downloads additional content, approximately 100 MB)

## How to install

1. Download `hungrydragon.zip` from the **Releases** page.
2. Extract it to the `ports/` folder.
3. Copy the APK to `ports/hungrydragon/gamedata/`.
4. Run **HungryDragon** from the Ports menu.

On first run, the library is loaded from the APK to `lib/` and the APK is moved to
`base.apk`. Ensure sufficient free space on your SD card.

## Controls

| Buttons | Functions |
|---|---|
| Left stick | Dragon direction (main mode) / Cursor (cursor mode) |
| A, B, L1, R1 | Boost, hold while moving (main mode) |
| Start | Pause (main mode) |
| Select | Change cursor mode / main mode |
| A (cursor mode) | Tap / click |
| Select + Start | Exit |

The game starts in cursor mode. Press **Select** to switch to main mode.

## Settings (`port.env`)

| Options | Functions |
|---|---|
| `UA_TOUCHMAP` | Touch position for each button (fraction of screen width/height) |
| `UA_STICK_HOLD` | `0` stops when the stick is released (default), `1` continues |
| `UA_FPS` | FPS recording interval to the log |
| `PKD_SHOTS` | `1` for automatic screenshots during debugging |
| `PKD_FACE_SWAP` | Swap A/B and X/Y buttons (`auto`, `0`, `1`) |

## If there are problems

| Symptoms | What to try |
|---|---|
| "Port file incomplete" | Use zip from Releases, not `.src.zip` |
| APK rejected during setup | Make sure version 5.7 and contains `arm64-v8a` |
| Slow loading at the start | Turn on Wi-Fi and wait for the content to download |
| Touch feels stuck | Press Select twice |
| Crash | Report via Issues with `log.txt` |

Check `log.txt` before uploading it, and do not attach game files.

## Build it yourself

1. Fork this repo (and submodules).
2. Ensure `ports/hungrydragon.src.zip` and `ua-patch*.diff` exist.
3. Go to **Actions → Build ua_host (arm64) + port wrapper → Run workflow**.
4. Download the `port-zips` artifact.

### Patch runtime

| File | Contents |
|---|---|
| `ua-patch.diff`, `ua-patch2.diff` | Initial patch of this fork |
| `ua-patch3.diff` | `FGOLNative` stub (device info) |
| `ua-patch4.diff` | IronSource bridge stub (disabled ads) |
| `ua-patch5.diff` | Handing activity to `libubiservices` (fixes menu crash) |
| `ua-patch6.diff` | `UA_STICK_HOLD` option |

## Credits and licenses

- Runtime: [wild1walker/portmaster-unity](https://github.com/wild1walker/portmaster-unity)
- PortMaster and its community
- Third-party component licenses are in the `licenses/` folder
- Hungry Dragon and its assets belong to Ubisoft
 
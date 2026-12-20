# Silver Palace — Camera Fade Fix (macOS / PlayCover)

[English](#english) | [繁體中文](README_ZH-TW.md)

<!-- PUBLIC-SCOPE:START -->
## Public compatibility scope

This block is mirrored to the public compatibility page. Keep it factual and free of implementation details.

- Platform: macOS on Apple Silicon (M-series) Macs, running the iOS game through PlayCover.
- Game: Silver Palace, international client version `1.0.2`.
- Verified: in the observed scenes, other characters and all NPCs no longer fade out or turn translucent when the camera moves close; they stay fully opaque. The player character is not affected because it does not fade in this game.
- Not verified or not covered: all skill sequences, all boss encounters, all UI scenes, objects and scenery, and client versions other than `1.0.2`.
- Scope of change: local visual presentation only. No game binary, no artwork, no cheats, no competitive advantage. Single-player use only, and only where permitted by the game's terms of service.
<!-- PUBLIC-SCOPE:END -->

<a id="english"></a>

## English

This is a camera-presentation fix for the PlayCover build of Silver Palace on macOS. In this game the character you control does not fade out — but **other characters and all NPCs do** when the camera moves close. This fix keeps those characters visible instead of fading out or turning translucent.

It only changes local visual presentation — it does not modify the game binary, your account, or any online data, and it includes no automatic installer. You make backups and place the file manually according to the instructions below.

![In-game preview](assets/preview.jpg)

### Compatibility

| Item | Details |
| --- | --- |
| Runtime | macOS + PlayCover (Apple Silicon / arm64) |
| Game client | Silver Palace, international (iOS) `1.0.2` |
| Bundle ID | `com.elementagames.silverpalace.apple` |
| Current release | `GLOBAL-SilverPalace-1.0.2-r1-mac-playcover` |

This fix is tied to client version `1.0.2`. A game update that changes the affected resources will make it stop working; a rebuilt fix will be required for the new version. Do not mix files from different versions.

### What it covers

Verified working:

- Other characters and all NPCs stay opaque at close camera angles in the observed scenes;
- The game launches and runs normally after applying the fix.

Not individually verified or not covered:

- All skill sequences, all boss encounters, all UI scenes;
- Objects and scenery;
- Other client versions.

**Note on the player character:** the character you control does not fade out in this game, so there is nothing to fix for it. This patch targets the other characters and NPCs that do fade.

### Package contents

A single ZIP. Extract it to a path **without spaces or non-ASCII characters**, e.g. `~/silver-palace-patch/`:

```text
README.md            # this file (English)
README_ZH-TW.md      # Traditional Chinese guide
pakchunk0-antifade-mac_P.pak   # the visual fix
restore.sh           # one-click restore script
```

| File | Purpose |
| --- | --- |
| `pakchunk0-antifade-mac_P.pak` | The visual fix; placed into the game's resource folder |
| `restore.sh` | Removes the fix and verifies the original file is intact |

### Path notes

In the paths below, `/Users/<username>/` means the current macOS login user's home directory. `<username>` is a placeholder — replace it with your actual local username. This document contains no specific account or machine name.

```text
Game resource folder:
/Users/<username>/Library/Containers/io.playcover.PlayCover/Applications/com.elementagames.silverpalace.apple.app/cookeddata/silverpalace/content/paks/
```

### Installation

1. Fully quit Silver Palace and PlayCover (make sure the game process is not running).
2. Download the patch ZIP and extract it, e.g. to `~/silver-palace-patch/`.
3. Back up the current contents of the game resource folder (a backup of the original file is also included in this package).
4. Copy `pakchunk0-antifade-mac_P.pak` into the **game resource folder**:
   `.../com.elementagames.silverpalace.apple.app/cookeddata/silverpalace/content/paks/`
   > This is a new file. It does not overwrite any existing file, and it does not touch the game's hot-update resources.
5. Launch the game by **clicking its icon in the PlayCover GUI**.
6. Approach an NPC or another character and move the camera close to confirm the fade-out is gone.

If your directory structure does not match, or your client is not `1.0.2`, stop here.

### Uninstall

1. Fully quit the game and PlayCover.
2. Run the included restore script:
   ```bash
   zsh ~/silver-palace-patch/restore.sh
   ```
   Or delete `pakchunk0-antifade-mac_P.pak` from the game resource folder manually.
3. Restart the game to return to the original behavior.

The fix never modifies the game binary or hot-update resources — removing the file returns you to the unpatched state.

### Integrity check

The current SHA-256 of the downloadable ZIP is published in the official manifest and the release notes. Verify the ZIP against the published value before placing the file.

- Official manifest: https://download.nocharacterfade.top/manifest.json
- Official site: https://nocharacterfade.top/

### Notes

- This fix only applies to the version combination described above. A game update that changes the affected resources invalidates it and requires a rebuild.
- If you encounter rendering glitches, crashes, or character display issues, remove the fix first to confirm whether it is the cause.
- Using third-party fixes may violate the game's terms of service; assess the account risk yourself.
- User directories use a `<username>` placeholder — no specific account or machine name is included. No auto-execution script is provided, and the game binary is never modified.

### Links

- Official site: https://nocharacterfade.top/

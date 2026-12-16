# The Rising Crescent 1.0.1

**[Download The Rising Crescent for Windows x64](https://github.com/wlord164/The-Rising-Crescent-TRC-/releases/latest/download/The-Rising-Crescent.exe)** · 547 KB

Choose one of 119 countries on 1 January 1930. Lead a government or enter the opposition, face the aftermath of the 1929 crash, and follow major events through illustrated cards and newspaper articles.

### Install and play

1. Put **The-Rising-Crescent.exe** in its own writable folder outside your Steam game. Allow **6 GB free** for installation. You need your own **Geoplanetical 1.2.6, Steam build 27445685**, on Windows x64 with .NET Framework 4.8.
2. Open the launcher and select **Install**. It finds Steam, downloads about **434 MB** once, verifies the original game files and builds a separate installation. If detection fails, use **Options → Choose game folder**.
3. Select **Play**. Keep the launcher beside **TRC Files** and use the same launcher next time.

The EXE is the only file you need to download yourself. The launcher handles the .trc data file. You can ignore GitHub’s source archives. No separate Node.js installation or terminal commands are needed.

### What changed

- A new launcher with the TRC flag artwork, automatic Steam detection and file verification.
- The original loading tips, percentage and progress bar remain over the full-width flag background. Windows reduced motion suppresses moving CRT effects.
- Removed the old economy label from player-facing text. Gameplay rules and the save format are unchanged.

### Maintenance and saves

- **Repair** restores missing or damaged game files using your original Steam files and a verified cache.
- **Update** appears when a newer compatible stable package is available on this repository. The launcher installs it separately before switching versions. Allow another 5 GB of space.
- **Options → Uninstall** removes installed game files and keeps your profile.
- **Moving from 1.0** — install in a fresh folder. Start the game once and close it. To continue a compatible campaign, copy a separate save from the old `Profile/Data/trc-m5-v67/saves` into the same subfolder under **Options → Open profile**. Keep the original and use **Save As**. Older save schemas cannot be converted.

### Verify the launcher

This Windows launcher is unsigned. Download only from this repository. Its SHA-256 is `2eed72b6c9391adaae2fea9a730a02f1a48b79046e9e6ffe1a07362544e7d764`.

# The Rising Crescent 1.0

Choose one of 119 countries on 1 January 1930. Read your national briefing, take office or lead the opposition, and guide your country through the aftermath of the 1929 crash. The campaign features 2,478 portraits and 23 illustrated events with music and linked newspaper articles.

**[Download TRC 1.0 for Windows x64](https://github.com/wlord164/The-Rising-Crescent-TRC-/releases/download/v1.0/TRC-1.0-27445685-Windows-x64.zip)**

### Requirements

- Your own clean copy of Geoplanetical 1.2.6, Steam build **27445685**. Setup checks the exact game files. Other builds and extra files in the source folder can prevent installation.
- [Node.js 24.22.1 for Windows x64](https://nodejs.org/dist/v24.22.1/), the tested version.
- A new writable folder separate from the original game and the extracted kit. Leave enough room for a second game copy during repairs.

### Install and play

1. Download **TRC-1.0-27445685-Windows-x64.zip** from Assets. GitHub’s automatic source archives contain the project page and media.
2. Extract the entire ZIP. Open PowerShell in the extracted folder containing `setup.cjs`.
3. Run the following commands, replacing the example paths with your own. Put the new destination first and the clean game folder second.

```powershell
node .\setup.cjs install "D:\Games\TRC 1.0" "D:\SteamLibrary\steamapps\common\Geoplanetical"
node "D:\Games\TRC 1.0\play.cjs"
```

4. Choose **New Game** and select a country and role. Use the second command for future launches.

### Campaigns and recovery

Start a new campaign. Keep older saves with their original game version. TRC stores your new profile in the destination folder. Keep the extracted kit for repairs and see `Guide.md` for repair, removal and recovery instructions. External mods are disabled in this edition.

### Changes for Geoplanetical 1.2.6

- Integrated the wage hotfix while preserving regional economic rules.
- Fixed startup, market settlement, route lookup and late-game treaty issues.
- Corrected volcanic ash rendering and refreshed attendance in open trade congresses.
- Updated English and French loading screens and improved Continue and Load behavior.

Tested on one Windows x64 PC, including a fresh offline installation, campaign progression, saving and reopening.

### ZIP SHA-256

`7f84f3f4c063663ebd78c6e27f52c0a5e70f26b3132e459b211cd687f8094dc2`

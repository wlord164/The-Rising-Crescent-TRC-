# The Rising Crescent 1.0.2

**1 January 1930 · 119 playable countries · Windows x64**

[Download the launcher](https://github.com/wlord164/The-Rising-Crescent-TRC-/releases/latest/download/The-Rising-Crescent.exe) from the [official release](https://github.com/wlord164/The-Rising-Crescent-TRC-/releases/latest). Check that it lists **1.0.2 for Geoplanetical 1.2.8, Steam build 27532959** before upgrading. Windows requires .NET Framework 4.8. Allow 6 GB of free space for installation and another 5 GB during updates.

## What changed in 1.0.2

Major events load artwork and sound on demand. Support orders update after settlement. This release also fixes a Legislation dialog error during role changes and removes a duplicate portrait record from reloaded saves. See the [changelog](CHANGELOG.md) for details.

## Install

1. Put **The-Rising-Crescent.exe** in a writable local folder outside the Steam game. Windows may identify the unsigned launcher as an unknown publisher. Compare its SHA-256 with the official release.
2. Open it and select **Install**. It finds the original game, downloads **TRC-1.0.2-Windows-x64.trc** and checks the files. If needed, select **Options → Choose game folder** and locate the folder containing Geoplanetical.exe. Keep your Steam game intact.
3. Select **Play**. Keep **TRC Files** beside the launcher. TRC uses a separate profile with external mods disabled. You need internet for installation and updates. The launcher handles the package and runtime for you.

## Update from public 1.0 or 1.0.1

Close the game. Use **Options → Open profile** and back up the entire profile, including **Data/trc-m5-v67/saves**, outside the installation. Keep the backup unchanged.

1. Use **Options → Update launcher** and approve the replacement. The launcher keeps a backup in **TRC Files**. Close and reopen **The-Rising-Crescent.exe**.
2. Choose **Update game** to install TRC. You may see the button without an announcement in the old launcher. The new launcher checks when opened and shows **TRC update available** and **Launcher update available** separately, with the installed and available versions. You can also use **Options → Check for updates**.
3. If the update is unavailable, check the release page. You can download the current launcher and replace only the EXE in a public 1.0 or 1.0.1 folder when the game and launcher are closed. If a folder already contains an earlier preview called **1.0.1**, use a separate empty folder. Equal version numbers cannot distinguish those editions.

## Saves and recovery

Use a copy of a released TRC 1.0 or 1.0.1 campaign with save schema 67 and politics revision 61. For a fresh installation, launch once, close the game, then copy a saved game into the corresponding saves folder. Use **Load** followed by **Save As** in a new slot. Check your role, date, pending proposals and finances before continuing. When a policy was absent in 1.0 its initial value comes from the updated catalogue. Keep the original save. Earlier schemas, vanilla games and other mods are unsupported.

**Repair** checks managed files against the cached or downloaded package and the required Steam build. If Steam differs, stop and check the release requirements. If recovery fails, keep the old folder and profile, use a clean installation with the supported game and restore only compatible copies. For a failed launcher replacement, close it and restore the matching launcher backup from **TRC Files**. A launcher backup alone cannot downgrade a game or save.

**Options → Uninstall** removes managed game files and leaves the profile. Back up any personal files first.

## The world in January 1930

The wealth of Assyria’s early industries financed the establishment of two dominions across the Atlantic, Ashuriyah in the north and Kar-Ashur in the south. African merchants and seafarers also crossed the Atlantic. Their settlements gave rise to the kingdoms of Kitala and Kalunga. In 1925, a dispute over convoy inspections and port privileges nearly brought Kalunga and the Dominion of Kar-Ashur to war.

Closer to home, Assyria’s victory over Persia in 1882 secured its position in the Middle East. The Armenian crown has long relied on Assyrian protection against Persia. The political concessions made in return have earned the enmity of Armenian nationalists, who now demand independence and the annexation of Trebizond. In neighboring Phoenicia, republican and socialist militants have begun a campaign to overthrow the government.

Great Britain emerged from the Great Continental War with its naval and financial supremacy intact, yet until last year it possessed no territory overseas. In the financial crisis of 1929, Iberia sold Bermuda to Britain. The sale gave the British a foothold in the Atlantic and provoked demands in Iberia for the island’s recovery.

### Continental Europe

Germany emerged from the Great Continental War as the leading military power in Europe. On its eastern frontier, however, uprisings aligned with Poland and the establishment of the Prussian Republic cost Germany part of its territory. Disputes with Poland, Prussia and Saxony remain unresolved.

France lost its southern provinces to the Occitanian Federal Republic. Russia, weakened by the war, retained considerable influence over the Kingdom of Belarus but lost Ukraine, where a socialist republic took power.

### Asia and the Pacific

Persia’s rivalry with Assyria continues in the west. Further east, China, Japan and Magadha compete for influence. In Borneo, two governments are fighting a civil war. Across the Pacific, the Confederate Nation of Polynesia and the Republic of Polynesia each claim the right to govern the islands.

## Playing The Rising Crescent

Each country opens with a national briefing. The office held by the player determines which records they can consult and which decisions they can take. A party leader may oppose a government policy without having the authority to reverse it.

The campaign begins in the aftermath of the 1929 crash. Each of the 119 currencies has its own opening exchange rate. Select the currency in the top bar to change how amounts are displayed.

Major events appear as illustrated cards with their own musical arrangements. Selecting the title opens the corresponding newspaper article.

In a new campaign, historic disputes and partnerships affect relations over time. Russia and Ukraine begin under mutual trade embargoes, as do Assyria and Persia. Six other rivalries start with targeted export restrictions. A negotiated crisis settlement can end a rivalry and release its opening restrictions. A ceasefire alone does not erase the dispute.

Open **Puppet** to see dependencies or **Bloc** to choose **Found a bloc**. Pick a name, choose compatible charter terms and invite signatories. Search by member country or press **J** to see the blocs map. New campaigns have nine opening blocs. Existing saves keep their memberships and diplomatic history. Twaddle opens on 1 January 2008.

## National Ambitions

Each of the 119 starting countries has its own priorities. Governments weigh these against public support, the state of the economy and the risks of confrontation. A country with a territorial claim may spend years on recovery or accept a settlement.

Germany can propose a common budget and shared institutions with Bavaria and Saxony. A federal charter requires approval at home and in the member states. The members can withhold consent, and a recession can delay accession.

Russia can negotiate a charter with Belarus and Mongolia. A record of cooperation can build support for closer ties. Their governments can reject an offer or agree to local self-government and oppose full integration later. Incorporating Mongolia opens the possibility of Russian intervention in Manchuria, where Japan has undertaken to defend the kingdom.

Subject governments can seek independence when they have domestic backing. A negotiated change of government or status is separate from a party uprising. The Phoenician Revolution card requires a successful player-led uprising by an eligible party.

Existing campaigns retain their agreements, repairs and previous decisions. Start a new campaign for the revised opening conditions.

## Release information

Renamed countries keep their official name visible below the custom name. Debt repayment amounts now match the final quote on the confirmation button. In a German Empire campaign, maximum pretrial detention changed from 24 to 23.75 months. The confirmation and vote showed the exact value. The new limit and the rural road speed limit survived saving, reloading and the next day. These checks cover specific campaigns and settings. Keep your original save.

See [issue #1](https://github.com/wlord164/The-Rising-Crescent-TRC-/issues/1) for the original report about values disappearing during law review.

- [TRC release notes](CHANGELOG.md)
- [Suggest a change](https://github.com/wlord164/The-Rising-Crescent-TRC-/issues/new?template=suggestion.md)
- [Report a bug](https://github.com/wlord164/The-Rising-Crescent-TRC-/issues/new?template=bug-report.md)

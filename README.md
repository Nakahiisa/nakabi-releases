<p align="center">
  <img src="docs/banner.png" alt="NakABI Tactical HUB" width="100%">
</p>

<p align="center">
  <b>English</b> · <a href="README.fr.md">Français</a>
</p>

<p align="center">
  <a href="https://github.com/Nakahiisa/nakabi-releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/Nakahiisa/nakabi-releases?label=version&color=9b7bff&labelColor=1a1230"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Windows-10%20%2F%2011-9b7bff?labelColor=1a1230">
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-f0b050?labelColor=1a1230">
  <img alt="Offline" src="https://img.shields.io/badge/mode-offline-4ade80?labelColor=1a1230">
  <img alt="EN / FR" src="https://img.shields.io/badge/languages-EN%20%7C%20FR-9b7bff?labelColor=1a1230">
</p>

<p align="center">
  <b>The operator terminal for <i>Arena Breakout: Infinite</i></b><br>
  Compare weapons, ammo and armor, simulate a matchup, roll a random loadout,
  and track your missions, keys and earnings, all without an internet connection.
</p>

<p align="center">
  <img src="docs/screenshots/en/home.png" alt="NakABI Tactical HUB home screen" width="900">
</p>

---

## Download

1. Open the [**Releases**](https://github.com/Nakahiisa/nakabi-releases/releases/latest) page.
2. Download the Windows installer (`.exe` or `.msi`) from the latest version.
3. Run it: the app installs and opens.

> If Windows SmartScreen shows a warning on first launch, click **More info**, then **Run anyway**.

Later versions are offered **automatically** inside the app, so you don't need to come back here.

---

## Preview

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/en/weapons.png" alt="Weapon comparison"><br><sub><b>Weapons</b> · compare up to 4 weapons with a radar chart</sub></td>
    <td width="50%"><img src="docs/screenshots/en/matchup.png" alt="Weapon and ammo versus armor"><br><sub><b>Matchup</b> · does this ammo penetrate that armor?</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/en/ammo.png" alt="Ammo comparison"><br><sub><b>Ammo</b> · penetration, damage, velocity</sub></td>
    <td width="50%"><img src="docs/screenshots/en/armor.png" alt="Armor comparison"><br><sub><b>Armor</b> · helmets, body armor, armored rigs</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/en/gear.png" alt="Gear and backpacks"><br><sub><b>Gear</b> · backpacks, chest rigs and slot layout</sub></td>
    <td width="50%"><img src="docs/screenshots/en/randomizer.png" alt="Randomizer"><br><sub><b>Randomizer</b> · random weapons, target loot and maps</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/en/missions.png" alt="Season 7 missions"><br><sub><b>Missions</b> · season 7 progress tracking</sub></td>
    <td width="50%"><img src="docs/screenshots/en/keys.png" alt="Key tracking"><br><sub><b>Keys</b> · openings and red items</sub></td>
  </tr>
</table>

---

## Features

| Module | What it does |
| --- | --- |
| **Weapons** | 81 weapons with search, type filter, sorting and favorites. Compare 2 to 4 weapons side by side: numbers table, best values highlighted in green, and a radar chart. |
| **Ammo** | 74 ammo types with penetration level, damage, armor damage and velocity. Same comparison view as weapons. |
| **Armor** | 87 pieces of protection (helmets, body armor, armored rigs): tier, durability, weight, penalties and covered zones. |
| **Gear** | Backpacks, chest rigs and armored rigs, with their slot layout. |
| **Matchup** | Pick a weapon and an armor: every compatible ammo type is ranked from "penetrates, damage retained" to "reduced chance to penetrate". |
| **Randomizer** | Random weapon rolls by category (with history), plus target loot and map rolls. |
| **Missions** | Season 7 missions by chapter, with search and progress tracking. |
| **Raids** | Raid journal: map, difficulty, Koens earned and history. |
| **Keys** | Track remaining uses, openings and red items found, by difficulty and by map. |
| **My money** | Record your Koens balance and follow how it evolves. |
| **Account & backup** | Multiple operator profiles, automatic backups, JSON export and import. |

> The numbers above match the data from 28/11/2026.

---

## Customization

Four color themes, switchable in one click from the header, and a full interface in **English** or **French**.

<p align="center">
  <img src="docs/screenshots/en/themes.png" alt="The four themes: violet, red, glacier, black and gold" width="720">
</p>

---

## Your data stays with you

- The app works **offline**: no account to create, nothing is sent anywhere.
- Your favorites, missions, keys, rolls and money are stored **on your device**.
- You can export everything as JSON at any time (**Account & backup** module), and the app also keeps automatic backups on its own.

## Data sources

Weapons, armor and ammo come from a **manual in-game survey**. The other data relies on public sources, credited in the app footer: ABI Builder (armored rigs, chest rigs, missions), ABI Database (backpacks), QRTS and ABI Wiki (keys).

Official in-game notes remain the reference: when in doubt, trust what the game displays.

---

<details>
<summary><b>For developers</b></summary>

<br>

- **App**: [Tauri 2](https://tauri.app) (Rust) with a static HTML, CSS and JavaScript interface, no framework (`dist/`).
- **Data**: it is generated from the Excel workbook in the `Données/` folder. After editing it, run `maj-donnees.bat` (or `node build-data.mjs`, Node 18+ is enough). Nothing is written if the workbook contains an error.
- **Releasing**: `publier.bat` prepares the version, then the signed files are published to the Releases. The version number must always be higher than the previous one, otherwise already-installed apps won't offer the update.

</details>

---

<p align="center">
  <sub>Unofficial fan project, not affiliated with the publishers of <i>Arena Breakout: Infinite</i>.<br>
  Game names, trademarks and content belong to their respective owners.</sub>
</p>

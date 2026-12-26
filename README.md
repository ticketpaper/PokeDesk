<p align="center"><img src="images/banner.gif" alt="PokéDesk" width="800"></p>

<p align="center"><b>Pokémon drop by your desktop. Say hi, and you are friends.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-black?style=flat-square&logo=apple" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%7C%20Intel-universal-blue?style=flat-square" alt="Universal">
  <img src="https://img.shields.io/badge/Homebrew-cask-FBB040?style=flat-square&logo=homebrew&logoColor=white" alt="Homebrew">
  <img src="https://img.shields.io/badge/version-1.2.2-brightgreen?style=flat-square" alt="Version 1.2.2">
  <img src="https://img.shields.io/badge/license-non--commercial-lightgrey?style=flat-square" alt="Non-commercial">
</p>

<p align="center"><b>English</b> | <a href="README.ko.md">한국어</a> | <a href="README.ja.md">日本語</a></p>

<p align="center"><img src="images/visit.gif" width="760" alt="A visitor arrives on the desktop and becomes a friend"></p>

While you use your computer, Pokémon sometimes drop by. Click to say hi and they become your friends, living together in a forest village. Bring anyone you like back out to your desktop whenever you want.

Your first friend is a starter from generations 1–9. The time of day, the season and the app you are using change who tends to visit.

## Install

```bash
brew install --cask ticketpaper/tap/pokedesk
```

Update / uninstall:

```bash
brew upgrade --cask pokedesk
brew uninstall --cask pokedesk
```

Requires macOS 14 (Sonoma) or later, on Apple Silicon or Intel. An internet connection is needed the first time each Pokémon appears; after that it is cached.

## What you can do

### Hang out on your desktop

Your friend follows the cursor or roams on its own, and naps when it gets sleepy. You can also pick it up and throw it.

### Mega Evolution, Gigantamax and form changes

Just right-click your friend. Friends find the stones and items they need while you spend time together.

<p align="center"><img src="images/forms.gif" width="640" alt="Friends transforming"></p>

### Visit the forest village

This is where your friends live. Day and night follow the real time, and the scenery changes with spring, summer, autumn and winter. Sometimes it rains or snows.

<p align="center"><img src="images/village.gif" width="640" alt="The forest village in spring, summer, autumn and winter"></p>

### Fill your Pokédex

Everyone you befriend is recorded. Spend enough time together and they evolve.

<p align="center"><img src="images/dex.png" width="640" alt="Pokédex"></p>

### And more

- English, 한국어, 日本語
- In-app updates
- Multi-monitor support and launch at login

## FAQ

<details>
<summary><b>Will it get in the way of my clicks?</b></summary>
<br>
Only the spot where the Pokémon is catches clicks; everything else passes straight through to the apps underneath. If you rest the cursor on it for two seconds without clicking, it steps aside. Turn off <b>Petting</b> in Settings to let clicks pass through it, or right-click the menu bar icon and choose <b>Let it rest</b> while presenting or screen sharing.
</details>

<details>
<summary><b>Does it slow down my computer or drain the battery?</b></summary>
<br>
It is built to stay running all day. When the Pokémon is resting it redraws only as often as needed, and it stops completely while the screen is locked or the display is off. Each Pokémon's sprites are decoded once and reused.
</details>

<details>
<summary><b>macOS says the app is from an unidentified developer.</b></summary>
<br>
PokéDesk is a free hobby project and is not signed with an Apple Developer ID. Installing with Homebrew (above) takes care of this for you.
</details>

<details>
<summary><b>Some Pokémon are marked "Soon".</b></summary>
<br>
Pokémon and forms marked <b>Soon</b> have no walking sprite yet in PMD Sprite Collab, a volunteer project that keeps adding new ones.
</details>

<details>
<summary><b>Where do the sprites and Pokédex data come from?</b></summary>
<br>
Pokémon sprites, Pokédex data and cries are not bundled with the app. They are downloaded at runtime from the sources listed below and cached on your computer. Small item icons are included in the app.
</details>

<details>
<summary><b>Where does the village weather come from?</b></summary>
<br>
The app asks <a href="https://open-meteo.com">Open-Meteo</a> for the weather in the main city of your computer's time zone. It does not use location permission; only that city's approximate coordinates are sent. Turn off <b>Real weather</b> in Settings and no coordinates are sent; the app picks the weather itself.
</details>

## Credits

- Character sprites: [PMD Sprite Collab](https://github.com/PMDCollab/SpriteCollab) ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)) — thanks to every sprite artist
- Pokédex data and sprites: [PokéAPI](https://pokeapi.co)
- Cries: [Pokémon Showdown](https://play.pokemonshowdown.com)
- Forest village art: made with generative AI (PixelLab) and AI-built Blender 3D models
- Weather: [Open-Meteo.com](https://open-meteo.com) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
- Font: [Galmuri](https://github.com/quiple/galmuri) (SIL Open Font License 1.1)

## License / Notice

- PokéDesk is a non-commercial fan project. It is not affiliated with, endorsed, sponsored, or approved by Nintendo, Creatures Inc., GAME FREAK Inc. or The Pokémon Company.
- Pokémon and all related names and characters are © and ™ Nintendo / Creatures Inc. / GAME FREAK Inc. / The Pokémon Company.
- Free for personal use and sharing only. It may not be sold or used commercially.
- It will be taken down promptly at the request of any rights holder.

---

<p align="center">This app was developed with AI (<a href="https://claude.com/claude-code">Claude Code</a>).</p>

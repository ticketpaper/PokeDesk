<p align="center"><img src="images/banner.gif" alt="PokeDesk" width="800"></p>

<p align="center"><b>A tiny Pokémon that lives on your Mac desktop.</b></p>

<p align="center">🤖 This app was developed with AI (<a href="https://claude.com/claude-code">Claude Code</a>).</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-black?style=flat-square&logo=apple" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%7C%20Intel-universal-blue?style=flat-square" alt="Universal">
  <img src="https://img.shields.io/badge/Homebrew-cask-FBB040?style=flat-square&logo=homebrew&logoColor=white" alt="Homebrew">
  <img src="https://img.shields.io/badge/version-1.2-brightgreen?style=flat-square" alt="Version 1.2">
  <img src="https://img.shields.io/badge/license-non--commercial-lightgrey?style=flat-square" alt="Non-commercial">
</p>

<p align="center"><b>English</b> | <a href="README.ko.md">한국어</a></p>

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

## Features

- 🐾 **Roams your desktop**: follows your cursor, or wanders around on its own and falls asleep
- 🤾 **Pick it up**: click for a reaction, or drag it and throw it across the screen
- 📕 **DS-style Pokédex** in the menu bar: choose any Pokémon, with shiny, forms and gender
- 🎲 **Random mode**: a new Pokémon shows up every so often (optionally only your favorites)
- 🔊 Cries and shiny sparkles, multi-monitor support, launch at login, one-click hide for presentations

The app UI is in Korean.

## Gallery

#### 📕 Pokédex in the menu bar

> 🎬 GIF coming soon
<!-- <img src="images/dex.gif" width="600" alt="Pokédex"> -->

#### 🤾 Pick it up and throw it

> 🎬 GIF coming soon
<!-- <img src="images/throw.gif" width="600" alt="Throw"> -->

#### ✨ A shiny appears

> 🎬 GIF coming soon
<!-- <img src="images/shiny.gif" width="600" alt="Shiny"> -->

#### 💤 Nap time

> 🎬 GIF coming soon
<!-- <img src="images/sleep.gif" width="600" alt="Sleep"> -->

## FAQ

<details>
<summary><b>Will it get in the way of my clicks?</b></summary>
<br>
Only the Pokémon's visible pixels catch clicks; everything else passes straight through to the apps underneath. In wander mode, it steps aside if your cursor lingers next to it. You can turn interaction off entirely in Settings, or right-click the menu bar icon and choose <b>Hide pet</b> while presenting or screen sharing.
</details>

<details>
<summary><b>Does it slow down my Mac or drain the battery?</b></summary>
<br>
It is built to stay running all day. When the Pokémon is resting it redraws only as often as needed, and it stops completely while the screen is locked or the display is off. Each Pokémon's sprites are decoded once and reused.
</details>

<details>
<summary><b>macOS says the app is from an unidentified developer.</b></summary>
<br>
PokeDesk is a free hobby project and is not signed with an Apple Developer ID. Installing with Homebrew (above) takes care of this for you.
</details>

<details>
<summary><b>Some Pokémon are grayed out.</b></summary>
<br>
Their sprites have not been drawn yet in PMD Sprite Collab, a volunteer project that adds new sprites every week. PokeDesk checks for new sprites automatically.
</details>

<details>
<summary><b>Where do the sprites and Pokédex data come from?</b></summary>
<br>
They are not bundled with the app. They are downloaded at runtime from the sources listed below and cached on your Mac.
</details>

## Credits

- Character sprites: [PMD Sprite Collab](https://github.com/PMDCollab/SpriteCollab) ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)) — thanks to every sprite artist
- Pokédex data and sprites: [PokéAPI](https://pokeapi.co)
- Cries: [Pokémon Showdown](https://play.pokemonshowdown.com)
- Font: [Galmuri](https://github.com/quiple/galmuri) (SIL Open Font License 1.1)

## License / Notice

- PokeDesk is a non-commercial fan project. It is not affiliated with, endorsed, sponsored, or approved by Nintendo, Creatures Inc., GAME FREAK Inc. or The Pokémon Company.
- Pokémon and all related names and characters are © and ™ Nintendo / Creatures Inc. / GAME FREAK Inc. / The Pokémon Company.
- Free for personal use and sharing only. It may not be sold or used commercially.
- It will be taken down promptly at the request of any rights holder.

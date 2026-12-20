<p align="center"><img src="images/banner.gif" alt="PokeDesk" width="800"></p>

<p align="center"><b>맥 바탕화면에 사는 작은 포켓몬</b></p>

<p align="center">🤖 이 앱은 AI(<a href="https://claude.com/claude-code">Claude Code</a>)로 개발했습니다.</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-black?style=flat-square&logo=apple" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%7C%20Intel-universal-blue?style=flat-square" alt="Universal">
  <img src="https://img.shields.io/badge/Homebrew-cask-FBB040?style=flat-square&logo=homebrew&logoColor=white" alt="Homebrew">
  <img src="https://img.shields.io/badge/version-1.2-brightgreen?style=flat-square" alt="Version 1.2">
  <img src="https://img.shields.io/badge/license-non--commercial-lightgrey?style=flat-square" alt="Non-commercial">
</p>

<p align="center"><a href="README.md">English</a> | <b>한국어</b></p>

## 설치

```bash
brew install --cask ticketpaper/tap/pokedesk
```

업데이트 / 삭제:

```bash
brew upgrade --cask pokedesk
brew uninstall --cask pokedesk
```

macOS 14 (Sonoma) 이상, Apple Silicon과 Intel 모두 지원합니다. 포켓몬마다 처음 등장할 때 인터넷 연결이 필요하며, 이후에는 캐시를 사용합니다.

## 기능

- 🐾 **바탕화면을 돌아다닙니다**: 커서를 따라오거나, 혼자 돌아다니다 잠이 듭니다.
- 🤾 **잡을 수 있습니다**: 클릭하면 반응하고, 드래그해서 던질 수 있습니다.
- 📕 **메뉴바의 DS풍 도감**: 원하는 포켓몬을 고를 수 있습니다. (이로치·폼·성별 지원)
- 🎲 **랜덤 모드**: 일정 시간마다 새로운 포켓몬이 나타납니다. (즐겨찾기만 나오게 설정 가능)
- 🔊 울음소리와 이로치 효과음, 멀티 모니터, 로그인 시 자동 실행, 발표용 원클릭 숨기기

## 갤러리

#### 📕 메뉴바 도감

> 🎬 GIF 준비 중
<!-- <img src="images/dex.gif" width="600" alt="도감"> -->

#### 🤾 잡아서 던지기

> 🎬 GIF 준비 중
<!-- <img src="images/throw.gif" width="600" alt="던지기"> -->

#### ✨ 이로치 등장

> 🎬 GIF 준비 중
<!-- <img src="images/shiny.gif" width="600" alt="이로치"> -->

#### 💤 낮잠

> 🎬 GIF 준비 중
<!-- <img src="images/sleep.gif" width="600" alt="낮잠"> -->

## 자주 묻는 질문

<details>
<summary><b>작업할 때 클릭을 방해하지 않나요?</b></summary>
<br>
포켓몬의 보이는 픽셀만 클릭을 받고, 나머지는 모두 아래 앱으로 그대로 전달됩니다. 방치형 모드에서는 커서가 옆에 머물면 포켓몬이 알아서 비켜납니다. 설정에서 상호작용을 완전히 끌 수 있고, 발표나 화면 공유 중에는 메뉴바 아이콘을 우클릭해 <b>펫 숨기기</b>를 누르면 됩니다.
</details>

<details>
<summary><b>맥이 느려지거나 배터리를 많이 쓰지 않나요?</b></summary>
<br>
하루 종일 켜두는 것을 전제로 만들었습니다. 포켓몬이 쉬고 있을 때는 필요한 만큼만 다시 그리고, 화면이 잠기거나 디스플레이가 꺼지면 완전히 멈춥니다. 스프라이트는 포켓몬마다 한 번만 디코딩해 재사용합니다.
</details>

<details>
<summary><b>"확인되지 않은 개발자" 경고가 나옵니다.</b></summary>
<br>
PokeDesk는 무료 개인 프로젝트라 Apple 개발자 서명이 없습니다. 위의 Homebrew로 설치하면 이 경고 없이 바로 실행됩니다.
</details>

<details>
<summary><b>일부 포켓몬이 회색으로 표시됩니다.</b></summary>
<br>
PMD Sprite Collab에 아직 스프라이트가 그려지지 않은 포켓몬입니다. 자원봉사로 매주 새 스프라이트가 추가되는 프로젝트이며, PokeDesk가 새 스프라이트를 자동으로 확인합니다.
</details>

<details>
<summary><b>스프라이트와 도감 정보는 어디서 가져오나요?</b></summary>
<br>
앱에 포함되어 있지 않으며, 실행 중에 아래 출처에서 내려받아 맥에 캐시합니다.
</details>

## 크레딧

- 캐릭터 스프라이트: [PMD Sprite Collab](https://github.com/PMDCollab/SpriteCollab) ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)) — 모든 스프라이트 제작자분들께 감사드립니다.
- 도감 정보 · 도트: [PokéAPI](https://pokeapi.co)
- 울음소리: [Pokémon Showdown](https://play.pokemonshowdown.com)
- 폰트: [Galmuri](https://github.com/quiple/galmuri) (SIL Open Font License 1.1)

## 라이선스 / 고지

- 이 프로젝트는 비상업 팬메이드 앱으로, Nintendo · Creatures Inc. · GAME FREAK Inc. · The Pokémon Company와 관련이 없으며 이들로부터 후원이나 승인을 받지 않았습니다.
- Pokémon 및 관련 이름·캐릭터는 © Nintendo / Creatures Inc. / GAME FREAK Inc. / The Pokémon Company의 상표이자 저작물입니다.
- 개인 사용 및 공유 목적으로만 무료로 제공되며, 판매하거나 상업적으로 이용할 수 없습니다.
- 권리자의 요청이 있을 경우 즉시 내리겠습니다.

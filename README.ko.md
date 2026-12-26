<p align="center"><img src="images/banner.gif" alt="PokéDesk" width="800"></p>

<p align="center"><b>바탕화면에 포켓몬이 놀러 와요. 인사하면 친구가 돼요.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-black?style=flat-square&logo=apple" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%7C%20Intel-universal-blue?style=flat-square" alt="Universal">
  <img src="https://img.shields.io/badge/Homebrew-cask-FBB040?style=flat-square&logo=homebrew&logoColor=white" alt="Homebrew">
  <img src="https://img.shields.io/badge/version-1.2.2-brightgreen?style=flat-square" alt="Version 1.2.2">
  <img src="https://img.shields.io/badge/license-non--commercial-lightgrey?style=flat-square" alt="Non-commercial">
</p>

<p align="center"><a href="README.md">English</a> | <b>한국어</b> | <a href="README.ja.md">日本語</a></p>

<p align="center"><img src="images/visit-ko.gif" width="760" alt="바탕화면에 손님이 와서 친구가 되는 모습"></p>

컴퓨터를 쓰고 있으면 가끔 포켓몬이 바탕화면에 놀러 옵니다. 클릭해서 인사하면 친구가 되고, 숲 마을에서 함께 지냅니다. 마음에 드는 친구는 언제든 바탕화면으로 데려 나올 수 있습니다.

첫 친구는 1~9세대 스타팅 포켓몬 중에서 고릅니다. 시간대, 계절, 쓰고 있는 앱에 따라 잘 오는 손님이 달라집니다.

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

## 할 수 있는 것

### 바탕화면에서 함께 지내기

친구가 커서를 따라오거나 혼자 돌아다니고, 졸리면 잠을 잡니다. 잡아서 던질 수도 있습니다.

### 메가진화 · 거다이맥스 · 폼체인지

친구를 우클릭하면 바로 할 수 있습니다. 필요한 돌과 도구는 함께 지내는 동안 친구가 주워 옵니다.

<p align="center"><img src="images/forms.gif" width="640" alt="변신하는 친구들"></p>

### 숲 마을 구경하기

친구들이 모여 사는 곳입니다. 실제 시간에 맞춰 낮과 밤이 바뀌고, 봄·여름·가을·겨울마다 풍경이 달라집니다. 비나 눈이 오기도 합니다.

<p align="center"><img src="images/village.gif" width="640" alt="숲 마을의 봄, 여름, 가을, 겨울"></p>

### 도감 채우기

만난 친구가 도감에 기록됩니다. 함께 지낸 시간이 쌓이면 진화합니다.

<p align="center"><img src="images/dex-ko.png" width="640" alt="도감"></p>

### 그 밖에

- 한국어, English, 日本語
- 앱 안에서 바로 업데이트
- 멀티 모니터, 로그인 시 자동 실행

## 자주 묻는 질문

<details>
<summary><b>작업할 때 클릭을 방해하지 않나요?</b></summary>
<br>
포켓몬이 있는 자리만 클릭을 받고, 나머지는 모두 아래 앱으로 그대로 전달됩니다. 커서를 올려 두고 2초 동안 누르지 않으면 포켓몬이 알아서 비켜납니다. 설정에서 <b>만지기</b>를 끄면 클릭이 포켓몬을 그냥 지나가고, 발표나 화면 공유 중에는 메뉴바 아이콘을 우클릭해 <b>쉬게 하기</b>를 누르면 됩니다.
</details>

<details>
<summary><b>컴퓨터가 느려지거나 배터리를 많이 쓰지 않나요?</b></summary>
<br>
하루 종일 켜두는 것을 전제로 만들었습니다. 포켓몬이 쉬고 있을 때는 필요한 만큼만 다시 그리고, 화면이 잠기거나 디스플레이가 꺼지면 완전히 멈춥니다. 스프라이트는 포켓몬마다 한 번만 디코딩해 재사용합니다.
</details>

<details>
<summary><b>"확인되지 않은 개발자" 경고가 나옵니다.</b></summary>
<br>
PokéDesk는 무료 개인 프로젝트라 Apple 개발자 서명이 없습니다. 위의 Homebrew로 설치하면 이 경고 없이 바로 실행됩니다.
</details>

<details>
<summary><b>"준비 중"이라고 나오는 포켓몬이 있습니다.</b></summary>
<br>
<b>준비 중</b>으로 나오는 포켓몬이나 모습은 PMD Sprite Collab에 아직 걷는 그림이 없는 경우입니다. 자원봉사로 그림이 계속 추가되는 프로젝트입니다.
</details>

<details>
<summary><b>스프라이트와 도감 정보는 어디서 가져오나요?</b></summary>
<br>
포켓몬 스프라이트, 도감 정보, 울음소리는 앱에 포함되어 있지 않으며, 실행 중에 아래 출처에서 내려받아 컴퓨터에 저장해 둡니다. 작은 도구 아이콘은 앱에 들어 있습니다.
</details>

<details>
<summary><b>마을 날씨는 어떻게 정해지나요?</b></summary>
<br>
컴퓨터 시간대의 대표 도시 날씨를 <a href="https://open-meteo.com">Open-Meteo</a>에서 받아 옵니다. 위치 권한은 쓰지 않고, 그 도시의 대략적인 좌표만 보냅니다. 설정에서 <b>실제 날씨</b>를 끄면 좌표를 보내지 않고 앱이 날씨를 정합니다.
</details>

## 크레딧

- 캐릭터 스프라이트: [PMD Sprite Collab](https://github.com/PMDCollab/SpriteCollab) ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)) — 모든 스프라이트 제작자분들께 감사드립니다.
- 도감 정보 · 도트: [PokéAPI](https://pokeapi.co)
- 울음소리: [Pokémon Showdown](https://play.pokemonshowdown.com)
- 숲 마을 그림: 생성형 AI(PixelLab)와 AI가 만든 Blender 3D 모델로 제작
- 날씨: [Open-Meteo.com](https://open-meteo.com) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
- 폰트: [Galmuri](https://github.com/quiple/galmuri) (SIL Open Font License 1.1)

## 라이선스 / 고지

- 이 프로젝트는 비상업 팬메이드 앱으로, Nintendo · Creatures Inc. · GAME FREAK Inc. · The Pokémon Company와 관련이 없으며 이들로부터 후원이나 승인을 받지 않았습니다.
- Pokémon 및 관련 이름·캐릭터는 © Nintendo / Creatures Inc. / GAME FREAK Inc. / The Pokémon Company의 상표이자 저작물입니다.
- 개인 사용 및 공유 목적으로만 무료로 제공되며, 판매하거나 상업적으로 이용할 수 없습니다.
- 권리자의 요청이 있을 경우 즉시 내리겠습니다.

---

<p align="center">이 앱은 AI(<a href="https://claude.com/claude-code">Claude Code</a>)로 개발했습니다.</p>

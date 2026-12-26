<p align="center"><img src="images/banner.gif" alt="PokéDesk" width="800"></p>

<p align="center"><b>デスクトップにポケモンが遊びに来ます。あいさつすれば、もう友だちです。</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-14%2B-black?style=flat-square&logo=apple" alt="macOS 14+">
  <img src="https://img.shields.io/badge/Apple%20Silicon%20%7C%20Intel-universal-blue?style=flat-square" alt="Universal">
  <img src="https://img.shields.io/badge/Homebrew-cask-FBB040?style=flat-square&logo=homebrew&logoColor=white" alt="Homebrew">
  <img src="https://img.shields.io/badge/version-1.2.2-brightgreen?style=flat-square" alt="Version 1.2.2">
  <img src="https://img.shields.io/badge/license-non--commercial-lightgrey?style=flat-square" alt="Non-commercial">
</p>

<p align="center"><a href="README.md">English</a> | <a href="README.ko.md">한국어</a> | <b>日本語</b></p>

<p align="center"><img src="images/visit-ja.gif" width="760" alt="デスクトップにお客さんが来て友だちになる様子"></p>

パソコンを使っていると、ときどきポケモンがデスクトップに遊びに来ます。クリックしてあいさつすると友だちになり、森の村で一緒に暮らします。お気に入りの友だちは、いつでもデスクトップに連れ出せます。

最初の友だちは、第1〜9世代の最初の3匹から選べます。時間帯や季節、使っているアプリによって、来やすいお客さんが変わります。

## インストール

```bash
brew install --cask ticketpaper/tap/pokedesk
```

アップデート / アンインストール:

```bash
brew upgrade --cask pokedesk
brew uninstall --cask pokedesk
```

macOS 14 (Sonoma) 以降、Apple SiliconとIntelの両方に対応しています。ポケモンごとに初めて登場するときだけインターネット接続が必要で、その後はキャッシュを使います。

## できること

### デスクトップで一緒に過ごす

友だちはカーソルについてきたり、ひとりで歩き回ったり、眠くなると寝たりします。つかんで投げることもできます。

### メガシンカ・キョダイマックス・フォルムチェンジ

友だちを右クリックするだけです。必要な石や道具は、一緒に過ごすうちに友だちが拾ってきます。

<p align="center"><img src="images/forms.gif" width="640" alt="変身する友だち"></p>

### 森の村をのぞく

友だちが暮らす場所です。実際の時刻に合わせて昼と夜が変わり、春夏秋冬で景色も変わります。雨や雪が降ることもあります。

<p align="center"><img src="images/village.gif" width="640" alt="森の村の春、夏、秋、冬"></p>

### 図鑑を埋める

友だちになったポケモンは図鑑に記録されます。一緒に過ごした時間がたまると進化します。

<p align="center"><img src="images/dex-ja.png" width="640" alt="図鑑"></p>

### そのほか

- 日本語、English、한국어
- アプリ内アップデート
- マルチモニター、ログイン時の自動起動

## よくある質問

<details>
<summary><b>作業中のクリックの邪魔になりませんか?</b></summary>
<br>
クリックを受け取るのはポケモンがいる場所だけで、それ以外はすべて下のアプリにそのまま届きます。カーソルを乗せたまま2秒間クリックしないと、ポケモンが自分からよけます。「せってい」で<b>なでる</b>をオフにするとクリックはポケモンを素通りします。発表や画面共有のときは、メニューバーのアイコンを右クリックして<b>やすませる</b>を選んでください。
</details>

<details>
<summary><b>パソコンが重くなったり、バッテリーを多く使ったりしませんか?</b></summary>
<br>
一日中起動したままにする前提で作っています。ポケモンが休んでいるときは必要な分だけ描き直し、画面がロックされたりディスプレイが消えたりすると完全に止まります。スプライトはポケモンごとに一度だけデコードして使い回します。
</details>

<details>
<summary><b>「開発元が未確認」という警告が出ます。</b></summary>
<br>
PokéDeskは無料の個人プロジェクトのため、Appleの開発者署名がありません。上記のHomebrewでインストールすると、この警告なしで起動できます。
</details>

<details>
<summary><b>「じゅんび中」と表示されるポケモンがいます。</b></summary>
<br>
<b>じゅんび中</b>と表示されるポケモンや姿は、PMD Sprite Collabにまだ歩くスプライトがないものです。ボランティアによって少しずつ追加されているプロジェクトです。
</details>

<details>
<summary><b>スプライトや図鑑の情報はどこから取得していますか?</b></summary>
<br>
ポケモンのスプライト、図鑑の情報、鳴き声はアプリに含まれていません。起動中に下記の提供元からダウンロードし、パソコンに保存します。小さな道具アイコンはアプリに含まれています。
</details>

<details>
<summary><b>村の天気はどうやって決まりますか?</b></summary>
<br>
パソコンのタイムゾーンを代表する都市の天気を<a href="https://open-meteo.com">Open-Meteo</a>から取得します。位置情報の許可は使わず、その都市のおおよその座標だけを送ります。「せってい」で<b>ほんとうの てんき</b>をオフにすると座標は送らず、アプリが天気を決めます。
</details>

## クレジット

- キャラクタースプライト: [PMD Sprite Collab](https://github.com/PMDCollab/SpriteCollab) ([CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)) — すべてのスプライト制作者の皆さんに感謝します。
- 図鑑の情報・ドット絵: [PokéAPI](https://pokeapi.co)
- 鳴き声: [Pokémon Showdown](https://play.pokemonshowdown.com)
- 森の村の絵: 生成AI(PixelLab)と、AIが作ったBlenderの3Dモデルで制作
- 天気: [Open-Meteo.com](https://open-meteo.com) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/))
- フォント: [Galmuri](https://github.com/quiple/galmuri) (SIL Open Font License 1.1)

## ライセンス / 注意事項

- PokéDeskは非営利のファンメイドアプリです。任天堂、株式会社クリーチャーズ、株式会社ゲームフリーク、株式会社ポケモンとは関係がなく、後援や承認も受けていません。
- ポケモンおよび関連する名称・キャラクターは、任天堂・クリーチャーズ・ゲームフリーク・株式会社ポケモンの商標および著作物です。
- 個人での利用と共有のためだけに無料で提供しています。販売や商用利用はできません。
- 権利者からの要請があれば、すぐに公開を停止します。

---

<p align="center">このアプリはAI(<a href="https://claude.com/claude-code">Claude Code</a>)で開発しました。</p>

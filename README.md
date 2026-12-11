# 自宅撮影プランナー（Home Sky Planner）

A home-sky astrophotography planner: find which targets you can shoot, and when, from a 360° obstruction mask. Single HTML file, no installation.

建物や木に囲まれた自宅の庭やベランダから、**何を・何時から何時まで撮れるか**を判断するための天体撮影計画ツールです。
HTMLファイル1つで動き、インストールもアカウントも不要です。

**[ブラウザで開く（GitHub Pages）](https://alatafelis.github.io/HomeSkyPlanner/)** ・ **[index.html をダウンロード](https://github.com/alatafelis/HomeSkyPlanner/raw/main/index.html)**

**English: [Open in browser](https://alatafelis.github.io/HomeSkyPlanner/index_en.html)** ・ **[Download index_en.html](https://github.com/alatafelis/HomeSkyPlanner/raw/main/index_en.html)** ・ [About (English)](#english)

![画面例](screenshot.jpg)

制作：asuka@alatafelis（Claudeで作成）

## 主な機能

- **見える空の登録**：360°カメラの画像（正距円筒・2:1）から遮蔽ラインを自動検出し、ブラシ・矩形・ラインで手直しできます。軒の下から見える「窓」のような空にも対応しています。
- **撮影候補**：機材の画角に合う天体を、撮影できる時間帯つきで一覧表示します。画角の枠全体が空に収まるかどうかで判定します（経緯台／赤道儀を切り替え可能）。
- **月明かり**：月による空の明るさを、時間ごとのグラデーションで表示します。
- **撮影プラン**：1晩に複数の天体を撮る順番を自動で組み、ドラッグで調整できます。撮影地ごとに保存し、HTML形式で書き出せます。
- **カタログ**：メシエ、NGC・IC（OpenNGC）、Caldwell、Sharpless（Sh2）。座標入力や、彗星の軌道要素（MPC形式）の貼り付けにも対応しています。
- **季節の見通し**：天体ごとに、月ごとの撮影可能時間を1年分のグラフで表示します。
- **天気予報（任意）**：気象庁MSMの雲量・雨・湿度・風を表示します。ECMWFの予報と並べて比べることもできます。
- **画像ライブラリ（Edge／Chrome）**：撮った画像をフォルダに取り込み、天体ごとのサムネイルとギャラリーで表示します。
- **現在時刻に追従**：撮影中、時刻スライダーが今の時刻に合わせて進みます。

対応機材のプリセット：Seestar S30 Pro／S50／S50 Pro、DWARFLAB DRACO、DWARF 3、DWARF mini（カスタム設定も可）。

## 使い方

1. 上の「ブラウザで開く」から使うか、`index.html` をダウンロードして Edge または Chrome で開きます。
   - 保存されるデータは、開いた場所（WebのURL／ダウンロードしたファイル）ごとに別々です。移すときはバックアップを使います。
2. 「撮影地の設定」タブで、緯度・経度と360°画像を登録します。方位を合わせたら「この撮影地を保存」を押します。
3. 「今夜の計画」タブで、撮影候補と撮影できる時間を確認します。

## データの保存先について

- データ（撮影地・遮蔽・プラン・設定）は、**使っているブラウザの中**に保存されます。サーバーには送信しません。
- ブラウザのサイトデータを消すと、保存したデータも消えます。「撮影地の設定」タブの下にある**バックアップ（書き出し・読み込み）**で、定期的に保存してください。
- 別のパソコンや別のブラウザへの引っ越しにも、バックアップを使います。

## 画像ライブラリ

- Edge または Chrome で使えます（File System Access API を使用）。
- 選んだフォルダの中に `hsp_image` フォルダを作り、天体ごとのフォルダに画像をコピーして整理します。元の画像はそのまま残ります。

## 天気予報とプライバシー

- 天気予報は**初期状態ではオフ**です。
- 有効にしたときだけ、撮影地のおおよその位置（緯度・経度を小数2桁に丸めた値）を [Open-Meteo](https://open-meteo.com/) に送信します。

## 注意

- 天体・太陽・月の位置は簡易計算による目安です（数分角程度の誤差があります）。大気差は考慮していません。
- 遮蔽の判定は、登録した360°画像の精度に左右されます。昼間の画像には写らない街灯などの光は、判定できません。

## ライセンス・クレジット

- 本ソフトウェア：GNU General Public License v3.0（`LICENSE` を参照）
- 天体カタログ：[OpenNGC](https://github.com/mattiaverga/OpenNGC) © Mattia Verga, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)（抜粋・整形して収録）
- Sharpless カタログ：Sharpless, S. 1959, ApJS 4, 257（[VizieR VII/20](https://cdsarc.cds.unistra.fr/viz-bin/cat/VII/20), CDS, Strasbourg）
- Caldwell カタログ：Patrick Moore (1995) の番号対応
- 月明かりのモデル：Krisciunas & Schaefer (1991, PASP 103, 1033)
- 太陽・月の位置計算：Paul Schlyter の簡易式
- 天気予報データ：[Open-Meteo.com](https://open-meteo.com/)（CC BY 4.0）経由の気象庁MSM・ECMWF
- フォント：Zen Kaku Gothic New、JetBrains Mono（SIL Open Font License 1.1。Google Fonts から読み込み）

---

## English

Home Sky Planner helps you decide **what you can shoot, and from when to when**, from a backyard or balcony surrounded by buildings and trees. It runs as a single HTML file — no installation, no account.

- **Your visible sky**: detect the obstruction line from a 360° camera image (equirectangular, 2:1), then fix it with brush, rectangle and line tools. Windows of sky under eaves are supported.
- **Candidates**: targets that fit your field of view, with the hours each can be shot. The whole frame must be clear of obstruction (alt-az or equatorial).
- **Moonlight**, **night plans** (auto-arranged, drag to adjust, export as HTML), **season outlook**, **comets** from MPC orbital elements.
- **Catalogs**: Messier, NGC/IC (OpenNGC), Caldwell, Sharpless (Sh2).
- **Weather (optional)**: JMA MSM cloud/rain/humidity/wind for Japan, with an optional ECMWF comparison. When enabled, only the site's approximate position (rounded to 2 decimals) is sent to Open-Meteo. Note that MSM covers Japan only.
- **Image library (Edge/Chrome)**: copies your images into per-target folders and shows thumbnails and a gallery.
- Equipment presets: Seestar S30 Pro / S50 / S50 Pro, DWARFLAB DRACO, DWARF 3, DWARF mini (custom also available).

Data is stored in your browser only. Export a backup regularly (bottom of “Site setup”). The Japanese and English pages on GitHub Pages share the same data.

License: GPLv3. Catalog data from OpenNGC is CC BY-SA 4.0. See the credits above.

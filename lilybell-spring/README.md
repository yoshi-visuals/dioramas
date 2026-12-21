# LILYBELL SPRING

[![LILYBELL SPRING](ogp.jpg)](https://yoshi-visuals.github.io/dioramas/lilybell-spring/)

**YOSHI / DIORAMAS — No. 02**

- Live demo: https://yoshi-visuals.github.io/dioramas/lilybell-spring/
- DIORAMAS: https://yoshi-visuals.github.io/dioramas/

A spring garden in miniature, set on warm washi paper. A hooded traveler with a crystal staff stands on old stepping stones below a mossy stone bell gate; a brook babbles under a little wooden bridge, an ember pot flickers by the water, and a cedar crate, a red mushroom and a sleepy beetle wait in the grass. The garden can be seen in three lights — Morning, Golden Hour and Twilight — and six things wake up when you tap them, each with its own procedural sound.

Everything you see is rendered live in your browser with [Three.js](https://threejs.org/) and WebGL 2 — orbit, zoom, tap and break it down into clay and wireframe. It is not a recorded video, and no generative video AI is used.

## Controls

| Action | Mouse / keyboard | Touch |
| --- | --- | --- |
| Orbit | Drag | Drag with one finger |
| Zoom toward a point (3D focus zoom) | Scroll over the spot you want to look at | Pinch over the spot |
| Pan | Right-drag or Shift-drag | Drag with two fingers |
| Wake things up (6 spots: brook, ember pot, beetle, mushroom, bell, traveler) | Click | Tap |
| Light: Morning / Golden Hour / Twilight | Sun, horizon and moon icons, or `L` to cycle | Icons in the dock |
| Five viewpoints | Dots in the dock, or `1`–`5` | Dots in the dock |
| Auto orbit | Orbit icon, or `O` | Orbit icon |
| Ambient sound (starts off) | **SOUND**, or `M` | **SOUND** |
| Final / Clay / Wire / Split | **FINAL · CLAY · WIRE · SPLIT** in the bottom bar | Bottom bar |
| Compare in Split | Drag anywhere along the divider; click the left label to switch Wire ⇄ Clay | Drag the divider; tap the left label |
| Render quality | **LITE / HIGH** in the top bar | **LITE / HIGH** in the top bar |
| Reset view | `R`, **RESET** or double-click an empty spot | Reset button or double-tap an empty spot |
| Hide / show the interface | `H` or **HIDE** (click the bottom-right corner to bring it back) | Hide button, then tap the bottom-right corner |
| Fullscreen | Fullscreen button | Fullscreen button (where supported) |

Add `?debug=1` to the URL to show the resolution, frame rate, draw calls, triangles and texture quality.

## Requirements

- A browser with WebGL 2: current Chrome, Edge, Firefox or Safari (macOS / iOS 15 and later).
- About 17 MB is downloaded on the first visit (the diorama model and its baked textures).
- **HIGH** (pixel ratio up to 2, 60 fps, tilt-shift lens) is chosen on desktops; **LITE** (pixel ratio 1, 30 fps, no lens blur, lighter textures and fewer particles) on phones, tablets and small screens. You can switch at any time without reloading.
- Rendering and sound pause automatically while the tab is hidden.

## Credits & License

- Author: [Yoshi / よっしぃ](https://github.com/yoshi-visuals) — X [@yoshi_visuals](https://x.com/yoshi_visuals)
- Built with [three.js](https://github.com/mrdoob/three.js) r187 — MIT License, see [`vendor/three/LICENSE`](vendor/three/LICENSE)
- Code and visuals: © Yoshi. All Rights Reserved.
- You are welcome to view and try the interactive demo in your browser. Redistribution, reposting, modified republication and commercial use are not permitted.

---

# LILYBELL SPRING（日本語）

[![LILYBELL SPRING](ogp.jpg)](https://yoshi-visuals.github.io/dioramas/lilybell-spring/)

**YOSHI / DIORAMAS — No. 02**

- ライブデモ: https://yoshi-visuals.github.io/dioramas/lilybell-spring/
- DIORAMAS トップ: https://yoshi-visuals.github.io/dioramas/

温かな和紙の上に置かれた、春の庭のミニチュアジオラマです。苔むした石の鐘門の下、古い飛び石には水晶の杖を持つフードの旅人が立ち、小さな木橋の下を小川がせせらぎ、水辺では火鉢の炎が揺れています。杉の木箱、赤いキノコ、まどろむカブトムシも草の中で待っています。朝（Morning）・夕暮れ（Golden Hour）・宵（Twilight）の 3 つの光で眺めることができ、6 箇所をタップするとそれぞれが目を覚まし、プロシージャルに生成された音で応えます。

画面の映像はすべて [Three.js](https://threejs.org/) と WebGL 2 によってブラウザ上でリアルタイムに描画されています。視点を回し、寄り、触れて、クレイやワイヤーフレームに分解して見ることができます。録画した動画ではなく、動画生成 AI も使用していません。

## 操作方法

| 操作 | マウス／キーボード | タッチ |
| --- | --- | --- |
| 視点を回す | ドラッグ | 1 本指でドラッグ |
| 狙った点へのズーム（3D 焦点ズーム） | 見たい場所の上でスクロール | 見たい場所の上でピンチ |
| パン | 右ドラッグ または Shift＋ドラッグ | 2 本指でドラッグ |
| 6 箇所のタップ反応（小川・火鉢・カブトムシ・キノコ・鐘・旅人） | クリック | タップ |
| 時間帯：Morning / Golden Hour / Twilight | 太陽・地平線・月のアイコン、または `L` で順に切替 | ドックのアイコン |
| 5 つの視点 | ドックのドット、または `1`〜`5` | ドックのドット |
| オートオービット | 回転アイコン、または `O` | 回転アイコン |
| 環境音（初期は OFF） | **SOUND**、または `M` | **SOUND** |
| FINAL / CLAY / WIRE / SPLIT | 下部バーの **FINAL · CLAY · WIRE · SPLIT** | 下部バー |
| SPLIT で比較 | 分割線のどこでもドラッグ。左ラベルのクリックで WIRE ⇄ CLAY | 分割線をドラッグ。左ラベルをタップ |
| 画質 | 上部バーの **LITE / HIGH** | 上部バーの **LITE / HIGH** |
| 視点リセット | `R`、**RESET**、または何も無い場所をダブルクリック | リセットボタン、または何も無い場所をダブルタップ |
| UI の非表示／再表示 | `H` または **HIDE**（右下隅のクリックでも復帰） | 非表示ボタン → 右下隅をタップで復帰 |
| 全画面 | 全画面ボタン | 全画面ボタン（対応端末のみ） |

URL に `?debug=1` を付けると、解像度・フレームレート・ドローコール・三角形数・テクスチャ品質を表示します。

## 動作環境

- WebGL 2 に対応したブラウザ（最新の Chrome・Edge・Firefox・Safari〔macOS / iOS 15 以降〕）。
- 初回アクセス時に約 17 MB（ジオラマモデルとベイク済みテクスチャ）を読み込みます。
- PC では **HIGH**（PixelRatio 上限 2・60 fps・チルトシフトレンズ）、スマートフォン・タブレット・小画面では **LITE**（PixelRatio 1・30 fps・レンズぼけ無し・軽量テクスチャ・粒子半減）で始まり、リロードなしでいつでも切り替えられます。
- タブが非表示のあいだは描画と音を自動で停止します。

## クレジットとライセンス

- 作者: [Yoshi / よっしぃ](https://github.com/yoshi-visuals) — X [@yoshi_visuals](https://x.com/yoshi_visuals)
- 使用ライブラリ: [three.js](https://github.com/mrdoob/three.js) r187 — MIT License（[`vendor/three/LICENSE`](vendor/three/LICENSE)）
- コード・映像：© Yoshi. All Rights Reserved. ブラウザでの閲覧・試用はご自由にどうぞ。再配布・転載・改変しての再公開・商用利用は禁止します。

# Borrowed Mountains

[![Borrowed Mountains](ogp.jpg)](https://yoshi-visuals.github.io/dioramas/borrowed-mountains/)

**YOSHI / DIORAMAS — No. 06**

- Live demo: https://yoshi-visuals.github.io/dioramas/borrowed-mountains/
- DIORAMAS: https://yoshi-visuals.github.io/dioramas/

A wooden crane holds a snowcapped mountain and a green hill in a pair of cloth slings. A little bird perches above a red-roofed cottage. Follow the waterfall down past the edge of the island and watch a single large drop swell, break free and land in a celadon basin. Beside the crane, a clay elephant blows a rain cloud from its trunk.

Across the garden, a five-story tower holds a different landscape on each floor. Climb from the artist’s studio to a pasture with sheep and a windmill. At the shore, look for a lighthouse, a sailboat and a jar of fireflies. A fox watches over a suspension bridge in an autumn gorge. At the top, three giant leaves shelter a rooftop observatory.

Everything on screen is rendered in real time directly in your browser with [Three.js](https://threejs.org/) and WebGL 2—not a pre-rendered video and not AI-generated video.

## Controls

| Action | Mouse / keyboard | Touch |
| --- | --- | --- |
| Orbit | Drag | Drag with one finger |
| 3D focus zoom | Scroll wheel (zooms toward the point under the cursor) | Pinch with two fingers (zooms toward the pinch point) |
| Motion on / off | `Space` or **MOTION** (pauses / resumes in place) | Tap **MOTION** |
| Render mode (Final / Clay / Wire / Split) | `1` `2` `3` `4` or bottom bar | Tap **FINAL** / **CLAY** / **WIRE** / **SPLIT** |
| Compare in Split | Drag the divider; click the left pill to toggle **WIRE ⇄ CLAY** | Drag the divider; tap the left pill to toggle **WIRE ⇄ CLAY** |
| Render quality | Click **LITE** / **HIGH** | Tap **LITE** / **HIGH** |
| Reset view | `R`, **RESET**, or double-click | Tap reset icon |
| Hide / show interface | `H` or **HIDE** (press `H` or click the bottom-right corner to restore) | Tap hide icon (tap the bottom-right corner to restore) |
| Fullscreen | Click the corner-frame icon (bottom right) | Supported browsers via corner-frame icon |

Append `?debug` to the URL to show live resolution, DPR, FPS, draw call count, and triangle count.

## Requirements

- A modern browser with **WebGL 2** enabled.
- Initial download: about 30 MB (a single optimized `diorama.glb` plus the runtime bundle).
- Automatic quality: starts in **HIGH** (up to 2× DPR, 60 fps) on desktop and **LITE** (1× DPR, 30 fps) on touch or compact screens, and can be switched at any time without reloading.
- Rendering pauses automatically when the tab is hidden or loses focus.

## Credits & License

- Author: [Yoshi / よっしぃ](https://github.com/yoshi-visuals) — X [@yoshi_visuals](https://x.com/yoshi_visuals)
- Libraries: [three.js](https://github.com/mrdoob/three.js) r180 (MIT License, [`vendor/three/LICENSE`](vendor/three/LICENSE)) and [meshoptimizer](https://github.com/zeux/meshoptimizer) (MIT License, [`vendor/meshoptimizer/LICENSE`](vendor/meshoptimizer/LICENSE))
- Code and visuals: © Yoshi. All Rights Reserved. Free to view and explore in the browser; redistribution, re-uploading, modified republication, and commercial use are not permitted.

---

# Borrowed Mountains（日本語）

[![Borrowed Mountains](ogp.jpg)](https://yoshi-visuals.github.io/dioramas/borrowed-mountains/)

**YOSHI / DIORAMAS — No. 06**

- ライブデモ: https://yoshi-visuals.github.io/dioramas/borrowed-mountains/
- DIORAMAS トップ: https://yoshi-visuals.github.io/dioramas/

木のクレーンが、二本の布スリングで雪山と緑の丘を吊り上げています。赤い屋根の家の上には小鳥が一羽。滝の流れをたどると、島の縁からこぼれた水が大きなひとしずくになり、青磁の水盤に落ちていきます。クレーンのそばでは、粘土のゾウが鼻から雨雲を吹き出しています。

庭の向こうに立つ5層のタワーは、階ごとに違う風景が広がります。アトリエから一つ上がると、羊のいる牧場と風車。その上は、灯台と帆船、ホタルを入れた瓶のある海辺です。紅葉の渓谷では、キツネが吊り橋を見守っています。最上階には、3枚の巨大な葉に覆われた屋上天文台があります。

録画動画でも動画生成 AI でもなく、[Three.js](https://threejs.org/) と WebGL 2 によってブラウザ上でリアルタイムに描画しています。

## 操作方法

| 操作 | マウス / キーボード | タッチ |
| --- | --- | --- |
| 視点を回す（Orbit） | ドラッグ | 1 本指でドラッグ |
| 3D 焦点ズーム | ホイール（カーソル先の立体上の点へ寄る） | 2 本指ピンチ（挟んだ点へ寄る） |
| 動きのオン / オフ | `Space` または **MOTION**（その場で一時停止 / 再開） | **MOTION** をタップ |
| 表示切替（Final / Clay / Wire / Split） | `1` `2` `3` `4` または下部バー | **FINAL** / **CLAY** / **WIRE** / **SPLIT** をタップ |
| Split 比較 | 分割線をドラッグ、左ラベルで **WIRE ⇄ CLAY** 切替 | 分割線をドラッグ、左ラベルをタップして **WIRE ⇄ CLAY** 切替 |
| 描画品質 | **LITE** / **HIGH** をクリック | **LITE** / **HIGH** をタップ |
| 視点リセット | `R`・**RESET**・ダブルクリック | リセットアイコンをタップ |
| UI の表示 / 非表示 | `H`・**HIDE**（`H` または画面右下隅クリックで復帰） | 非表示アイコン（画面右下隅タップで復帰） |
| 全画面表示 | 右下の四隅フレームアイコン | 対応ブラウザで四隅フレームアイコン |

URL の末尾に `?debug` を付けると、解像度・DPR・FPS・ドローコール数・三角形数が表示されます。

## 動作環境

- **WebGL 2** に対応したモダンブラウザ。
- 初回読み込みサイズ: 約 30 MB（最適化された単一 `diorama.glb` と実行スクリプトの合計）。
- 描画品質の自動選択: PC では **HIGH**（DPR 上限 2・60 fps）、タッチ端末や狭い画面では **LITE**（DPR 1・30 fps）で起動し、リロードなしでいつでも切り替えられます。
- タブが非表示または非フォーカスのときは描画を自動停止します。

## クレジットとライセンス

- 制作: [Yoshi / よっしぃ](https://github.com/yoshi-visuals) — X [@yoshi_visuals](https://x.com/yoshi_visuals)
- 使用ライブラリ: [three.js](https://github.com/mrdoob/three.js) r180（MIT License, [`vendor/three/LICENSE`](vendor/three/LICENSE)）、[meshoptimizer](https://github.com/zeux/meshoptimizer)（MIT License, [`vendor/meshoptimizer/LICENSE`](vendor/meshoptimizer/LICENSE)）
- Code and visuals: © Yoshi. All Rights Reserved.（ブラウザ上での閲覧・試用は自由です。無断での再配布・転載・改変再公開・商用利用は禁止します。）

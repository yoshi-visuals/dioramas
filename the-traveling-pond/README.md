# The Traveling Pond

[![The Traveling Pond](ogp.jpg)](https://yoshi-visuals.github.io/dioramas/the-traveling-pond/)

**YOSHI / DIORAMAS — No. 04**

[Live demo](https://yoshi-visuals.github.io/dioramas/the-traveling-pond/) · [YOSHI / DIORAMAS](https://yoshi-visuals.github.io/dioramas/)

A real-time interactive 3D miniature diorama crafted in the look of hand-sculpted matte clay and translucent cast resin. A stucco house perched on terracotta-patched legs straddles a self-contained traveling pond—complete with four swimming fish, a wading bird pecking ripples across the meniscus, a mouse peering out from a suspended glass dome, a resting turtle, a snail on a stone, a swaying brass water gauge, drifting chimney puffs, and rooftop lotus bowls spilling single droplets back into the water. Everything is rendered in real time in your browser with Three.js and WebGL 2—not a pre-rendered recording or AI-generated video.

## Controls

| Action | Mouse / keyboard | Touch |
| --- | --- | --- |
| Orbit 360° | Left-drag | 1-finger drag |
| 3D focal zoom | Scroll wheel, trackpad pinch, or middle-button drag | 2-finger pinch |
| Reset view | Double-click, `R`, or `RESET` | Tap `RESET` |
| Pause / resume motion | `Space` or `MOTION` | Tap `MOTION` |
| Switch view mode (`FINAL` / `CLAY` / `WIRE` / `SPLIT`) | `1` · `2` · `3` · `4`, or bottom bar | Tap bottom bar |
| Adjust split comparison (`SPLIT`) | Drag divider (`←` / `→` when focused); click `WIRE ⇄` / `CLAY ⇄` to switch the left pass | Drag divider; tap `WIRE ⇄` / `CLAY ⇄` |
| Switch quality (`LITE` / `HIGH`) | Click `LITE` / `HIGH` | Tap `LITE` / `HIGH` |
| Hide / restore UI | `H`, `HIDE`, or click bottom-right corner | Tap `HIDE`; tap bottom-right corner to restore |
| Fullscreen | Click fullscreen icon | Tap fullscreen icon (where supported) |

Append `?debug` to the URL to display live render statistics in the bottom-left corner (drawing buffer resolution, FPS or `PAUSED`, draw calls, and triangle count) and expose the inspection handle on `window.__DIORAMA`.

## Requirements

- **Initial download size**: ~24 MB (measured **24.23 MB** — `assets/diorama.glb` 23.53 MB + `app.min.js` 697.9 KB + `index.html` 27.3 KB).
- **Browser**: Modern desktop or mobile browser supporting **WebGL 2**, **WebAssembly**, and **WebP** (Chrome, Safari, Firefox, Edge).
- **Automatic `LITE` / `HIGH` switching**: Automatically starts in `LITE` (1× DPR, 30 FPS cap) on touch devices or compact viewports (`< 760px` width or `< 600px` short side), and `HIGH` (up to 2× DPR, 60 FPS cap) on desktop. You can switch manually at any time from the top bar.
- **Automatic pause**: Animation and rendering automatically pause when the browser tab is hidden or the window loses focus to reduce GPU usage. Pausing `MOTION` also halts idle GPU rendering while the camera is still.

## Credits & License

- **Author**: [Yoshi / よっしぃ](https://github.com/yoshi-visuals) — X [@yoshi_visuals](https://x.com/yoshi_visuals)
- **Libraries**:
  - [three.js](https://threejs.org/) r180 — MIT License ([`vendor/three/LICENSE`](vendor/three/LICENSE))
  - [meshoptimizer](https://github.com/zeux/meshoptimizer) decoder — MIT License ([`vendor/meshoptimizer/LICENSE`](vendor/meshoptimizer/LICENSE))
- **Code and visuals: © Yoshi. All Rights Reserved.** You are free to view and try this demo in your browser. Unauthorized redistribution, reposting, republishing modified versions, and commercial use are prohibited. Bundled third-party libraries remain licensed under their respective MIT licenses.

---

# The Traveling Pond（日本語）

[![The Traveling Pond](ogp.jpg)](https://yoshi-visuals.github.io/dioramas/the-traveling-pond/)

**YOSHI / DIORAMAS — No. 04**

[ライブデモを開く](https://yoshi-visuals.github.io/dioramas/the-traveling-pond/) · [YOSHI / DIORAMAS トップ](https://yoshi-visuals.github.io/dioramas/)

手捏ねのマットな粘土と透明レジンの質感で仕上げた、リアルタイム鑑賞用 360° 3D ミニチュアジオラマです。漆喰とテラコッタの剥がれをまとった家の脚の下を、そのままの形を保った透明な池がくぐり抜けています。水中を泳ぐ 4 匹の魚、水面に波紋を広げる水鳥、ガラス球の中から覗き込むネズミ、睡蓮の葉の上の亀、石の上のカタツムリ、水面に針先を落とす真鍮の測定器、煙突からの小さな煙、そして屋上の蓮皿からこぼれ落ちる雫が、ひとつの静かな風と水の流れの中で連動します。本作は Three.js と WebGL 2 によりブラウザ上でリアルタイムに描画されており、録画動画でも動画生成 AI でもありません。

## 操作方法

| 操作 | マウス / キーボード | タッチ |
| --- | --- | --- |
| 360° 回転 | 左ドラッグ | 1 本指ドラッグ |
| 3D 焦点ズーム | スクロール、トラックパッドピンチ、中ボタンドラッグ | 2 本指ピンチ |
| 視点リセット | ダブルクリック、`R`、`RESET` | `RESET` をタップ |
| 動きの停止・再開 | `Space`、`MOTION` | `MOTION` をタップ |
| 表示モード切替（`FINAL` / `CLAY` / `WIRE` / `SPLIT`） | `1` · `2` · `3` · `4`、下部バー | 下部バーをタップ |
| 分割比較の操作（`SPLIT`） | 分割バーをドラッグ（フォーカス時 `←` / `→`）、`WIRE ⇄` / `CLAY ⇄` クリックで左側パス切替 | 分割バーをドラッグ、`WIRE ⇄` / `CLAY ⇄` をタップ |
| 描画品質切替（`LITE` / `HIGH`） | `LITE` / `HIGH` をクリック | `LITE` / `HIGH` をタップ |
| UI 非表示・復帰 | `H`、`HIDE`、右下隅クリックで復帰 | `HIDE` をタップ、右下隅タップで復帰 |
| フルスクリーン | フルスクリーンアイコンをクリック | フルスクリーンアイコンをタップ（対応環境のみ） |

URL の末尾に `?debug` を付けると、左下にリアルタイムの描画情報（描画解像度、FPS または `PAUSED`、ドローコール数、三角形数）が表示され、検証用ハンドル `window.__DIORAMA` が有効になります。

## 動作環境

- **初回ダウンロードサイズ**: 約 24 MB（実測 **24.23 MB** — `assets/diorama.glb` 23.53 MB + `app.min.js` 697.9 KB + `index.html` 27.3 KB）。
- **対応ブラウザ**: **WebGL 2**・**WebAssembly**・**WebP** に対応した最新のデスクトップ／モバイルブラウザ（Chrome、Safari、Firefox、Edge）。
- **自動 `LITE` / `HIGH` 切替**: タッチ端末や画面が小さい環境（幅 760px 未満または短辺 600px 未満）では `LITE`（1× DPR / 上限 30 FPS）、デスクトップ環境では `HIGH`（最大 2× DPR / 上限 60 FPS）で自動起動します。上部バーからいつでも手動切替できます。
- **自動停止**: ブラウザタブが非表示になったときやウィンドウが非フォーカスになったときは、描画とアニメーションを自動停止して GPU 負荷を抑えます。また `MOTION` を停止すると、カメラ静止中は余分な描画を止めます。

## クレジットとライセンス

- **作者**: [Yoshi / よっしぃ](https://github.com/yoshi-visuals) — X [@yoshi_visuals](https://x.com/yoshi_visuals)
- **ライブラリ**:
  - [three.js](https://threejs.org/) r180 — MIT License（[`vendor/three/LICENSE`](vendor/three/LICENSE)）
  - [meshoptimizer](https://github.com/zeux/meshoptimizer) decoder — MIT License（[`vendor/meshoptimizer/LICENSE`](vendor/meshoptimizer/LICENSE)）
- **Code and visuals: © Yoshi. All Rights Reserved.** ブラウザ上での閲覧・試用は自由です。本作のコード・3D モデル・テクスチャ・シェーダー・映像表現の無断再配布、転載、改変再公開、および商用利用を禁じます。同梱のサードパーティ製ライブラリは各 MIT ライセンスに従います。

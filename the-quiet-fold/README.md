# The Quiet Fold

[![The Quiet Fold](ogp.jpg)](https://yoshi-visuals.github.io/dioramas/the-quiet-fold/)

**YOSHI / DIORAMAS — No. 05**

- **Live Demo:** https://yoshi-visuals.github.io/dioramas/the-quiet-fold/
- **DIORAMAS:** https://yoshi-visuals.github.io/dioramas/

## About

A quiet miniature world tucked beneath a peeled-back fold of meadow. Crafted in clay, washi paper, dried plaster, carved wood, and aged brass, this diorama breathes with passing gusts—swaying roots, lanterns, parasols, grass, ripples, drifting fluff, and three small inhabitants reacting to the wind and to one another.

This work is rendered in real time in the browser with Three.js and WebGL 2—it is not a pre-rendered video and not AI-generated video.

## Controls

| Action | Mouse & Keyboard | Touch |
| --- | --- | --- |
| **Orbit** | Left drag | 1-finger drag |
| **3D Focus Zoom** | Scroll wheel or middle-button vertical drag (zooms toward cursor; zooming out returns focus to island center) | 2-finger pinch |
| **Render Modes** | `FINAL` · `CLAY` · `WIRE` · `SPLIT` buttons, or keys `1` `2` `3` `4` | Tap mode bar |
| **Split Comparison** | Drag divider line or center handle; click left label (`WIRE ⇄` / `CLAY ⇄`); keys `←` / `→` (`Shift` for larger step) | Drag divider or handle; tap left label (`WIRE ⇄` / `CLAY ⇄`) |
| **Motion Pause** | `MOTION` button or `Space` (0-GPU idle when paused) | Tap `MOTION` |
| **Quality Profile** | `LITE / HIGH` toggle (live switch without reload) | Tap `LITE / HIGH` |
| **Reset View** | `RESET` button, `R` key, or double-click canvas | Tap reset icon |
| **Hide UI** | `HIDE` button or `H` key (press `H` or click bottom-right corner to restore) | Tap hide icon (tap bottom-right corner to restore) |
| **Fullscreen** | Four-corner frame icon button (shown when supported) | Tap four-corner frame icon (when supported) |
| **Debug Stats** | Append `?debug` to the URL (`resolution · DPR · FPS · DC · triangles`) | Append `?debug` to the URL |

## Requirements

- **Browser:** Modern desktop or mobile browser with **WebGL 2** support.
- **Initial Download:** Approx. **18 MB** (single meshopt-compressed GLB with full-resolution WebP textures).
- **Quality Profiles:**
  - **HIGH:** Up to `2×` DPR, `60 fps` cap (selected automatically on desktop).
  - **LITE:** `1×` DPR, `30 fps` cap (selected automatically on touch devices or narrow viewports).
  - Switchable live at any time without reloading.
- **Power Saving:** Automatically pauses rendering when the tab is hidden or unfocused, and enters **0-GPU idle** when `MOTION` is off and the camera is still.

## Credits & License

- **Artwork, Modeling, Shading & Code:** Yoshi / よっしぃ ([GitHub](https://github.com/yoshi-visuals) · [X `@yoshi_visuals`](https://x.com/yoshi_visuals))
- **Third-Party Libraries:**
  - [three.js r188](https://threejs.org/) — MIT License ([`vendor/three/LICENSE`](vendor/three/LICENSE))
  - [meshoptimizer](https://meshoptimizer.org/) — MIT License ([`vendor/meshoptimizer/LICENSE`](vendor/meshoptimizer/LICENSE))

Code and visuals: © Yoshi. All Rights Reserved. Free to view and explore in the browser; redistribution, re-uploading, modified republication, and commercial use are not permitted.

---

# The Quiet Fold（日本語）

[![The Quiet Fold](ogp.jpg)](https://yoshi-visuals.github.io/dioramas/the-quiet-fold/)

**YOSHI / DIORAMAS — No. 05**

- **Live Demo:** https://yoshi-visuals.github.io/dioramas/the-quiet-fold/
- **DIORAMAS:** https://yoshi-visuals.github.io/dioramas/

## 作品について

めくれた草原の下に広がる小さな裏世界。紙粘土・和紙・乾燥石膏・削り木・くすみ真鍮のクラフト質感で仕上げたミニチュアジオラマです。そよ風と突風に揺れる根・ランタン・和紙の傘・草花・水面のさざ波・漂う綿毛、そして風に連鎖して息づく 3 体の小さな生きものたちの掛け合いを、好きな角度から眺めることができます。

本作品は録画動画でも動画生成 AI でもなく、Three.js と WebGL 2 を用いてブラウザ上でリアルタイムに描画しています。

## 操作方法

| 操作 | マウス・キーボード | タッチ |
| --- | --- | --- |
| **回転** | 左ドラッグ | 1 本指ドラッグ |
| **3D 焦点ズーム** | ホイールまたは中ボタン縦ドラッグ（カーソル位置へ拡大、引くと島の中央へ戻る） | 2 本指ピンチ |
| **表示モード** | `FINAL` · `CLAY` · `WIRE` · `SPLIT` ボタン、または `1` `2` `3` `4` キー | 下部モードバーをタップ |
| **分割比較** | 分割線または中央ハンドルをドラッグ、左ラベル（`WIRE ⇄` / `CLAY ⇄`）をクリック、`←` / `→` キー（`Shift` 併用で大きく移動） | 分割線またはハンドルをドラッグ、左ラベル（`WIRE ⇄` / `CLAY ⇄`）をタップ |
| **動きの停止・再開** | `MOTION` ボタンまたは `Space` キー（停止中は 0-GPU 待機） | `MOTION` をタップ |
| **画質切替** | `LITE / HIGH` トグル（リロード不要で即時切替） | `LITE / HIGH` をタップ |
| **視点リセット** | `RESET` ボタン、`R` キー、または画面ダブルクリック | リセットアイコンをタップ |
| **UI 完全非表示** | `HIDE` ボタンまたは `H` キー（`H` キーまたは右下隅クリックで復帰） | 非表示アイコンをタップ（右下隅タップで復帰） |
| **フルスクリーン** | 四隅フレームアイコンボタン（対応環境のみ表示） | 四隅フレームアイコンをタップ（対応環境のみ表示） |
| **統計表示** | URL 末尾に `?debug` を付与（解像度・DPR・FPS・DC・三角形数） | URL 末尾に `?debug` を付与 |

## 動作環境

- **ブラウザ:** **WebGL 2** 対応のモダンなデスクトップ／モバイルブラウザ。
- **初回読み込み:** 約 **18 MB**（meshopt 圧縮 GLB とフル解像度 WebP テクスチャを 1 ファイルに統合）。
- **画質プロファイル:**
  - **HIGH:** DPR 上限 `2×`・`60 fps` 上限（デスクトップで自動選択）。
  - **LITE:** DPR `1×`・`30 fps` 上限（タッチ端末・狭幅画面で自動選択）。
  - リロード不要でいつでも切り替え可能。
- **省電力動作:** タブ非表示・ウィンドウ非フォーカス時は描画を自動停止し、`MOTION` オフかつカメラ静止時は **0-GPU 待機** に移行します。

## クレジットとライセンス

- **制作・モデリング・シェーディング・実装:** Yoshi / よっしぃ ([GitHub](https://github.com/yoshi-visuals) · [X `@yoshi_visuals`](https://x.com/yoshi_visuals))
- **利用ライブラリ:**
  - [three.js r188](https://threejs.org/) — MIT License ([`vendor/three/LICENSE`](vendor/three/LICENSE))
  - [meshoptimizer](https://meshoptimizer.org/) — MIT License ([`vendor/meshoptimizer/LICENSE`](vendor/meshoptimizer/LICENSE))

Code and visuals: © Yoshi. All Rights Reserved.（ブラウザ上での閲覧・試用は自由です。無断での再配布・転載・改変再公開・商用利用は禁止します。）

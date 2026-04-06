# E2E テスト拡充計画

## 現状分析

### 既存E2Eテスト (4ファイル / 15テストケース)

| ファイル | テスト数 | 内容 |
|---------|---------|------|
| `e2e/map.spec.ts` | 5 | Canvas表示、`container.geoloniaMap`保持、タイル描画(WebGLピクセル検証)、コンソールエラー無し、`window.map`公開 |
| `e2e/external-style.spec.ts` | 3 | 外部スタイルURL表示、スタイルリクエスト検証、タイル描画 |
| `e2e/geolonia-style.spec.ts` | 4 | Geoloniaスタイル取得、Canvas表示、タイル描画、コンソールエラー無し |
| `e2e/marker-popup.spec.ts` | 3 | デフォルトマーカー描画、`geolonia-clickable-marker`クラス、マーカー色適用 |

### テストページ (example/ ディレクトリ、各HTMLに対応するTSエントリポイント)

| ファイル | 用途 |
|---------|------|
| `example/index.html` + `example/main.ts` | 基本地図 (外部スタイル、コントロール無効) |
| `example/external-style.html` + `example/external-style.ts` | 外部スタイルURL |
| `example/geolonia-style.html` + `example/geolonia-style.ts` | Geoloniaスタイル + APIキー |
| `example/marker-popup.html` + `example/marker-popup.ts` | マーカー・ポップアップ |

### ヘルパー関数 (`e2e/helper.ts`)

| 関数名 | 概要 |
|--------|------|
| `waitForMapLoad(page)` | canvasの表示 + `map.loaded()` 完了を待つ |
| `readCanvasPixelsUpperHalf(page)` | WebGLで上半分の非白ピクセルを検出 |
| `collectConsoleErrors(page)` | アプリケーションレベルのコンソールエラーを収集 |

### Playwright設定 (`playwright.config.ts`)

- `testDir: "./e2e"` / `baseURL: "http://localhost:5174"`
- WebGL: SwiftShader (`--use-gl=angle --use-angle=swiftshader`)
- Viteでdev server起動 (`npx vite --config vite.config.ts`)

### ユニットテストでカバー済みの領域

- `keyring.ts`: APIキーパース、ステージ設定、スタイル判定
- `util.ts`: `isURL`, `getStyle`, `getLang`, `parseControlOption`, `sanitizeDescription` 等
- `simplestyle.ts`: GeoJSON読み込み、クラスタ、`fitBounds`
- `geolonia-logo.ts`: ロゴコントロール
- `maplibre-util.ts`: DOMユーティリティ

### ユニットテストでカバーされていない領域 (E2Eで埋めるべきギャップ)

- `geolonia-map.ts` (428行) — コンストラクタ、transformRequest、コントロール配置、マーカー、ポップアップ、3D、ジェスチャー、エラーハンドリング、`setStyle()`、`remove()`
- `simplestyle-vector.ts` (257行) — ベクトルタイル描画全般
- `controls/attribution.ts` (404行) — Shadow DOM内カスタムAttribution

---

## API概要 (テスト設計の前提)

本ライブラリはプログラマティックAPIのみ提供する。DOM属性(`data-*`)による設定は存在しない。

```typescript
const map = new GeoloniaMap({
  container: "#map",        // CSS selector or HTMLElement
  style: "geolonia/basic-v2", // 論理名 or URL
  apiKey: "YOUR-API-KEY",
  center: [139.7671, 35.6812],
  zoom: 14,
  lang: "ja",               // "ja" | "en" | "auto"
  marker: true,
  markerColor: "#FF0000",
  openPopup: true,
  customMarker: "#custom-el",
  gestureHandling: true,
  navigationControl: true,   // boolean | ControlPosition
  fullscreenControl: false,
  scaleControl: false,
  geolocateControl: false,
  geoloniaControl: true,
  geojson: "https://...",    // URL or GeoJSON object
  cluster: true,
  simpleVector: "https://...",
  "3d": true,
  loader: true,
});
```

---

## テスト拡充計画

### 優先度 P0: 基本機能の網羅

#### 1. コンストラクタオプション (`e2e/options.spec.ts`)

**テストページ**: `example/options.html` + `example/options.ts` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 1.1 | `center` / `zoom` の指定 | `map.getCenter()`, `map.getZoom()` が指定値と一致 |
| 1.2 | `minZoom` / `maxZoom` の指定 | ズーム範囲が制限される |
| 1.3 | `bearing` / `pitch` の指定 | `map.getBearing()`, `map.getPitch()` が指定値と一致 |
| 1.4 | `hash: true` でURLハッシュ反映 | URLフラグメントにズーム/座標が出力される |
| 1.5 | `lang: "en"` でスタイルURLに言語パラメータ | resolvedなスタイルURLに `lang=en` が含まれる |
| 1.6 | CSSセレクタ `"#map"` でコンテナ解決 | 地図が描画される |
| 1.7 | DOM要素を直接渡してコンテナ解決 | 地図が描画される |

#### 2. マーカーとポップアップの拡充 (`e2e/marker-popup.spec.ts` 既存に追加)

**テストページ**: `example/marker-popup.html` + `example/marker-popup.ts` (既存を拡張)

| # | テストケース | 既存/新規 | 検証内容 |
|---|------------|---------|---------|
| 2.1 | デフォルトマーカー表示 | 既存 | `.geolonia-default-marker` 要素が存在 |
| 2.2 | `geolonia-clickable-marker` クラス | 既存 | マーカー要素にクラスが付与 |
| 2.3 | マーカー色適用 | 既存 | SVGのfill色が反映 |
| 2.4 | `marker: false` でマーカー非表示 | 新規 | マーカー要素が存在しない |
| 2.5 | `openPopup: true` でポップアップが初期表示 | 新規 | `dataset.popupContent` 設定時にポップアップが開いている |
| 2.6 | `customMarker` でカスタムマーカー要素 | 新規 | 指定CSSセレクタの要素がマーカーとして使用される |
| 2.7 | マーカークリックでポップアップ開閉 | 新規 | クリックでポップアップがtoggle |

#### 3. コントロールウィジェット (`e2e/controls.spec.ts`)

**テストページ**: `example/controls.html` + `example/controls.ts` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 3.1 | デフォルトでNavigationControl表示 (`navigationControl` 未指定) | `.maplibregl-ctrl-zoom-in` が存在 |
| 3.2 | `navigationControl: false` で非表示 | ナビゲーション要素が無い |
| 3.3 | `fullscreenControl: true` | フルスクリーンボタンが表示 |
| 3.4 | `scaleControl: true` | スケールバーが表示 |
| 3.5 | `geolocateControl: true` | 位置情報ボタンが表示 |
| 3.6 | コントロール位置指定 (`navigationControl: "top-left"`) | 指定位置にコントロールが配置 |
| 3.7 | GeoloniaControlにロゴが表示 (`geoloniaControl` デフォルト) | `.geolonia-ctrl` 内にロゴリンク |
| 3.8 | `geoloniaControl: false` でロゴ非表示 | `.geolonia-ctrl` が無い |

---

### 優先度 P1: 認証とデータ表示

#### 4. APIキー・transformRequest (`e2e/authentication.spec.ts`)

**テストページ**: `example/geolonia-style.html` (既存を活用) + `example/auth-external.html` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 4.1 | `apiKey` オプションがタイルリクエストに反映 | リクエストURLに `key=` パラメータ |
| 4.2 | セッションIDがタイルリクエストに付与 | リクエストURLに `sessionId=` パラメータ |
| 4.3 | Geoloniaドメイン以外のURLにはキーを付与しない | 外部タイルURLに `key` / `sessionId` が無い |
| 4.4 | `stage` オプションがAPIパスに反映 | リクエストURLに指定ステージが含まれる |

#### 5. GeoJSON / SimpleStyle表示 (`e2e/geojson.spec.ts`)

**テストページ**: `example/geojson.html` + `example/geojson.ts` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 5.1 | `geojson` URLでGeoJSON読み込み | ソースとレイヤーが追加される |
| 5.2 | `geojson` にGeoJSONオブジェクトを直接渡す | データが描画される |
| 5.3 | `cluster: true` でクラスタ表示 | クラスタ関連レイヤーが存在 |
| 5.4 | `center` 未指定時に `fitBounds()` が発動 | ビューポートがGeoJSONの範囲に収まる |
| 5.5 | GeoJSON取得失敗時のエラーハンドリング | コンソールエラーがあるがクラッシュしない |

#### 6. ベクトルタイル / SimpleStyleVector (`e2e/vector-tiles.spec.ts`)

**テストページ**: `example/simple-vector.html` + `example/simple-vector.ts` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 6.1 | `simpleVector` でベクトルタイル読み込み | ベクトルソースが追加される |
| 6.2 | 自動ズーム (fitBounds) | タイル読み込み後にboundsが調整される |
| 6.3 | フィーチャークリックでポップアップ | ベクトルタイルのフィーチャーでポップアップ表示 |

---

### 優先度 P2: UIとライフサイクル

#### 7. ジェスチャーハンドリング (`e2e/gesture-handling.spec.ts`)

**テストページ**: `example/gesture.html` + `example/gesture.ts` (新規、ページをスクロール可能にする)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 7.1 | `gestureHandling: true` (デフォルト) でスクロール可能ページではホイールズーム無効 | スクロール可能ページでホイールイベントで地図がズームしない |
| 7.2 | `gestureHandling: false` でホイールズーム有効 | ホイールイベントで地図がズームする |

#### 8. ローダーアニメーション (`e2e/loader.spec.ts`)

**テストページ**: `example/loader.html` + `example/loader.ts` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 8.1 | `loader: true` (デフォルト) で読み込み中にローダー表示 | `.loading-geolonia-map` 要素が一時的に存在 |
| 8.2 | ロード完了後にローダーが消える | `map.loaded()` 後に `.loading-geolonia-map` が無い |
| 8.3 | `loader: false` でローダー非表示 | `.loading-geolonia-map` が最初から無い |

#### 9. 複数地図 (`e2e/multiple-maps.spec.ts`)

**テストページ**: `example/multiple-maps.html` + `example/multiple-maps.ts` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 9.1 | 同一ページに複数の `GeoloniaMap` | 全地図が独立して描画される |
| 9.2 | 異なるスタイルの地図を同時表示 | 各地図が正しいスタイルを使用 |
| 9.3 | 同一コンテナに対する二重初期化を防止 | `container.geoloniaMap` により既存インスタンスが返る |

#### 10. `setStyle()` / `remove()` ライフサイクル (`e2e/lifecycle.spec.ts`)

**テストページ**: `example/lifecycle.html` + `example/lifecycle.ts` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 10.1 | `setStyle()` でスタイル動的切替 | 新しいスタイルのタイルがリクエストされる |
| 10.2 | `setStyle()` に論理名 (`geolonia/basic-v2`) を渡す | CDN URLに解決される |
| 10.3 | `remove()` でコンテナから地図を削除 | canvasが消え、`container.geoloniaMap` が `undefined` |

---

### 優先度 P3: 3DとAttribution

#### 11. 3Dモード (`e2e/3d-layers.spec.ts`)

**テストページ**: `example/3d.html` + `example/3d.ts` (新規)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 11.1 | `"3d": true` 指定時 | スタイル内の `visible-on-3d` メタデータレイヤーが `visible` に切り替わる |
| 11.2 | `hide-on-3d` メタデータのレイヤーが非表示 | レイヤーの visibility が `none` |

#### 12. カスタムAttribution (`e2e/attribution.spec.ts`)

**テストページ**: `example/index.html` (既存を活用)

| # | テストケース | 検証内容 |
|---|------------|---------|
| 12.1 | Shadow DOM内にAttributionが表示 | Shadow root 内に attribution テキストが存在 |
| 12.2 | MapLibreデフォルトAttributionが無効化 | `.maplibregl-ctrl-attrib` が無い |

---

## 実装方針

### ヘルパー関数の拡充 (`e2e/helper.ts`)

現状の3関数に加え、以下のヘルパーを追加:

```typescript
// 特定セレクタで地図のロード完了を待つ (複数地図対応)
async function waitForMapLoadOn(page: Page, containerSelector: string): Promise<void>

// ネットワークリクエストのインターセプト・検証
async function interceptRequests(page: Page, urlPattern: string | RegExp): Promise<Request[]>

// 特定のレイヤーが存在するか検証
async function hasLayer(page: Page, layerId: string): Promise<boolean>

// 特定のソースが存在するか検証
async function hasSource(page: Page, sourceId: string): Promise<boolean>

// ポップアップの表示確認
async function isPopupVisible(page: Page): Promise<boolean>
```

### テストページの構造

各テストページは以下のパターンで作成する:

```html
<!-- example/xxx.html -->
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>XXX E2E</title>
  <style>
    #map { width: 100%; height: 400px; }
  </style>
</head>
<body>
  <div id="map"></div>
  <script type="module" src="/xxx.ts"></script>
</body>
</html>
```

```typescript
// example/xxx.ts
import "maplibre-gl/dist/maplibre-gl.css";
import "../src/assets/style.css";
import { GeoloniaMap } from "../src/index";

const map = new GeoloniaMap({
  container: "#map",
  // ... テスト固有のオプション
});

(window as unknown as Record<string, unknown>).map = map;
```

### Vite マルチページ設定

`vite.config.ts` に `example/` 配下の新規HTMLページをエントリポイントとして追加する必要がある場合は、Viteのデフォルトのファイルサーブ機能で十分か確認する。現状の設定で `example/` がルートとして動作しているため、新規HTMLファイルは追加するだけで参照可能。

### テスト実行の安定性

- **タイムアウト**: `LOAD_TIMEOUT = 15000` (helper.ts) + Playwright全体 `timeout: 30000`
- **WebGL**: SwiftShaderによるソフトウェアレンダリング (CI対応)
- **ネットワーク依存の分離**: 外部タイルサーバーへの依存を最小化。可能であればPlaywright `page.route()` でモック
**逐次実行**: WebGL (SwiftShader) の計算リソース制約のため、テストは逐次実行とする。`fullyParallel` は使用しない (playwright.config.ts のデフォルト = `false`)

### ファイル構成 (最終イメージ)

```
e2e/
  map.spec.ts              (既存)
  external-style.spec.ts   (既存)
  geolonia-style.spec.ts   (既存)
  marker-popup.spec.ts     (既存、拡充)
  options.spec.ts           (新規)
  controls.spec.ts          (新規)
  authentication.spec.ts    (新規)
  geojson.spec.ts           (新規)
  vector-tiles.spec.ts      (新規)
  gesture-handling.spec.ts  (新規)
  loader.spec.ts            (新規)
  multiple-maps.spec.ts     (新規)
  lifecycle.spec.ts         (新規)
  3d-layers.spec.ts         (新規)
  attribution.spec.ts       (新規)
  helper.ts                 (既存、拡充)

example/
  index.html               (既存)
  main.ts                  (既存)
  external-style.html      (既存)
  external-style.ts        (既存)
  geolonia-style.html      (既存)
  geolonia-style.ts        (既存)
  marker-popup.html        (既存)
  marker-popup.ts          (既存、拡充)
  options.html             (新規)
  options.ts               (新規)
  controls.html            (新規)
  controls.ts              (新規)
  auth-external.html       (新規)
  auth-external.ts         (新規)
  geojson.html             (新規)
  geojson.ts               (新規)
  simple-vector.html       (新規)
  simple-vector.ts         (新規)
  gesture.html             (新規)
  gesture.ts               (新規)
  loader.html              (新規)
  loader.ts                (新規)
  multiple-maps.html       (新規)
  multiple-maps.ts         (新規)
  lifecycle.html           (新規)
  lifecycle.ts             (新規)
  3d.html                  (新規)
  3d.ts                    (新規)
```

---

## 実装順序

| フェーズ | 対象 | テスト数(目安) | 理由 |
|---------|------|-------------|------|
| **Phase 1** | #1 オプション, #2 マーカー/ポップアップ拡充, #3 コントロール | ~22 | 最も使用頻度が高い機能。既存テストの自然な拡張 |
| **Phase 2** | #4 認証, #5 GeoJSON, #6 ベクトルタイル | ~12 | データ表示と認証の中核機能 |
| **Phase 3** | #7 ジェスチャー, #8 ローダー, #9 複数地図, #10 ライフサイクル | ~11 | UI・ライフサイクル |
| **Phase 4** | #11 3D, #12 Attribution | ~4 | 高度な機能・エッジケース |

**合計: 既存15 + 新規約34 = 約49テストケース**
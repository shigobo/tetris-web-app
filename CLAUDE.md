# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

ブラウザベースのテトリスゲーム。React + TypeScript + Canvas APIで実装。詳細な仕様は `docs/SOW.md` を参照。

## 技術スタック

- **フレームワーク**: React 18+ + TypeScript 5+
- **ビルドツール**: Vite
- **レンダリング**: Canvas API
- **状態管理**: React Hooks (useReducer中心)
- **ストレージ**: LocalStorage
- **デプロイ**: 静的ホスティング (Vercel/Netlify/GitHub Pages)

## 開発コマンド

```bash
# 開発サーバー起動
npm run dev

# 本番ビルド
npm run build

# ビルド成果物をプレビュー
npm run preview

# 型チェック
npm run type-check

# Linter実行
npm run lint

# Linter自動修正
npm run lint:fix

# テスト実行
npm test

# テスト（watch モード）
npm test -- --watch

# 特定のテストファイルのみ実行
npm test -- path/to/test-file.test.ts
```

## アーキテクチャ

### モジュール構成

プロジェクトは6つのコアモジュールに分割：

1. **Game Engine** (`src/engine/`)
   - テトリミノ生成（7-bag方式）
   - 衝突検出
   - SRS回転アルゴリズム + 壁キック
   - ライン消去ロジック
   - スコア/レベル計算
   - ゲームステートマシン
   - ロックディレイ管理（0.5秒）

2. **Renderer** (`src/renderer/`)
   - Canvas描画ロジック
   - グリッド/テトリミノレンダリング
   - フレームレート制御（60fps）
   - アニメーション/エフェクト

3. **Input Handler** (`src/input/`)
   - キーボードイベント処理
   - タッチイベント処理
   - 入力デバウンス/スロットル

4. **UI Manager** (`src/ui/`)
   - スコア/レベル表示
   - Next piece プレビュー
   - ゲームメニュー
   - 設定パネル

5. **Storage** (`src/storage/`)
   - LocalStorage管理
   - ハイスコア/設定の永続化

6. **Audio** (`src/audio/`)
   - 効果音再生
   - 音量制御

### 状態管理

- **ゲーム状態**: `useReducer` で集中管理（待機/プレイ中/一時停止/ゲームオーバー）
- **グローバル設定**: Context API を使用
- 各モジュールは可能な限り純粋関数として実装し、副作用を最小化

### ゲーム仕様（重要な定数）

```typescript
// 盤面サイズ
BOARD_WIDTH = 10
BOARD_HEIGHT = 20
BOARD_HIDDEN_ROWS = 2  // 上部隠し行

// テトリミノ: I, O, T, S, Z, J, L (7種類)
// 出現方式: 7-bag (シャッフル後、順番に出現)

// 回転システム: SRS (Super Rotation System)
// 壁キック対応

// ロックディレイ
LOCK_DELAY = 500  // ms

// レベルシステム
INITIAL_LEVEL = 1
LINES_PER_LEVEL = 10

// スコア計算
// 最終スコア = 基本点 × 現在レベル
SCORE_SINGLE = 100   // 1ライン
SCORE_DOUBLE = 300   // 2ライン
SCORE_TRIPLE = 500   // 3ライン
SCORE_TETRIS = 800   // 4ライン
```

## パフォーマンス要件

- **フレームレート**: 60fps維持（ドロップ許容<1%）
- **操作レスポンス**: 50ms未満
- **ページロード**: 初回2秒未満、2回目以降1秒未満
- **対象ブラウザ**: Chrome 90+, Firefox 88+, Safari 14+

## テスト戦略

### ゲームエンジン
- テトリミノ生成（7-bag方式が正しく動作するか）
- 衝突検出（壁、床、既存ブロック）
- SRS回転 + 壁キック（各テトリミノ、各回転状態）
- ライン消去ロジック
- スコア計算（各消去パターン × レベル）

### レンダリング
- Canvas描画の正確性
- フレームレート測定

### 統合テスト
- 完全なゲームフロー（開始→プレイ→ゲームオーバー）
- キーボード/タッチ入力の統合

## コーディング規約

### TypeScript
- 厳格な型定義を使用（`strict: true`）
- `any` の使用を避ける
- インターフェースと型エイリアスを適切に使い分け

### React
- 関数コンポーネントのみ使用
- カスタムフックで共通ロジックを抽出
- `useCallback` / `useMemo` で不要な再レンダリングを防止

### パフォーマンス
- Canvas描画を `requestAnimationFrame` で最適化
- イベントリスナーの適切なクリーンアップ
- 重い計算は Web Worker への移行を検討

## 重要な実装ノート

### SRS回転システム
- 各テトリミノの4つの回転状態を定義
- 壁キックテーブルに従った補正処理
- I-pieceとその他で異なる壁キックルール

### 7-bag方式
- 7種類のテトリミノを配列に格納
- Fisher-Yatesシャッフルで順序をランダム化
- 配列を順番に消費し、空になったら再生成

### ロックディレイ
- テトリミノが着地後、0.5秒以内なら移動/回転可能
- タイマーをクリアして再設定する実装

### LocalStorage構造
```typescript
{
  highScore: number,
  settings: {
    soundEnabled: boolean,
    musicEnabled: boolean,
    // ...
  }
}
```

## 除外事項

以下は初期スコープに含まれない：
- バックエンド開発、認証、クラウドストレージ
- マルチプレイヤー機能
- 課金/広告/アクセス解析
- ネイティブモバイルアプリ

# SaaS マルチテナント・マルチアプリケーション ID プラットフォーム(HarmonyOS ArkTS 版)

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | 日本語

SaaS マルチテナント・マルチアプリケーション ID プラットフォーム(HarmonyOS ArkTS 版)(`saas-identity-platform-harmonyos`)——システム位置づけの一文(未定)。

本リポジトリは『(書籍情報未定)』のケース(未定)の実行可能な付属プロジェクトであり、書籍コードブロックの **source of truth** です。

## クイックスタート

```bash
# harmonyos スタックに応じて実際のコマンドに置き換えてください
npm install        # 依存関係インストール
npm test           # 全量テスト(Key なし / Docker なし / ネットワークなしで実行可)
npm run dev        # ローカル開発
npm run build      # 本番ビルド
```

## 機能特性

コア機能を機能ごとに列挙して説明します(`docs/functions/function-tree.md` 参照)。

## 技術スタック

| 技術 | バージョン |
| :--- | :--- |
| __STACK_DESC_LINE__ | |

> 依存バージョンは `version-lock.json` の `version_lock` と一致させており、lock 外のライブラリは導入しません。

## 関連書籍および章マッピング

| 章 | 主題 | 対応ソースファイル |
| :--- | :--- | :--- |
| (未定) | | |

## クイックリンク

- [CLAUDE.md](CLAUDE.md) — 開発規約とコーディング規範
- [システムアーキテクチャ](docs/ARCHITECTURE.md) — 構造 / 境界 / データフロー / 意思決定
- [機能仕様](docs/functions/function-tree.md) — 機能名・説明・受入基準
- [今後の開発計画](PLAN.md) — TODO とイテレーション方針
- [更新履歴](CHANGELOG.md) — バージョン変更記録

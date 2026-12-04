---
title: "Google ChromeでSharedWorkerのDevToolsを開く方法"
description: "chrome://inspect/#workers からSharedWorkerのDevToolsを開き、Console・Sources・Memoryパネルを使ってデバッグできます。"
pubDatetime: 2026-12-04T11:57:00+09:00
---

# Google ChromeでSharedWorkerのDevToolsを開く方法

Google Chromeでは、SharedWorker専用のDevToolsを開いてデバッグできます。

## 開き方

1. SharedWorkerを使用しているWebページを開く。
2. Chromeの別タブで、アドレスバーに以下のURLを入力する。

   `chrome://inspect/#workers`

3. 「Shared workers」の一覧から対象のWorkerを探す。
4. `inspect` をクリックする。

通常のページとは独立したDevToolsが開きます。

## 利用できる主な機能

- **Console**：console.log()の確認、JavaScriptの実行
- **Sources**：ソースコードの確認、ブレークポイント、ステップ実行
- **Memory**：メモリ使用量やメモリリークの調査

## Workerの種類ごとのDevToolsの開き方

| Workerの種類 | 開き方 |
|---|---|
| DedicatedWorker | DevTools → Sources → Threads |
| SharedWorker | chrome://inspect/#workers |
| ServiceWorker | DevTools → Application → Service Workers |

## 注意点

- SharedWorkerが起動していない場合は一覧に表示されない。
- SharedWorkerは複数のタブで共有されるため、通常のページとは独立してデバッグする。
- DevToolsを開いている間は、SharedWorkerのライフサイクルに影響する場合がある。
- 利用できるパネルや操作はChromeのバージョンによって異なる。

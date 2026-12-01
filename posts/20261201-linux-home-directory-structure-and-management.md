---
title: "Linuxのホームディレクトリ構成と管理"
description: "Linuxのホームディレクトリには、設定・データ・キャッシュを保存する隠しディレクトリが存在し、特に .config、.local、.cache が重要です。"
pubDatetime: 2026-12-01T15:08:00+09:00
---

## 1. ホームディレクトリの全体構造

Linuxのホームディレクトリ（/home/ユーザー名/、略称 ~）には、
通常のファイルに加え、アプリケーションの設定・データ・
キャッシュなどを保存する隠しディレクトリが存在する。

特に重要なのが .config、.local、.cache の3つである。

```text
/home/user/
├── Desktop/
├── Documents/
├── Downloads/
├── Pictures/
│
├── .config/          # アプリケーションの設定
├── .cache/           # 再生成可能なキャッシュ
├── .local/
│   ├── bin/          # ユーザー専用の実行ファイル
│   ├── share/        # アプリケーションのデータ
│   ├── state/        # 履歴・ログ・状態
│   └── lib/          # ユーザー専用のライブラリ
│
├── .ssh/             # SSHの鍵・設定
├── .gnupg/           # GPGの鍵・設定
├── .mozilla/         # Firefox関連データ
├── .bashrc           # Bashの設定
├── .bash_history     # コマンド履歴
├── .profile          # ログイン時の設定
└── .gitconfig        # Gitの設定
```

先頭に「.」が付くファイルやディレクトリは、
隠しファイルとして扱われる。

隠しファイルを含めて表示するコマンド：

```bash
ls -la ~
```

## 2. 主要ディレクトリの役割

| ディレクトリ | 用途 | 削除の安全性 |
|---|---|---|
| ~/.config | アプリの設定 | 原則残す |
| ~/.cache | 一時的なキャッシュ | 比較的安全 |
| ~/.local/share | 永続的なアプリデータ | 要注意 |
| ~/.local/state | 履歴・ログ・状態 | 用途による |
| ~/.local/bin | 実行ファイル | 要注意 |
| ~/.local/lib | ライブラリ | 要注意 |

基本的には、設定・実体データ・一時データを
別々の場所に保存するという考え方である。

## 3. .config — アプリケーションの設定

アプリケーションの動作や見た目など、
ユーザーが変更する設定を格納する。

```text
~/.config/
├── autostart/        # ログイン時の自動起動設定
├── systemd/user/     # ユーザー単位のサービス設定
├── nvim/             # Neovimの設定
├── fish/             # Fishシェルの設定
├── Code/             # VS Code関連の設定・データ
├── gtk-3.0/          # GTKの設定
└── user-dirs.dirs    # Documentsなどの保存場所の設定
```

特徴：

- アプリケーションを再インストールしても設定が残る場合が多い
- 別のPCへ環境を移行するときに重要
- バックアップの優先度が高い
- 削除すると設定が初期化される可能性がある

## 4. .local — ユーザー専用のソフトウェアとデータ

.local は、システム全体ではなく、
個々のユーザーが利用するファイルを格納する領域である。

### 4.1 .local/bin

ユーザー専用のコマンドや実行ファイルを格納する。

```text
~/.local/bin/
├── my-script
├── pipx
├── poetry
├── uv
└── black
```

管理者権限（sudo）を使わずにコマンドを導入するときなどに
利用される。

PATHに登録されていない場合は、シェルの設定ファイル
（.bashrc、.zshrcなど）に以下を追加する。

```bash
export PATH="$HOME/.local/bin:$PATH"
```

PATHの確認：

```bash
echo "$PATH"
```

コマンドの実体が存在する場所の確認：

```bash
command -v uv
```

### 4.2 .local/share

アプリケーションが継続的に使用するデータを格納する。

```text
~/.local/share/
├── applications/    # アプリの起動メニュー
├── fonts/           # ユーザー専用フォント
├── icons/           # アイコン
├── Trash/           # ゴミ箱
├── flatpak/         # Flatpakのユーザー単位のインストール
├── Steam/           # Steam関連データ
├── keyrings/        # 認証情報など
└── nvim/            # Neovimのプラグインなど
```

特徴：

- 永続的なデータを保存する
- アプリケーションの実体が含まれる場合がある
- ユーザー固有の重要なデータが含まれる
- キャッシュとは異なり、安易に削除してはいけない

### 4.3 .local/state

アプリケーションを終了しても保持しておきたい状態を格納する。

```text
~/.local/state/
├── nvim/
│   ├── log
│   ├── swap/
│   └── undo/
└── その他のアプリ/
```

主な保存内容：

- 操作履歴
- ログ
- 前回の作業状態
- ウィンドウの配置
- 編集履歴
- セッション情報

.local/share との違いは、別のPCへ移行する必要性は
比較的低いものの、普段の利用では保持しておきたい
データを格納する点にある。

### 4.4 .local/lib

ユーザー単位でインストールされたライブラリなどを格納する。

```text
~/.local/lib/
└── python3.12/
    └── site-packages/
```

Pythonのユーザー単位のパッケージなどが代表例である。

## 5. .cache — 再生成可能なデータ

処理速度を向上させたり、同じデータの再取得を避けたりする
ために使用する。

```text
~/.cache/
├── thumbnails/       # 画像のサムネイル
├── pip/              # Pythonパッケージのキャッシュ
├── mozilla/          # Firefoxのキャッシュ
├── google-chrome/    # Chromeのキャッシュ
├── huggingface/      # AIモデルなどのキャッシュ
└── fontconfig/       # フォント情報のキャッシュ
```

特徴：

- 原則として再生成可能
- 削除しても設定や永続データは通常失われない
- 削除後は処理速度が一時的に低下する場合がある
- ディスク容量が不足した場合の整理候補
- バックアップは原則不要

ただし、AIモデルなどの大容量データも含まれることがあり、
削除すると再ダウンロードに時間がかかる。

削除する場合は、対象アプリケーションを終了してから
行うのが安全である。

## 6. 設定・データ・状態・キャッシュの違い

テキストエディタを例にした役割分担：

```text
テキストエディタ
    │
    ├── ~/.config/
    │   ├── 配色設定
    │   ├── キーバインド
    │   └── エディタの動作設定
    │
    ├── ~/.local/share/
    │   ├── プラグイン
    │   ├── 辞書
    │   └── 永続的なデータ
    │
    ├── ~/.local/state/
    │   ├── 編集履歴
    │   ├── 操作ログ
    │   └── 前回の作業状態
    │
    └── ~/.cache/
        ├── インデックス
        ├── 一時的な計算結果
        └── 高速化用データ
```

| 分類 | 保存する理由 | 消失した場合 |
|---|---|---|
| Config | 好みの設定を維持する | 設定が初期化される |
| Data | 必要なデータを保持する | 機能・データが失われる |
| State | 前回の作業を引き継ぐ | 履歴・作業状態が失われる |
| Cache | 処理を高速化する | 再生成が必要になる |

## 7. XDG Base Directory Specification

これらのディレクトリ構成の背景には、
freedesktop.orgが定めた共通仕様である
「XDG Base Directory Specification」が存在する。

目的は、アプリケーションごとに保存場所が
バラバラになることを防ぐことである。

### 7.1 環境変数とデフォルトの保存場所

| 環境変数 | デフォルトの保存場所 |
|---|---|
| XDG_CONFIG_HOME | ~/.config |
| XDG_DATA_HOME | ~/.local/share |
| XDG_STATE_HOME | ~/.local/state |
| XDG_CACHE_HOME | ~/.cache |
| XDG_RUNTIME_DIR | 通常 /run/user/1000 など |
| XDG_CONFIG_DIRS | /etc/xdg |
| XDG_DATA_DIRS | /usr/local/share:/usr/share |

### 7.2 環境変数の設定

環境変数を変更すれば、XDG仕様に対応する
アプリケーションの保存場所を変更できる。

```bash
export XDG_CONFIG_HOME="$HOME/.config"
export XDG_DATA_HOME="$HOME/.local/share"
export XDG_STATE_HOME="$HOME/.local/state"
export XDG_CACHE_HOME="$HOME/.cache"
```

上記はデフォルト値であるため、
通常は明示的に設定する必要はない。

現在設定されているXDG関連の環境変数を確認する：

```bash
env | grep '^XDG_'
```

環境変数が未設定でも、対応するアプリケーションは
原則として仕様上のデフォルト値を使用する。

### 7.3 XDG_RUNTIME_DIR

ログイン中に必要な一時的なファイルを格納する。

```text
/run/user/1000/
├── bus
├── pipewire-0
├── pulse/
├── systemd/
└── その他のソケット
```

主な用途：

- UNIXドメインソケット
- プロセス間通信
- セッション関連データ
- 実行時に必要な一時ファイル

通常はログイン管理の仕組みによって設定される。

公式仕様：
https://specifications.freedesktop.org/basedir/

## 8. システム全体のディレクトリとの対応関係

Linuxのルートディレクトリとホームディレクトリを
比較すると、構造を理解しやすい。

| 用途 | システム全体 | ユーザー個人 |
|---|---|---|
| 実行ファイル | /usr/bin | ~/.local/bin |
| 設定 | /etc | ~/.config |
| ライブラリ | /usr/lib | ~/.local/lib |
| データ | /usr/share、/var/lib | ~/.local/share |
| キャッシュ | /var/cache | ~/.cache |
| 状態・ログ | /var/lib、/var/log | ~/.local/state |
| 実行時データ | /run | /run/user/UID |

概念的な対応関係：

```text
システム全体              ユーザー個人

/usr/bin          <-->   ~/.local/bin
/usr/lib          <-->   ~/.local/lib
/usr/share        <-->   ~/.local/share
/etc              <-->   ~/.config
/var/lib          <-->   ~/.local/share
/var/log          <-->   ~/.local/state
/var/cache        <-->   ~/.cache
/run              <-->   /run/user/UID
```

完全に同じ役割というわけではないが、
ホームディレクトリ内にユーザー専用のファイル階層が
存在すると考えると理解しやすい。

## 9. その他の代表的な隠しディレクトリ

XDG仕様に従わず、ホームディレクトリ直下に
独自のディレクトリを作成するソフトウェアも存在する。

| ディレクトリ | 用途 |
|---|---|
| ~/.ssh | SSH秘密鍵・接続設定 |
| ~/.gnupg | GPG暗号鍵 |
| ~/.mozilla | Firefoxのプロファイルなど |
| ~/.docker | Dockerの設定・認証情報 |
| ~/.kube | Kubernetesの接続設定 |
| ~/.aws | AWSの設定・認証情報 |
| ~/.npm | npmのキャッシュなど |
| ~/.cargo | Rustのパッケージ・コマンド |
| ~/.rustup | Rustのツールチェーン |
| ~/.venv | Python仮想環境（任意） |
| ~/.vscode | VS Codeの拡張機能など |
| ~/.var/app | Flatpakアプリのユーザーデータ |
| ~/snap | Snapアプリのユーザーデータ |

これらを手動で .config や .local に移動すると、
アプリケーションが正常に動作しなくなる場合がある。

## 10. ディスク容量の確認・整理

### 10.1 ホームディレクトリ全体の容量を確認

```bash
du -h --max-depth=1 ~ 2>/dev/null | sort -hr
```

### 10.2 主要な隠しディレクトリの容量を確認

```bash
du -sh ~/.config ~/.cache ~/.local
```

### 10.3 .local の内訳を確認

```bash
du -h --max-depth=1 ~/.local | sort -hr
```

### 10.4 .local/share の内訳を確認

```bash
du -h --max-depth=1 ~/.local/share | sort -hr
```

### 10.5 .cache の内訳を確認

```bash
du -h --max-depth=1 ~/.cache | sort -hr
```

### 10.6 ファイルシステム全体の空き容量を確認

```bash
df -h
```

容量不足の場合は、まず .cache の中から
不要なものを確認し、個別に整理することを推奨する。

アプリケーション専用のキャッシュ削除コマンドが
用意されている場合は、そちらを優先する。

例：

```bash
# pipのキャッシュを確認
pip cache info

# pipのキャッシュを削除
pip cache purge

# uvのキャッシュを削除
uv cache clean
```

## 11. バックアップの優先順位

| 対象 | 優先度 |
|---|---|
| 自分で作成した文書・写真・ソースコード | 最重要 |
| ~/.ssh、~/.gnupg | 最重要・暗号化して保管 |
| ~/.config | 高 |
| ~/.local/share | 高・内容による |
| .bashrc、.gitconfig など | 高 |
| ~/.local/bin | 自作スクリプトは高 |
| ~/.local/state | 中〜低 |
| ~/.local/lib | 再インストール可能なら低 |
| ~/.cache | 原則不要 |

設定ディレクトリにも認証情報が含まれる場合があるため、
GitHubなどへそのまま公開しないよう注意する。

## 12. まとめ

```text
~/.config
    どう動くか
    └── 設定

~/.local/share
    何を使うか
    └── 永続的なデータ

~/.local/state
    前回どう使っていたか
    └── 状態・履歴・ログ

~/.local/bin
    何を実行するか
    └── コマンド・実行ファイル

~/.local/lib
    実行時に何を利用するか
    └── ライブラリ

~/.cache
    どう高速化するか
    └── 再生成可能なデータ
```

覚え方：

- config = Configuration（設定）
- local  = Local user（ユーザー専用）
- share  = Data（永続データ）
- state  = State（状態・履歴）
- bin    = Binary（実行ファイル）
- lib    = Library（ライブラリ）
- cache  = Cache（再生成可能なデータ）

以上は一般的なLinux環境とXDG仕様を基準とした整理である。

ディストリビューションやアプリケーションによって
例外は存在するが、この役割分担を理解しておくと、
以下の作業が容易になる。

- Linux環境の管理
- 別のPCへの環境移行
- バックアップと復元
- ソフトウェアのインストールと管理
- ディスク容量の整理
- アプリケーションのトラブルシューティング

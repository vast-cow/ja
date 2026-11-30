---
title: "Linux の実行ファイルから関数のアドレスを調べる方法"
description: "ELF アドレス・ファイルオフセット・実行時アドレスの違いを整理し、`nm`・`readelf`・`/proc/<PID>/maps` を使った確認手順を Git の `cmd_clone` を例に解説する。"
pubDatetime: 2026-11-30T14:50:00+09:00
---

Linux のコンパイル済み実行ファイルで、ある関数がどこにあるかは、何を調べたいかで答えが変わります。**ELF アドレス**は実行ファイルに記録された値、**ファイルオフセット**はファイルの先頭からのバイト位置、**実行時アドレス**は起動したプロセスのメモリ上の位置です。

まず `nm` で関数名を探し、シンボル表が取り除かれている場合は、同じビルドのデバッグ情報からアドレスを取得します。そこから `readelf` でファイル内の位置を、`/proc/<PID>/maps` で実行中のメモリ上の位置を求めます。

具体例は Git の `cmd_clone` です。手元の Git と Rocky Linux 9 の配布版で同じ関数を調べ、シンボル表の有無に応じた手順をたどります。

| 調べた実行ファイル | 版 | `cmd_clone` の ELF アドレス | ファイル内のオフセット | 実行時アドレスの一例 |
| --- | --- | --- | --- | --- |
| 検証環境の `/usr/local/bin/git` | 2.56.1、x86_64 | `0x50bb0` | `0x50bb0` | `0x55fc561c0bb0` |
| Rocky Linux 9 AppStream の `/usr/bin/git` | 2.52.0-1.el9、x86_64 | `0x523a0` | `0x523a0` | `0x555d3325f3a0` |

## 1. 手元で実行される Git を調べる

同じマシンに複数の Git がある場合は、`PATH` の順序でどれが選ばれるかが変わります。まず `type -a git` で候補を確認し、実際に使うファイルを特定します。以下は `git` が実行ファイルとして見つかる場合の例です。

```bash
type -a git
git_bin=$(readlink -f "$(command -v git)")
printf '%s\n' "$git_bin"
"$git_bin" --version
file "$git_bin"
nm --defined-only "$git_bin" | awk '$3 == "cmd_clone"'
```

検証環境では `/usr/local/bin/git` が選ばれ、`nm` では次の行が得られました。

```text
0000000000050bb0 T cmd_clone
```

左端の列がアドレスです。`T` は実行コードの領域にあるシンボルを示します。関数名を完全一致で絞ると、同じバイナリにある `cmd_clone.cold` を除外できます。

```bash
objdump -d --start-address=0x50bb0 --stop-address=0x50bc8 "$git_bin"
addr2line -f -e "$git_bin" 0x50bb0
```

`objdump` では `0000000000050bb0 <cmd_clone>:` に続いて最初の命令 `push %r15` が表示されました。デバッグ情報が入っていたので、`addr2line` でもビルド時のソース位置 `builtin/clone.c:873` を確認できました。

## 2. Rocky Linux 9 の公式 RPM を展開して調べる

Rocky Linux 9 AppStream の x86_64 版を調べます。`/usr/bin/git` は `git-core` RPM に入っており、対応するシンボルは `git-core-debuginfo` RPM にあります。検証には `2.52.0-1.el9.x86_64` の組み合わせを使いました。[Git 本体の配布一覧](https://download.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/Packages/g/) · [デバッグ情報の配布一覧](https://downloads.rockylinux.org/pub/rocky/9.9/AppStream/x86_64/debug/tree/Packages/g/)

以下では `curl`、`rpm2cpio`、`cpio`、`binutils` を使います。作業用ディレクトリに展開するだけなので、調査先のマシンに Git をインストールする必要はありません。

```bash
mkdir -p rocky9-git-check
cd rocky9-git-check
ver=2.52.0-1.el9.x86_64
rpm_dir=https://download.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/Packages/g
debug_dir=https://downloads.rockylinux.org/pub/rocky/9.9/AppStream/x86_64/debug/tree/Packages/g

curl -fLO "$rpm_dir/git-core-$ver.rpm"
curl -fLO "$debug_dir/git-core-debuginfo-$ver.rpm"
sha256sum "git-core-$ver.rpm" "git-core-debuginfo-$ver.rpm"

rpm2cpio "git-core-$ver.rpm" | cpio -idm --no-absolute-filenames
rpm2cpio "git-core-debuginfo-$ver.rpm" | cpio -idm --no-absolute-filenames

bin=usr/bin/git
debug="usr/lib/debug/usr/bin/git-$ver.debug"
file "$bin"
readelf -n "$bin" "$debug" | grep -E 'File:|Build ID:'
nm --defined-only "$debug" | awk '$3 == "cmd_clone"'
```

`file` では本体が `stripped` と表示されます。通常のシンボル表が取り除かれているので、同じビルドのデバッグファイルを `nm` に渡します。Build ID はビルドを識別する値で、今回の本体とデバッグファイルはどちらも `10feb5c753e407914d7a42404c1dc3af1affafad` でした。

```text
00000000000523a0 T cmd_clone
```

次に、本体の `0x523a0` を逆アセンブルして、そこにある命令を確認します。本体の出力では関数名が省略されたり、近くにある別のシンボルからの差分で表示されたりします。名前の照合にはデバッグファイルの `nm` の結果を使います。

```bash
objdump -d --start-address=0x523a0 --stop-address=0x523ae "$bin"
```

```text
523a0:  f3 0f 1e fa  endbr64
523a4:  41 57        push %r15
```

### ファイル内のオフセットを計算する

`readelf -lW` で、対象アドレスを含む `LOAD` 行を探します。Rocky Linux 9 版の実行コードがある行では、仮想アドレスとファイルオフセットがどちらも `0x1e000` でした。

```bash
readelf -lW "$bin" | awk '$1 == "LOAD"'
```

ファイル内の位置は、`関数の ELF アドレス − LOAD の仮想アドレス + LOAD のファイルオフセット` で求めます。この例では `0x523a0 − 0x1e000 + 0x1e000 = 0x523a0` です。別のビルドを調べるときも、対象の `LOAD` 行の値から計算できます。

## 3. 実行中のアドレスを確認する

両方のバイナリは PIE（位置独立実行ファイル）です。ASLR が有効な環境では、起動ごとにメモリへの読み込み先が変わります。今回の両バイナリでは先頭の `LOAD` の仮想アドレスとファイルオフセットがともにゼロなので、`/proc/<PID>/maps` にあるオフセット `00000000` の行の開始アドレスを基準にできます。

次のスクリプトは、展開した Git が実行できる Linux 環境で動かせます。`git hash-object --stdin` を入力待ちにしてメモリ配置を読み、対象アドレスが実行可能な領域に含まれることを確認します。`cmd_clone` の呼び出しは不要です。

```bash
python3 - "$bin" 0x523a0 <<'PY'
from pathlib import Path
import subprocess
import sys
import time

binary = str(Path(sys.argv[1]).resolve(strict=True))
symbol = int(sys.argv[2], 16)

with subprocess.Popen([binary, "hash-object", "--stdin"],
                      stdin=subprocess.PIPE) as proc:
    try:
        maps_path = Path(f"/proc/{proc.pid}/maps")
        for _ in range(100):
            rows = [line.split(maxsplit=5)
                    for line in maps_path.read_text().splitlines()]
            mappings = [row for row in rows
                        if len(row) == 6 and row[5] == binary]
            base_row = next((row for row in mappings
                             if int(row[2], 16) == 0), None)
            if base_row and any("x" in row[1] for row in mappings):
                break
            time.sleep(0.01)
        else:
            raise RuntimeError("git のメモリ配置を確認できませんでした")

        base = int(base_row[0].split("-")[0], 16)
        address = base + symbol
        executable_ranges = [tuple(int(value, 16) for value in row[0].split("-"))
                             for row in mappings if "x" in row[1]]
        if not any(start <= address < end for start, end in executable_ranges):
            raise RuntimeError("計算したアドレスが実行可能領域の外にあります")
        print(f"base={base:#x} cmd_clone={address:#x}")
    finally:
        if proc.poll() is None:
            proc.terminate()
PY
```

Rocky Linux 9 版を起動したときの一例では、`0x555d3320d000 + 0x523a0 = 0x555d3325f3a0` でした。ローカル版で同じ手順を試す場合は、第1引数を `"$git_bin"` に、第2引数を `0x50bb0` に置き換えます。ローカル版の別の起動では `0x55d92c82abb0` も観測できました。

## 4. Rocky Linux 9 に debuginfo をインストールする

Rocky Linux 9 上ですでに使っている `/usr/bin/git` を GDB で調べる場合は、`dnf debuginfo-install` が便利です。`rpm -qf` で実行ファイルの提供元を確かめたうえで、`git-core` と同じビルドのデバッグ情報を取得します。[DNF の debuginfo-install マニュアル](https://dnf-plugins-core.readthedocs.io/en/stable/debuginfo-install.html)

```bash
rpm -qf /usr/bin/git
sudo dnf install dnf-plugins-core
sudo dnf debuginfo-install git-core
rpm -q git-core git-core-debuginfo
```

最後の `rpm -q` でバージョン、リリース、アーキテクチャの一致を確認します。GDB で `cmd_clone` の ELF アドレスを表示できます。GDB が未導入なら `sudo dnf install gdb` で入れます。[Red Hat Enterprise Linux 9 の GDB と debuginfo の解説](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/developing_c_and_cpp_applications_in_rhel_9/debugging-applications_developing-applications)

```bash
gdb -q -batch -ex 'info address cmd_clone' /usr/bin/git
```

今回の `2.52.0-1.el9.x86_64` と同じ Build ID なら、表示されるアドレスは `0x523a0` です。

一致するパッケージが見つからないときは、`dnf repolist --all | grep -Ei 'appstream|debug'` で AppStream のデバッグ用リポジトリの設定を確認します。古いビルドであれば、公式アーカイブから同じ版・アーキテクチャの RPM を取得し、`sudo dnf install ./パッケージ名.rpm` でインストールできます。[Rocky Linux Vault](https://download.rockylinux.org/vault/rocky/)

## 検証に使った RPM の SHA-256

```text
e5aa5fb7f8fa9229ea6e85a7bbf14452d44d01a317f85df329b6aa573063c67c  git-core-2.52.0-1.el9.x86_64.rpm
934622bcde23369dea5b53e4b68c22bf464198224ef9d0aa0881a28d114528fb  git-core-debuginfo-2.52.0-1.el9.x86_64.rpm
```

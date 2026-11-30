---
title: "`window.open()` で開いた新しいタブが、元のタブの standby 状態を引き継いだ話"
description: "`window.open()` で開いた新しいタブには、開いた時点の元タブの `sessionStorage` がコピーされるため、standby 状態も引き継がれる。"
pubDatetime: 2026-11-30T15:16:00+09:00
---

standby 中のタブで、同じページをもう一枚開きたくて、こんなブックマークレットを実行した。

```javascript
javascript:window.open(location.href);
```

すると、新しいタブも最初から standby だった。このアプリは standby 状態を `sessionStorage` に保存している。`sessionStorage` はタブごとに独立しているはずなのに、どうして新しいタブまで standby になるんだろう？

## タブごとに独立していても、最初の値はコピーされる

`window.open()` で同じオリジンのページを開くと、新しいタブには通常、開き元を指す `window.opener` がある。この場合、新しいタブの `sessionStorage` には、タブを開いた時点の元タブの内容がコピーされる。

このアプリは起動時に `sessionStorage` を読んで、保存されている standby 状態を復元する。新しいタブにもその値が入っているので、同じスレッドの standby 画面が表示されたわけだ。

コピーされるのは最初の一度だけ。その後の保存領域はタブごとに独立している。だから、新しいタブで standby を解除しても、元のタブは standby のままになる。

## ブックマークレットに `noopener` を足す

元のタブを standby のまま残して、同じ URL を通常画面で開きたい。そこで、ブックマークレットをこう書き換えた。

```javascript
javascript:void(window.open(location.href, null, 'noopener'))
```

効いているのは第3引数の `'noopener'`。新しいタブは開き元への参照を持たず、元タブの `sessionStorage` もコピーされない。先頭の `void` は、ブックマークレットの評価結果を `undefined` にするために付けている。

実際に standby 中のタブで試すと、元のタブを待機させたまま、新しいタブでは同じ URL の通常画面を開けた。書き換えたのはブックマークレットの一行だけで、アプリ側の変更は要らなかった。

# Design — PochiDrop（`pochidrop/`）

PochiDrop だけを縛る系。会社トップ・ほかの製品とは別ブランドなので似せない。
2026-12-24 ユーザーが 3 案（A 間取り図・B 落とすだけ・C しないこと）から **B** を選んだ。3 案＝`~/picodrop/design/site-proposals/`。

## 発想
**紙をつかんで、相手に落とす。** アプリですることを、最初の画面でそのまま試せる。朱の地はアイコンの地、紙はアイコンの紙。
下は、角の折れた 1 枚の紙に説明を書く。

## 構造
- genre: playful ／ macrostructure: **Marquee Hero** ／ nav: **N2 floating chip** ／ footer: **Ft5 statement**
- enrichment: アイコンの紙（`img/paper.svg`＝`~/picodrop/design/icon/icon.svg` から紙だけ取り出した物）。作り物の端末の枠は描かない
- `support.html`・`privacy.html` は同じ色の、動かない読み物のページ

## 値
- 色・書体・間隔＝`tokens.css`。朱は差し色ではなく地の色。紙の上の数字とリンクだけ `--color-accent`
- Display: **Dela Gothic One**（使う字だけ `text=` で読む）。**見出し・数字・結びの字を変えたら `python3 ~/picodrop/design/site-fonts.py`**、確かめるのは `--check`
- Body: **Zen Maru Gothic** 500/700（アプリと同じ書体）

## 動き
- つかむ・落ちる・満ちる の 1 組だけ。操作したときだけ動く。動きを減らす設定では、動かさずに結果だけ出す
- つかめない人（キーボードなど）は、タイルを押しても同じことが起きる

## 守ること
- 書いてある事実の正本：値段・無料の範囲・対応する機器＝`秘書室/開発部/PicoDrop/PicoDrop_設計書.md` §9／届いた物の場所＝同 §6／暗号化と、見えるまま残る物＝`~/picodrop/docs/protocol.md`
- 訪問数のタグ（Cloudflare）は `index.html` と `support.html` だけ。`privacy.html` には入れない（レジストリの決まり）
- 数字・評判を作らない。画面写真を足すときは、機器の名前に本名や実際の PC 名を写さない
- リンクを貼ったときの絵＝`img/og.jpg`（元＝`~/picodrop/design/site-og.html`。このフォルダに置いて撮る）

## 公開したら直す所
1. `index.html`：最初の文の「いま公開の準備をしています」・「予定の値段」・結びの「（公開準備中）」・description
2. 本物のストアのバッジを足す（`../onikore/img/` の公式バッジ）
3. `privacy.html`・`support.html` の「公開の準備中」。**課金の部品を入れたら、購入の節を実物と突き合わせる**
4. 会社トップの棚に足すか（公開資産レジストリが正本）

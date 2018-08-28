# PDFの生成について

印刷屋に入稿するPDFはPDF/X-1aなどの形式が多く、一般的にChromeで生成するPDFはそれに準拠していない。フォントの埋め込みなどにルールがあるのだが、商用製品を使うことでしか解決は難しそうだ。

そこで、同人誌に的を絞ることでこれらをなかったことにする。基準としてはセブンイレブンのマルチコピー機で正しく印刷される状態を目指す。これが可能になると、ページ数を8の倍数にそろえ、トンボを生成し調整するだけで同人誌向け印刷所に入稿可能になる。

日光企画　トンボ
http://www.nikko-pc.com/offset/template/tonbo.html
製本直送　入稿ガイド
http://www.seichoku.com/user_data/guide_cover_auto.php

また、日本語の約物や組版ルールについてもひとまずはあきらめるものとする。画像もRGBのまま印刷所にてCMYK変換してもらう。なぜなら多くの場合オープンソースの変換エンジンより印刷所のエンジンの方が優秀と考えられるからだ。

## re;view VivlioStyleについて

CSS組版の世界
https://www.antenna.co.jp/AHF/ahf5/CSSInfo/CSS-Page-Tutorial.pdf
https://github.com/vivliostyle/vivliostyle.js

re:viewもvivlioも、その思想として商業誌を目指している（気がする）。僕たちはそこは目指さない。目次にページ数が乗らなくたっていいじゃない。「そんなものは書籍じゃない」といわれるかもしれないけど、書籍が作りたいんじゃなく、パッケージングされ体系立てて書かれた技術ノウハウを著者が心おれずに世の中に流通させるために頑張るんだ。

## 生成の流れ

いくつか成果物ごとに中間生成物を活用する

### markdown→HTML

この段階でフォントサイズが決まるので、たとえばkindleだと縦12.2cm、9.1cmとなり縦14.8cm、縦10.5cmのA6よりさらに小さい。しかし印刷物の場合はB5サイズになるので、これらを同じフォントサイズで提供するのはよくないはず。おおむねB5用とA6用の２つのHTMLを生成しておく。

### HTML→PDF

PDFの場合は印刷屋に入稿するものと、そのまま読むものに分かれる。
- 印刷所フォーマット
 - 表紙は別入稿
 - 本文は8の倍数のページ数で入稿
 - 解像度は300dpi程度が望ましい
 - 参照先は（第〇章参照）と文字で表現
 - ノンブル（ページ番号）必須

- スクリーン
 - 表紙は結合する
 - 本文の枚数に制限はなし
 - 画像の解像度は144dpi程度あればよい
 - 参照先にはリンクを張る


# 細かな決め事（エディタ側とも一部プレビューで共有）

## 全般
Hartijaを導入する
https://github.com/vladocar/Hartija---CSS-Print-Framework

## Heading
markedの調整が必要かも
h1 はページタイトル(ページに対して１つのみ)　
h2 はエディタ内で #
h3 はエディタ内で ##
h4 はエディタ内で ###

CSS のカウンターにより章・節・項番号を自動的に付与
`counter-reset: content-body N;` Nにはページ番号が入る。

## ノンブル（ページ番号）

- CSSでは実現できないので、Pupeteerで実現する。
- https://github.com/GoogleChrome/puppeteer/issues/373#issuecomment-354085487

## コードスニペット、キーボード入力表現

コードスニペットはhighlight.jsが作動するが、モノクロ出力をあとで考える必要あり。
書面の都合上60桁程度で折り返す可能性あり

キーボード入力の解説はこれがあるみたい。ただmdでの表現は難しそう。
`<span style='font-family:keyboard'>QWERTYUIOP</span>` とかで対応するか。scriptタグ以外は許容する予定
https://github.com/n-yuji/keyboard-font
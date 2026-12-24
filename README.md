# チェス解析ボード

ブラウザで動くチェスの解析ボードです。棋譜を読み込むと Stockfish 19 で1手ずつ解析して、手の判定（ブリリアント・好手・悪手など）と、その理由の説明、正確度を出します。

- エンジン: Stockfish 19（GPLv3）。npm の stockfish.js を unpkg.com から読み込みます。解析はその端末の中で行います。
  - まず軽量版（約 2MB）がすべての手をざっと読み、数秒で全部の判定と仮の点数を出します。
  - 続けてフル版（約 95MB）が1手ずつ読み直し、判定と点数を確定します。フル版は初めて開いたときに読み込み、次からはブラウザに保存したものを使います。
- 棋譜は、貼り付け（Ctrl+V）・ファイル（ページのどこに置いても開きます）・Chess.com と Lichess の連携から開けます。
- 「ミスを復習」で、白か黒のミスを順に問題として解き直せます。
- 推定レーティングは、その対局の指し手の質から見た目安です。10 手未満の対局では出しません。
- 手の判定は、Chess.com が公開している基準（期待得点の下がり幅など）に合わせています。正確度は、Chess.com の値に近づくように作った独自の計算です。Chess.com とは関係のない、個人が作ったアプリです。
- 序盤は Lichess のマスターの対局データとクラウド評価を使います（設定でオフにできます）。送るのは局面だけです。
- Chess.com・Lichess のユーザー名を登録すると、その人の公開対局を読み込めます。
- 日本語と英語で使えます。画面の文字も手の説明も切り替わります。歯車のボタンから開く設定で選べて、選んだ言語は次に開いたときも使います。リンクの末尾に `?lang=en` を付けると英語で開きます。どちらも選んでいないときは、ブラウザの言語に合わせます。
- 相手を試す手には「トリッキー」（紫の !?）が付きます。駒を差し出したり、両取り・メイトの狙いなどをかけたりする良い手・不正確な手のうち、相手の正しい応手が1つしかない手と、差し出した駒を取るのが相手の失敗になる手です。
- 盤面のルール処理は chess.js（BSD-2-Clause）を使っています。駒の絵はこのアプリのために描いたものです。
- 効果音（`snd/`）は、CC0 で公開されている録音を切り出して加工したものです。
  - ティンパニ・ハープ・鉄琴・ビブラフォン・ホルンなどの楽器の音: [VSCO 2 Community Edition](https://versilian-studios.com/vsco-community/)（Versilian Studios の Sam Gossner、Ivy Audio の Simon Dalzell）
  - 駒の音: Freesound の el_boss「[Piece Placement](https://freesound.org/s/546119/)」「[Piece Capture](https://freesound.org/s/546120/)」「[Piece Slide](https://freesound.org/s/546118/)」、simone_ds「[chess pieces](https://freesound.org/s/366065/)」
  - 風を切る音: Freesound の qubodup「[Whoosh](https://freesound.org/s/60013/)」「[SWOSH-01](https://freesound.org/s/59988/)」

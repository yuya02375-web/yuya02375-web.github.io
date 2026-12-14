# チェス解析ボード

ブラウザで動くチェスの解析ボードです。棋譜を読み込むと Stockfish 19 で1手ずつ解析して、手の判定（ブリリアント・好手・悪手など）と、その理由の説明、正確度を出します。

- エンジン: Stockfish 19 フル版（GPLv3）。npm の stockfish.js を unpkg.com から読み込みます。初めて開いたときに約 95MB を読み込み、次からはブラウザに保存したものを使います。解析はその端末の中で行います。
- 序盤は Lichess のマスターの対局データとクラウド評価を使います（設定でオフにできます）。送るのは局面だけです。
- Chess.com・Lichess のユーザー名を登録すると、その人の公開対局を読み込めます。
- 盤面のルール処理は chess.js（BSD-2-Clause）、駒の絵は chessground の cburnett（GPLv2 以降）を使っています。
- 効果音（`snd/`）は、CC0 で公開されている録音を切り出して加工したものです。
  - 太鼓・シンバル・ハープ・鉄琴・ビブラフォン・チェロ・金管などの楽器の音: [VSCO 2 Community Edition](https://versilian-studios.com/vsco-community/)（Versilian Studios の Sam Gossner、Ivy Audio の Simon Dalzell）
  - 駒の音: Freesound の el_boss「[Piece Placement](https://freesound.org/s/546119/)」「[Piece Capture](https://freesound.org/s/546120/)」「[Piece Slide](https://freesound.org/s/546118/)」、simone_ds「[chess pieces](https://freesound.org/s/366065/)」
  - 風を切る音: Freesound の qubodup「[Whoosh](https://freesound.org/s/60013/)」「[SWOSH-01](https://freesound.org/s/59988/)」

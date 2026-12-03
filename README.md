# ポストフォトグラフィーリサーチセンター 会員サイト

会員専用の論文・制作ノート投稿サイト（静的サイト / GitHub Pages）。

- ログイン：メールアドレス＋メールリンク（Supabase Auth、パスワードなし）
- 投稿：種別（論文 / 制作ノート）・題名・著者名・要旨・本文・引用文献を送信すると Supabase の `paper_stock` テーブルに保管され、QRコード（`misato-paper:<id>`）が発行される
- 自分の投稿：自分の原稿の一覧（閲覧とQR再表示のみ）

## 改竄防止について

- 画面上に編集・削除の機能は一切ない
- データベース側も、会員ロールには INSERT（自分の分のみ）と SELECT（自分の分のみ）だけを許可し、UPDATE / DELETE の権限・ポリシーを与えていない
- したがって、一度保管された原稿は会員側からは書き換えられない。修正は新しい投稿として再送信する運用

## 必要な初期設定（運営）

1. Supabase（プロジェクト misato-festival）の SQL Editor で `paper_stock` テーブルを作成する（SQLは導入時のレポート参照）
2. Supabase Auth の URL Configuration で、このサイトのURLを Redirect URLs に追加する

# ポストフォトグラフィーリサーチセンター 会員サイト

会員専用の論文・研究ノート・レポート投稿サイト（静的サイト / GitHub Pages）。

- ログイン：メールアドレス＋メールリンク（Supabase Auth、パスワードなし）
- 投稿：種別（論文 / 研究ノート / レポート）・題名・著者名・PDFファイルを送信すると、PDFが Supabase Storage の公開バケット `paper-files` に、行が `paper_stock` テーブル（`pdf_path` 列にファイル名）に保管され、QRコード（`misato-paper:<id>`、idは行のID）が発行される。PDFの公開URLは `{SUPABASE_URL}/storage/v1/object/public/paper-files/<pdf_path>`
- 自分の投稿：自分の原稿の一覧（QR再表示と、投稿者本人による削除が可能。編集は不可）

## 改竄防止について

- 画面上に編集機能はない。削除は「自分の投稿」から投稿者本人のみ可能
- データベース側も、会員ロールには INSERT・SELECT・DELETE（いずれも自分の分のみ）を許可し、UPDATE の権限・ポリシーは与えていない。Storage の `paper-files` バケットも、削除はオブジェクトの所有者のみ許可
- したがって、一度保管された原稿は会員側からは書き換えられない（削除のみ投稿者本人に許可）。修正は新しい投稿として再送信する運用

## 必要な初期設定（運営）

1. Supabase（プロジェクト misato-festival）の SQL Editor で `paper_stock` テーブルを作成する（SQLは導入時のレポート参照）
2. Supabase Auth の URL Configuration で、このサイトのURLを Redirect URLs に追加する
3. PDF投稿用に、`paper_stock` へ `pdf_path` 列の追加と、公開 Storage バケット `paper-files` の作成を行う（SQLは移行時のレポート参照）
4. 投稿者本人による削除用に、`paper_stock` の DELETE 権限・ポリシー（自分の分のみ）と、Storage の削除ポリシー（所有者のみ）を追加する（SQLは導入時のレポート参照）

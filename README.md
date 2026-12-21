# blade-app-practice

## 概要
COACHTECH 教材 Tutorial 9-2「Bladeテンプレート ハンズオン演習」で作成した成果物です。
提供された Blade ファイルを読み解き、コントローラーから商品データ（名前・カテゴリ・価格・在庫状況）とページ情報を渡して、`/products` に商品一覧ページを表示するアプリを作りました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- Blade テンプレート
- Docker

## 学んだこと
- Bladeファイルから必要な変数とデータ構造（コレクション・オブジェクト）を読み取る流れ
- コントローラーから `view('products.index', [...])` でビューへデータを渡す方法

## 動作確認
1. `~/laravel-practice/9-2-5_hands-on/blade-app-practice` に移動
2. `./vendor/bin/sail up -d` で Sail を起動
3. ブラウザで `http://localhost/products` にアクセスし、商品一覧テーブル・件数・在庫の色分け・最終更新日時が表示されることを確認
4. 確認後は `./vendor/bin/sail down` で停止
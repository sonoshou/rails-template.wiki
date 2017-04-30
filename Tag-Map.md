## 概要

**Ruby on Rails Tutorial** を進めていく上で、  
章ごとに `tag` を送信することにしている。  

開発する用途に合わせてテンプレートとして使うことになるが、  
どの章のテンプレートを用いるかどうかの助けとなるページを作成する。

## 章ごとの特徴

### ３章

- 静的なページの実装完了
- 基本的なテストの実装完了

### ４章

- 大部分が `ruby` の説明のため、省略した。

### 5章

- Bootstrapの導入
- 画像の挿入
- ルーティングの見直し
  - `root_path`, `home_path` の設定
- 統合テストの導入
  -　リンクのテスト
  - `rails generate integration_test site_layout`
- Userのコントローラ追加
  - `rails generate controller Users new`
## 概要

ユーザデータベースに保存するパスワードを暗号（ハッシュ）化する手順

参考URL：
https://railstutorial.jp/chapters/modeling_users?version=5.0#sec-a_hashed_password

## セキュアなパスワード

1. データベースに暗号化されて保存されている。
2. パスワードの最小文字数が設定されている。

**bcryptアルゴリズム**を用いる。  
bcryptアルゴリズムではハッシュ化する前にソルト化されたハッシュ (Salted Hash) を追加する。  
これにより、辞書攻撃 (Dictionary Attacks) やレインボーテーブル攻撃 (Rainbow Table Attacks) といった  
タイプの攻撃を防ぐことができる。

## 手順

### 1. usersテーブルにpasswordのカラムを追加する。

マイグレーションファイルを作成。

```
$ rails generate migration add_password_digest_to_users password_digest:string
```

作成したファイルの中身は以下の通りにする。

```
class AddPasswordDigestToUsers < ActiveRecord::Migration[5.0]
  def change
    add_column :users, :password_digest, :string
  end
end
```

データベースをマイグレーションする。

```
$ rails db:migrate
```

### 2. `bcrypt`のgemを追加する。

Gemfileに追記。

```
source 'https://rubygems.org'

gem 'rails',          '5.0.0.1'
gem 'bcrypt',         '3.1.11'
.
.
.
```

gemをインストールする。

```
bundle install
```

### 3. モデルに`has_secure_password`を追加する。

```
class User < ApplicationRecord
  before_save { self.email = email.downcase }
  validates :name, presence: true, length: { maximum: 50 }
  VALID_EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i
  validates :email, presence: true, length: { maximum: 255 },
                    format: { with: VALID_EMAIL_REGEX },
                    uniqueness: { case_sensitive: false }
  has_secure_password
end
```

### 4. モデルに検証を追加する。

```
class User < ApplicationRecord
  before_save { self.email = self.email.downcase }
  validates :name, presence: true, length: { maximum: 50 }
  VALID_EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i
  validates :email, presence: true, length: { maximum: 255 },
  format: { with: VALID_EMAIL_REGEX }, uniqueness: { case_sensitive: false }
  has_secure_password
  validates :password, presence: true, length: { minimum: 6 }
end
```

## 確認

```
$ rails console

# ユーザを作成
>> User.create(name: "Michael Hartl", email: "mhartl@example.com",
?>             password: "foobar", password_confirmation: "foobar")
=> #<User id: 1, name: "Michael Hartl", email: "mhartl@example.com",
created_at: "2016-05-23 20:36:46", updated_at: "2016-05-23 20:36:46",
password_digest: "$2a$10$xxucoRlMp06RLJSfWpZ8hO8Dt9AZXlGRi3usP3njQg3...">

# 誤ったパスワード
>> user.authenticate("not_the_right_password")
false
>> user.authenticate("foobaz")
false

# 正しいパスワード
>> user.authenticate("foobar")
=> #<User id: 1, name: "Michael Hartl", email: "mhartl@example.com",
created_at: "2016-05-23 20:36:46", updated_at: "2016-05-23 20:36:46",
password_digest: "$2a$10$xxucoRlMp06RLJSfWpZ8hO8Dt9AZXlGRi3usP3njQg3...">
```



## 備考

`has_secure_password`は以下の効果がある。

> セキュアにハッシュ化したパスワードを、データベース内のpassword_digestという属性に保存できるようになる。  
> 2つのペアの仮想的な属性 (passwordとpassword_confirmation) が使えるようになる。
> また、存在性と値が一致するかどうかのバリデーションも追加される。  
> authenticateメソッドが使えるようになる (引数の文字列がパスワードと一致するとUserオブジェクトを、間違っているとfalseを返すメソッド) 。
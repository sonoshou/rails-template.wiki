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

### Bcryptについて

#### BCryptとは

Blowfishという暗号化方式をプログラムで利用できるよう実装したもの。  
特許が取得されていないライセンスフリーであることと、他の暗号化方式と比べて比較的高速であることから認証システムでよく利用されている暗号化方式。

#### BCrypt暗号化の仕組み

BCryptでパスワードを暗号化すると、以下のフォーマットの文字列が出力されます。

```
$2a$10$OTKlbteacFY8DOeZY5imi.wvNLmJ1WDenLlDSzXfFxizVX.D1BNfu
```

以上はいくつかの意味を持つ文字列の集合体である。

**1. $2a$ (1〜4文字目)**

暗号化のバージョンです。

**2. $10$ (4〜7文字目)**

コストと呼ばれる数値。  
4から31までの数値が指定可能である。
通常、暗号化の計算は同じ計算を何度も繰り返すことで攻撃者がパスワードを解読することを困難にしている。  

なお、回数は2のn乗回を表しています。コストが10であれば10回繰り返すじゃなくて、2の10乗、つまり1024回演算を行います。

**3. OTKlbteacFY8DOeZY5imi. (コストの後からの22文字)**

この22文字は、**ソルト**と呼ばれる文字列。
ソルトは攻撃者が暗号化されたパスワードを復号しようとすることを困難にするための仕組み。  
BCryptで暗号化を行う際、ランダム文字列のソルトを生成し、そのソルトとパスワードを連結したものを暗号化演算にかけるという手順をとる。  
そして利用したソルトはそのままこのように見せても問題ない。  

**4. wvNLmJ1WDenLlDSzXfFxizVX.D1BNfu (残りの部分)**

暗号化パスワードの本体です。 1.～3. で指定されたオプションに従って暗号化されたパスワードの本体がこの文字列となる。

### 辞書攻撃

人間が発想するパスワードはワンパターンな事が多いために、良く使われるパスワードを「辞書」的に登録し攻撃に利用するのが辞書攻撃である。

### レインボーテーブル

レインボーテーブルとは、簡単に言うと、  
事前に平文とハッシュの組を事前に準備しておいて、その組から一致するものを探し出すという手口のこと。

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
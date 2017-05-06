## 概要

`byebug` の `gem` を使ったデバッグ方法の紹介。

参考URL：
https://railstutorial.jp/chapters/sign_up?version=5.0#sec-debugger

### 手順

#### 1. `byebug`をインストール

```
group :development, :test do
  gem 'byebug',  '9.0.0', platform: :mri
end

# Gemfile
```

```
bundle install
```

#### 2. `debugger`をコントローラに追記

例えば、以下のように。

```
class UsersController < ApplicationController

  def show
    @user = User.find(params[:id])
    debugger
  end

  def new
  end
end
```

#### 3. Railsアプリケーションを起動

```
$ rails server
```

#### 4. `debugger`を記述した動作を実施

コンソールから現在のrailsの状態（変数など）を確認することができる。

### 確認の例

```
(byebug) @user.name
"Example User"
(byebug) @user.email
"example@railstutorial.org"
(byebug) params[:id]
"1"
```

終了するときは、`Ctrl+D`を入力。
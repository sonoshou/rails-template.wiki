## 概要

`Riails`でViewを扱う上で重要な以下のファイルの説明を行う。

- aplication.html.erb
- partialファイル
- helperファイル

参考URL:
https://railstutorial.jp/chapters/static_pages?version=5.0#sec-slightly_dynamic_pages
https://railstutorial.jp/chapters/filling_in_the_layout?version=5.0#sec-partials

## aplication.html.erb

各ページの共通項目を記述するレイアウトファイルである。

### サンプル

例えば、以下のように記述する。

```
<!DOCTYPE html>
<html>
  <head>
    <title><%= yield(:title) %></title>
    <%= csrf_meta_tags %>

    <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track': 'reload' %>
    <%= javascript_include_tag 'application', 'data-turbolinks-track': 'reload' %>
    <%= render 'layouts/shim' %>
  </head>

  <body>
    <%= render 'layouts/header' %>
    <div class="container">
      <%= yield %>
      <%= render 'layouts/footer' %>
      <%= debug(params) if Rails.env.development? %>
    </div>
  </body>
</html>

# app/views/layouts/application.html.erb
```

### サンプルの意味

#### <%= %>とは

`<%= ... %>` は、テンプレート内でRubyの式を評価するための埋め込みRuby記法

#### デフォルト追加される3つの行

```
<%= csrf_meta_tags %>
<%= stylesheet_link_tag ... %>
<%= javascript_include_tag "application", ... %>
```

以下の意味を持つ。

> 3つのERBは、それぞれスタイルシート、JavaScript、csrf_meta_tagsメソッドをページ内で展開するためのものです。  
> スタイルシートとJavaScriptは、Asset Pipeline (5.2.1) の一部です。  
> csrf_meta_tagsは、Web攻撃手法のひとつであるクロスサイトリクエストフォージェリー (Cross-Site Request Forgery: CSRF)を防ぐために使われるRailsのメソッドです。

#### render メソッド

パーシャルファイルを呼び出すメソッドである。  
なお、パーシャルの作成はrailsコマンドではなく、手動で作成することが通例である。

```
render 'layouts/shim'
render 'layouts/header'
render 'layouts/footer'
```

パーシャルファイルは、以下の場所に設置する。  
ファイル名は、**必ず、先頭にアンダースコアをつける**。

```
app/views/layouts/_[partial_file].html.erb
```

例えば、以下のように記述する。

**1. _shim.html.erb**

これは、RailsがHTML5をデフォルトで使用するが、  
旧ブラウザが対応していない場合があるので、  
この問題に対応するためのjavascriptをインポートする記述である。

```
<!--[if lt IE 9]>
  <script src="//cdnjs.cloudflare.com/ajax/libs/html5shiv/r29/html5.min.js">
  </script>
<![endif]-->

# app/views/layouts/_shim.html.erb
```

**2. _header.html.erb**

ウェブサイトに共通するヘッダー部分を記述する。  
※サンプルの説明は省略する。

```
<header class="navbar navbar-fixed-top navbar-inverse">
  <div class="container">
    <%= link_to "sample app", root_path, id: "logo" %>
    <nav>
      <ul class="nav navbar-nav navbar-right">
        <li><%= link_to "Home",   root_path %></li>
        <li><%= link_to "Help",   help_path %></li>
        <li><%= link_to "Log in", '#' %></li>
      </ul>
    </nav>
  </div>
</header>

# app/views/layouts/_header.html.erb
```

**3. _footer.html.erb**

ウェブサイトに共通するフッター部分を記述する。  
※サンプルの説明は省略する。

```
<footer class="footer">
  <small>
    The <a href="http://railstutorial.jp/">Ruby on Rails Tutorial</a>
    by <a href="http://www.michaelhartl.com/">Michael Hartl</a>
  </small>
  <nav>
    <ul>
      <li><%= link_to "About",   about_path %></li>
      <li><%= link_to "Contact", contact_path %></li>
      <li><a href="http://news.railstutorial.org/">News</a></li>
    </ul>
  </nav>
</footer>
```

### shared/ディレクトリ

パーシャルは複数のコントローラにわたるビューに対し、専用のshared/ディレクトリを使用するようにする。  
https://railstutorial.jp/chapters/sign_up?version=5.0#sec-signup_error_messages

```
<% if @user.errors.any? %>
  <div id="error_explanation">
    <div class="alert alert-danger">
      The form contains <%= pluralize(@user.errors.count, "error") %>.
    </div>
    <ul>
    <% @user.errors.full_messages.each do |msg| %>
      <li><%= msg %></li>
    <% end %>
    </ul>
  </div>
<% end %>
```

#### pluralizeメソッド

英語専用のメソッド。複数形の文字列に対応することができる。  

```
<%= pluralize(@user.errors.count, "error") %>
```

## helperファイル

`View`の中で、単純な表示以外の処理を記述する。

### サンプル1

共通部分である`application.html.erb`を例にとる。  
`full_title`というメソッドを使用している。

```
<% provide(:title, @user.name) %>
<div class="row">
  <aside class="col-md-4">
    <section class="user_info">
      <h1>
        <%= gravatar_for @user %>
        <%= @user.name %>
      </h1>
    </section>
  </aside>
</div>

# app/views/layouts/application.html.erb
```

`full_title`は以下に定義する。

```
module ApplicationHelper
  
  def full_title(page_title = '')
    base_title = "Ruby on Rails Tutorial Sample App"
    if page_title.empty?
      base_title
    else
      page_title + " | " + base_title
    end
  end
end

# app/helpers/application_helper.rb
```

### サンプル2

```
<% provide(:title, @user.name) %>
<div class="row">
  <aside class="col-md-4">
    <section class="user_info">
      <h1>
        <%= gravatar_for @user %>
        <%= @user.name %>
      </h1>
    </section>
  </aside>
</div>
```

`gravatar_for`は以下に定義する。

```
module UsersHelper

  # 引数で与えられたユーザーのGravatar画像を返す
  def gravatar_for(user)
    gravatar_id = Digest::MD5::hexdigest(user.email.downcase)
    gravatar_url = "https://secure.gravatar.com/avatar/#{gravatar_id}"
    image_tag(gravatar_url, alt: user.name, class: "gravatar")
  end
end

# app/helpers/users_helper.rb
```
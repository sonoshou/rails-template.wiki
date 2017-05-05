## 概要

静的なページを作成する。  
https://railstutorial.jp/chapters/static_pages?version=5.0#sec-generated_static_pages

## 手順

### StaticPagesコントローラを生成する

`rails generate controller StaticPages home`

以上のコマンドにより、

**1. config/routes.rb**
```
Rails.application.routes.draw do
  get  'static_pages/home'
end
```

**2. app/controllers/static_pages_controller.rb**
```
class StaticPagesController < ApplicationController
  def home
  end
end
```

**3. app/views/static_pages/about.html.erb**
```
<h1>StaticPages#home</h1>
<p>Find me in app/views/static_pages/home.html.erb</p>
```

などが追加される。  

その他、`helper`や`coffee`、`test`ファイルが追加される。

##オプション

URLに`static_pages`が含まれるため、  
これを取り除きたい場合は、以下のようにする。

** app/config/routes.rb **

```
Rails.application.routes.draw do
  root 'static_pages#home'
  get  '/about',   to: 'static_pages#about'
end
```
## 概要

`RESTful`な設計の実装方法について記述する。

## 手順

### 前提

既に`users`のモデルとコントローラが生成されていることを前提とする。  
`users`のモデルをRESTfulな設計にする。

### 1. `config/routes.rb` の記述

```
Rails.application.routes.draw do
  root 'static_pages#home'
  resources :users
end

# config/routes.rb
```

※`resources` は以下と同値である。

```
GET    'users'     => 'users#index'
GET    'users/:id' => 'users#show'
GET    'users/new' => 'users#new'
POST   'users'     => 'users#create'
GET    'users/:id/edit' => 'users#edit'
DELETE 'users/:id' => 'users#destroy'
PUT    'users/:id' => 'users#update'
```

※`rake routes` コマンドでルートが追加されていることを確認できる。

### 2. ``
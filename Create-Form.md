## 概要

フォームを使って、ユーザの入力を受け取る。

参考URL：
https://railstutorial.jp/chapters/sign_up?version=5.0#sec-the_form_html

## フォームのview

### フォームの構造

```
<%= form_for(@user) do |f| %>
  .
  .
  .
<% end %>
```

`form_for`のブロックの中にフォームを記述する。

### テキストフィールド1

```
<%= f.label :name %>
<%= f.text_field :name %>
```

以上の埋め込みrubyは以下に展開のように展開される。

```
<label for="user_name">Name</label>
<input id="user_name" name="user[name]" type="text" />
```

### テキストフィールド2

```
<%= f.label :email %>
<%= f.email_field :email %>
```

以上の埋め込みrubyは以下に展開のように展開される。

```
<label for="user_email">Email</label>
<input id="user_email" name="user[email]" type="email" />
```

### テキストフィールド3

```
<%= f.label :password %>
<%= f.password_field :password %>
```

以上の埋め込みrubyは以下に展開のように展開される。

```
<label for="user_password">Password</label>
<input id="user_password" name="user[password]" type="password" />
```

## `form_for`と`form_tag`の使い分け

Railsのform_for/form_tagの使い分けは、  

- form_for: 任意のmodelに基づいたフォームを作るときに使う
  - 例えば、userモデルに基づいたuserのフォームを作成するとき。
- form_tag: modelに基づかないフォームを作るときに使う
  - 例えば、何のモデルに基づかない検索窓のようなフォームを作成するとき

である。
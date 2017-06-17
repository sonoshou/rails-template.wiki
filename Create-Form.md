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

## CSRF対策

Railsでは、CSRF対策として、formタグの内側に以下のHTMLが生成される。

```
<input name="utf8" type="hidden" value="&#x2713;" />
<input name="authenticity_token" type="hidden"
       value="NNb6+J/j46LcrgYUC60wQ2titMuJQ5lLqyAbnbAUkdo=" />
```

`authenticity_token`は更新するごとに異なる値となる。

## フォームの値の受け取り

`user_params` をプライベートメソッドとすることが慣習。

```
lass UsersController < ApplicationController
  .
  .
  .
  def create
    @user = User.new(user_params)
    if @user.save
      redirect_to @user
    else
      render 'new'
    end
  end

  private

    def user_params
      params.require(:user).permit(:name, :email, :password,
                                   :password_confirmation)
    end
end
```


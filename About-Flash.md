## 概要

Railsでは、ログイン時のメッセージや、登録や更新時の成功通知などの簡易な通知のために、**flash**という仕組みが用意されている。

参考URL:https://railstutorial.jp/chapters/sign_up?version=5.0#sec-the_flash

### サンプル

#### Controller

ユーザ登録後に、一度きりの `flash` を表示する例。

```
class UsersController < ApplicationController
  .
  .
  .
  def create
    @user = User.new(user_params)
    if @user.save
      flash[:success] = "Welcome to the Sample App!"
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

# app/controllers/users_controller.rb
```

#### Bootstrap

Bootstrap CSSは、このようなflashのクラス用に4つのスタイルを持っている。  
 (success、info、warning、danger)。

### view

Bootstrap CSS を使って、以下のようにhtmlを記述する。

```
<!DOCTYPE html>
<html>
  .
  .
  .
  <body>
    <%= render 'layouts/header' %>
    <div class="container">
      <% flash.each do |message_type, message| %>
        <div class="alert alert-<%= message_type %>"><%= message %></div>
      <% end %>
      <%= yield %>
      <%= render 'layouts/footer' %>
      <%= debug(params) if Rails.env.development? %>
    </div>
    .
    .
    .
  </body>
</html>

# app/views/layouts/application.html.erb
```

#### 共通のhtml

```
<!DOCTYPE html>
<html>
  .
  .
  .
  <body>
    <%= render 'layouts/header' %>
    <div class="container">
      <% flash.each do |message_type, message| %>
        <div class="alert alert-<%= message_type %>"><%= message %></div>
      <% end %>
      <%= yield %>
      <%= render 'layouts/footer' %>
      <%= debug(params) if Rails.env.development? %>
    </div>
    .
    .
    .
  </body>
</html>

# app/views/layouts/application.html.erb
```
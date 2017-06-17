## 概要

Railsでは、ログイン時のメッセージや、登録や更新時の成功通知などの簡易な通知のために、**flash**という仕組みが用意されている。

### サンプル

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
## 概要

テストの書き方について、備忘録を残す。  
網羅性はない。

### モデル

**userをcreateするテスト**

```
class UserTest < ActiveSupport::TestCase
  def setup
    @user = User.new(name: "Example User", email: "user@example.com")
  end
  
  test "should be valid" do
    assert @user.valid?
  end
end
```

`setup` メソッド内に記述することにより、  
テストの間、インスタンス変数にアクセスすることができる。
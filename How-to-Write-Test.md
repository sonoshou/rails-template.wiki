## 概要

テストの書き方について、備忘録を残す。  
網羅性はない。

## 基本的な書き方

`test` に**テストタイトル**を記述。  
`do` から `end` のブロックの間に、**テスト内容**を記述。

```
test "should be valid" do
  assert @user.valid?
end
```

### モデルのテスト

#### seuptメソッド

```
class UserTest < ActiveSupport::TestCase
  def setup
    @user = User.new(name: "Example User", email: "user@example.com")
  end
end
```

`setup` メソッド内に記述することにより、  
テストの間、インスタンス変数にアクセスすることができる。

#### assert と assert_not メソッド

```
class UserTest < ActiveSupport::TestCase
  def setup
    @user = User.new(name: "Example User", email: "user@example.com")
  end
  
  test "should be valid" do
    assert @user.valid?
  end
  
  test "name should be present" do
    @user.name = "     "
    assert_not @user.valid?
  end
end
```

`assert` と `assert_not` で、`true` と `false` の戻り値が期待通りか否かを判断する。

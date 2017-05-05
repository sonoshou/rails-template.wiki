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

## モデルのテスト

### seuptメソッド

```
class UserTest < ActiveSupport::TestCase
  def setup
    @user = User.new(name: "Example User", email: "user@example.com")
  end
end
```

`setup` メソッド内に記述することにより、  
テストの間、インスタンス変数にアクセスすることができる。

### assert と assert_not メソッド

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

## テストのサンプル

これらのサンプルは以下のクラス内に書かれたものとする。

```
class UserTest < ActiveSupport::TestCase
  def setup
    @user = User.new(name: "Example User", email: "user@example.com")
  end

  # ここにテストを記述。

end
```

### 存在性のテスト

```
test "name should be present" do
  @user.name = "     "
  assert_not @user.valid?
end

test "email should be present" do
  @user.email = "     "
  assert_not @user.valid?
end
```

### 長さのテスト

```
test "name should not be too long" do
  @user.name = "a" * 51
  assert_not @user.valid?
end

test "email should not be too long" do
  @user.email = "a" * 244 + "@example.com"
  assert_not @user.valid?
end
```

### 無効性のテスト

正規表現を用いた例。

```
test "email validation should reject invalid addresses" do
  invalid_addresses = %w[user@example,com user_at_foo.org user.name@example.
                         foo@bar_baz.com foo@bar+baz.com]
  invalid_addresses.each do |invalid_address|
    @user.email = invalid_address
    assert_not @user.valid?, "#{invalid_address.inspect} should be invalid"
  end
end
```

### 一意性のテスト

```
test "email addresses should be unique" do
  duplicate_user = @user.dup
  @user.save
  assert_not duplicate_user.valid?
end
```

ただし、メールアドレスの場合は、大文字と小文字を区別しないテストを実施する必要がある。

```
test "email addresses should be unique" do
  duplicate_user = @user.dup
  duplicate_user.email = @user.email.upcase
  @user.save
  assert_not duplicate_user.valid?
end
```

ただし、*Active Record*はデータベースレベルの一意性を保証しません。  
データベースレベルで一意性を保証するためには、  
データベース上の任意のカラムにインデックス (index) を追加し、  
そのインデックスが一意であるようにすれば解決します。  
また、インデックスにより、`find`などの検索が高速に動作します。
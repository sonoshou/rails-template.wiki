## 概要

モデルのバリデーション（検証）を実施する。

## 基本的な書き方

### validatesメソッド

```
class [モデル名] < ApplicationRecord
  validates :[カラム名], [検証内容]
end
```

### before_saveメソッド

保存する前に処理を実施する場合は、`before_save`を用いる。

```
class User < ApplicationRecord
  before_save { self.email = email.downcase }
  validates :name,  presence: true, length: { maximum: 50 }
  validates :email, presence: true, length: { maximum: 255 },
end
```

## 検証のサンプル

### 存在性を検証する

`presence` で指定する。

```
class User < ApplicationRecord
  validates :name, presence: true
  validates :email, presence: true
end
```

### 長さを検証する

`length` で指定する。

```
class User < ApplicationRecord
  validates :name, presence: true, length: { maximum: 50 }
  validates :email, presence: true, length: { maximum: 255 }
end
```

### 無効性を検証する

`format` で指定する。

```
class User < ApplicationRecord
  validates :name, presence: true, length: { maximum: 50 }
  VALID_EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i
  validates :email, presence: true, length: { maximum: 255 },
  format: { with: VALID_EMAIL_REGEX }
end
```

### 一意性を検証する

`uniqueness` で指定する。

```
class User < ApplicationRecord
  validates :name, presence: true, length: { maximum: 50 }
  VALID_EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i
  validates :email, presence: true, length: { maximum: 255 },
  format: { with: VALID_EMAIL_REGEX },
  uniqueness: true
end
```

ただし、メールアドレスの場合は、大文字と区別をしない検証を加える必要がある。

```
class User < ApplicationRecord
  validates :name, presence: true, length: { maximum: 50 }
  VALID_EMAIL_REGEX = /\A[\w+\-.]+@[a-z\d\-.]+\.[a-z]+\z/i
  validates :email, presence: true, length: { maximum: 255 },
  format: { with: VALID_EMAIL_REGEX }, uniqueness: { case_sensitive: false }
end
```
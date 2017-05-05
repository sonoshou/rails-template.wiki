## 概要

モデルのバリデーション（検証）を実施する。

### 存在性を検証する

`presence` のシンボルを `true` にする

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
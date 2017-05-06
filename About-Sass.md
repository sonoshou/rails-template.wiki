## 概要

**Ruby on Rails** の標準カスタムCSSである **Sass** について簡単に説明する。  
https://railstutorial.jp/chapters/filling_in_the_layout?version=5.0#sec-sass

## 特徴的な機能

Sass は CSS を拡張したものである。  
したがって、既存の CSS　をそのまま貼り付けても、基本的には動作する。  
ここでは、 CSS から主に拡張された機能を紹介する。

### ネスト

共通のパターンがある場合、ネストさせることができる。

```
.center {
  text-align: center;
}

.center h1 {
  margin-bottom: 10px;
}
```

以上と以下は等価である。

```
.center {
  text-align: center;
  h1 {
    margin-bottom: 10px;
  }
}
```

また、 **&** を使うことで、表現することもできる。

```
#logo {
  float: left;
  margin-right: 10px;
  font-size: 1.7em;
  color: #fff;
  text-transform: uppercase;
  letter-spacing: -1px;
  padding-top: 9px;
  font-weight: bold;
}

#logo:hover {
  color: #fff;
  text-decoration: none;
}
```

以上と以下は等価である。

```
#logo {
  .
  .
  .
  &:hover {
    color: #fff;
    text-decoration: none;
  }
}
```


### 変数

冗長になることを防ぐため、変数が使えるようになっている。

```
h2 {
  .
  .
  .
  color: #777;
}
.
.
.
footer {
  .
  .
  .
  color: #777;
}
```

以上と以下は等価である。

```
$light-gray: #777;
.
.
.
h2 {
  .
  .
  .
  color: $light-gray;
}
.
.
.
footer {
  .
  .
  .
  color: $light-gray;
}
```

### ミックスイン

CSSルールのグループをパッケージ化して複数の要素に適用することができる。

```
.debug_dump {
  .
  .
  .
  @include box_sizing;
}
```

以上と以下は等価である。

```
.debug_dump {
  .
  .
  .
  -moz-box-sizing:    border-box;
  -webkit-box-sizing: border-box;
  box-sizing:         border-box;
}
```
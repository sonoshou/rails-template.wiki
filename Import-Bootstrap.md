## 概要

CSSフレームワークのBootstrapを導入する。  
https://railstutorial.jp/chapters/filling_in_the_layout?version=5.0#sec-custom_css

### 手順

#### 1. Gemfileにbootstrap-sassの追加

**Gemfile**
```
source 'https://rubygems.org'

gem 'rails',          '5.0.0.1'
gem 'bootstrap-sass', '3.3.6'
.
.
.
```

#### 2. bootstrap-sassのインストール

```
bundle install
```

#### 3. カスタムCSSファイルの作成

```
touch app/assets/stylesheets/custom.scss
```

#### 4.カスタムCSSファイルの編集

**app/assets/stylesheets/custom.scss**
```
@import "bootstrap-sprockets";
@import "bootstrap";
```



# API URL

## ルール（随時、修正追加）

### URI設計([この記事を参考](https://qiita.com/KNR109/items/d3b6aa8803c62238d990))

- 短くて入力がしやすい
- 省略しない
- 大文字と小文字が混ざってない(基本は小文字)
- 単語はハイフン繋ぎ
- 単語は複数形を使う
- エンコードが必要な文字を使わない
- 更新がしやすい
- ルールが統一されている

#### 短くて入力がしやすい

無駄な情報(重複情報)を省いて簡潔なURIにする。

**【BAD】**
```
https://exmaple.com/service/api/search 
```

**【GOOD】**
```
https://exmaple.com/search 
```

#### 省略しない

**【BAD】**
```
https://exmaple.com/ja/u
```

**【GOOD】**
```
https://exmaple.com/users
```

#### 大文字と小文字が混ざってない(基本は小文字)

基本的には小文字で統一する。大文字と小文字が混ざっていると間違えやすくなる。

**【BAD】**
```
https://exmaple.com/Posts
```

**【GOOD】**
```
https://exmaple.com/posts
```

#### 単語はハイフン繋ぎ

単語をつなぐ場合はハイフンで繋ぐようにする。

**【BAD】**
```
https://exmaple.com/favorite_contents
```

**【GOOD】**
```
https://exmaple.com/favorite-contents
```

※ そもそも単語を連結する必要がある場合はURI設計から見直す場合もある

```
https://exmaple.com/favorite/contents
```

#### 単語は複数形を使う
**【BAD】**
```
https://exmaple.com/post/1
```

**【GOOD】**
```
https://exmaple.com/posts/1
```

#### エンコードが必要な文字を使わない

エンコードがあると可読性が下がり、URIから処理が推測できない

**【BAD】**
```
https://exmaple.com/%TENFLOJFL$JSKF3352nb%scsd%
```

#### 更新がしやすい

**【BAD】**
```
https://exmaple.com/alpha/contents/1
https://exmaple.com/beta/contents/1
```
**【GOOD】**
```
https://exmaple.com/contents/1
```

#### ルールが統一されている

パラメタをパスパラメタで渡すのか、クエリパラメタで渡すのかなどルールを統一化させる。

```
https://exmaple.com/beta/contents/1 # パスパラメタ
https://exmaple.com/alpha/contents/?id=1 # クエリパラメタ

## 参考文献

- https://qiita.com/KNR109/items/d3b6aa8803c62238d990
# CSSのスタイル
## CSSのバリデート
「[W3C CSS validator](https://jigsaw.w3.org/css-validator/validator.html.ja)」などの検証ツールを使用して正確なCSSを記述する。

## IDとクラスの命名
IDとクラス名には意味のある名前を使うこと。表示名や不可解な名前ではなく、具体的な名前を付ける。
```
/* 推奨: 役割を表してる */
#gallery {}
#login {}
.video {}

/* OK: 見た目を表してる */
.button-green {}
.clear {}

/* OK: 汎用的な名前 */
.aux {}
.alt {}

/* NG: 意味が分からない */
#yee-1901 {}

/* NG: 無意味な連番 */
.item-1 {}
.item-2 {}
.item-3 {}
```

## IDとクラスの命名スタイル
必要最低限の長さでIDとクラス名を使うこと。
```
/* OK */
#nav {}
.author {}

/* NG */
#navigation {}
.atr {}
```

## 疑似要素と疑似クラス
疑似要素には `:` を2つ、擬似クラスには `:` を1つで記載する。
```
/* 擬似要素 */
::after (:after)
::before (:before)
::cue (:cue)
::first-letter (:first-letter)
::first-line (:first-line)
::selection
::slotted()

/* 擬似クラス */
:active
:checked
:default
:defined
:disabled
:drop 
:empty
:enabled
:first
:first-child
:first-of-type
:focus
:focus-visible
:focus-within
:host
:host()
:hover
:indeterminate
:in-range
:invalid
:lang()
:last-child
:last-of-type
:left
:link
:matches() 
:not()
:nth-child()
:nth-last-child()
:nth-last-of-type()
:nth-of-type()
:only-child
:only-of-type
:optional
:out-of-range
:placeholder-shown 
:read-only
:read-write
:required
:right
:root
:scope
:target
:valid
:visited
```

## タイプセレクター
ID名とクラス名に不必要なタイプセレクターを付けない。
```
/* OK */
#example {}
.error {}

/* NG */
ul#example {}
div.error {}
```

## 省略形のプロパティ
省略可能な場合はショートハンドを使うこと。
```
/* OK */
border-top: 0;
font: 100%/1.6 palatino, georgia, serif;
padding: 0 1em 2em;

/* NG */
border-top-style: none;
font-family: palatino, georgia, serif;
font-size: 100%;
line-height: 1.6;
padding-bottom: 2em;
padding-left: 1em;
padding-right: 1em;
padding-top: 0;
```

## 0と単位
必要な場合を除き、「0」の値の後の単位指定は省略する。
```
margin: 0;
padding: 0;
```

## 16進数表記
可能な場合は3文字の16進数表記を使用する。
```
/* OK */
color: #ebc;

/* NG */
color: #eebbcc;
```

## 宣言を停止する
すべての宣言の後にセミコロン「;」を使用すること。
```
/* OK */
.test {
	display: block;
	height: 100px;
}

/* NG */
.test {
	display: block;
	height: 100px
}
```

## 宣言ブロックの分離
最後のセレクターと宣言ブロックの間に常にスペースを1つ入れる。
```
/* OK */
#video {
	margin-top: 1em;
}

/* NG */
#video{
	margin-top: 1em;
}
```

## プロパティと値の分離
プロパティと値の間に常にスペースを1つ入れる。
```
/* OK */
margin-top: 1em;

/* NG */
margin-top:1em;
```

## セレクターと宣言の分離
セレクターを複数指定する時はセレクターを改行する。
```
/* OK */
h1,
h2,
h3 {
	font-weight: normal;
	line-height: 1.2;
}

/* NG */
a:focus, a:active {
	position: relative; top: 1px;
}
```

## ルールの分離
ルールとルールの間は常に1行開ける。
```
html {
	background: #fff;
}

body {
	margin: auto;
	width: 50%;
}
```


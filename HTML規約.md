# 書式ルール
## インデント
Tab（推奨）もしくは半角スペース2つ分でインデントする。同一プロジェクト内でTabとスペースを混在させない。
```
<!-- 推奨 -->
<ul>
	<li>Great</li>
	<li>Great</li>
</ul>
<!-- OK -->
<ul>
  <li>Great</li>
  <li>Great</li>
</ul>

<!-- NG -->
<ul>
	<li>Great</li>
  <li>Great</li>
</ul>
```


## 大文字・小文字
タグや属性に使用する文字はすべて小文字のみ使用する。
```
<!-- OK -->
<img src="google.png" alt="Google">

<!-- NG -->
<A HREF="/">Home</A>
```


## 文末のスペース
文末の余計なスペースは削除する。
```
<!-- OK -->
<p>hoge</p>

<!-- NG -->
<p>hoge</p>  
```


# 全体的なメタルール
## エンコード
エンコードは、UTF-8（BOM無し）を使用する。
```
<meta charset="utf-8">
```

## コメント
必要に応じてコードの説明を記述する。


## viewport
特別な理由がない限り、以下のviewportを使用する。
```
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```



# HTMLのスタイル
## ドキュメントタイプ
HTML5を使用する。
```
<!DOCTYPE html>
```


## HTMLのバリデート
「[W3C HTML validator](https://validator.w3.org/)」などの検証ツールを使用して正確なHTMLを記述する。
```
<!-- OK -->
<!DOCTYPE html>
<meta charset="utf-8">
<title>Test</title>
<article>This is only a test.</article>

<!-- NG -->
<title>Test</title>
<article>This is only a test.
```


## セマンティックに書く
目的に応じた適切なHTMLを用いて記述する。  
例えば、見出しならh*要素、段落ならp要素、アンカーならa要素など目的に応じたHTML要素を使用する。  
目的に応じてHTMLを使用することは、アクセシビリティ、再利用、およびコード効率の理由から重要。
```
<!-- OK -->
<a href="recommendations/">テキストリンク</a>

<!-- NG -->
<div onclick="goToRecommendations();">テキストリンク</div>
```


## 代替コンテンツ
imgやvideoなどのマルチメディア要素には代替コンテンツを指定する。  
ただし、純粋な装飾用途など意味の持たないものに関しては代替コンテンツには空文字を指定する。
```
<!-- OK -->
<img src="spreadsheet.png" alt="スプレッドシートのスクリーンショット">
<!-- OK -->
<img src="circle.png" alt="">

<!-- NG -->
<img src="spreadsheet.png">
```


## 特殊文字の実体参照
実体参照を使用しない。（UTF-8は実体参照を必要としないため。）  
例外としてHTMLで特別な意味を持つ文字（ < や & など）は実体参照を使用する。
```
<!-- OK -->
The currency symbol for the Euro is “€”.

<!-- NG -->
The currency symbol for the Euro is &ldquo;&eur;&rdquo;.
```


# HTMLの書式
## 全体的な書式
ブロック・リスト・テーブル要素は改行し、それらのすべての子要素にはインデントを入れる。  
（リスト項目間の空白に関する問題が発生した場合は、すべてのli要素を1行にまとめることが可能。）
```
<!-- OK -->
<blockquote>
	<p><em>Space</em>, the final frontier.</p>
</blockquote>

<ul>
	<li>Moe</li>
	<li>Larry</li>
	<li>Curly</li>
</ul>

<table>
	<thead>
		<tr>
			<th scope="col">Income</th>
			<th scope="col">Taxes</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>$ 5.00</td>
			<td>$ 4.50</td>
		</tr>
	</tbody>
</table>
```


## `<section>`
`<section>` タグを利用する場合、直下には `<h1>` 〜 `<h6>` がないといけない。  
見出しになる内容がない場合は `<div>` タグを使う。


## `<nav><header><footer><main>`
グローバルナビなどのナビゲーションには `<nav>` タグを使用する。  
ページ共通部分のヘッダーには `<header>` タグを使用する。  
ページ共通部分のフッターには `<footer>` タグを使用する。  
そのページのメインコンテンツには `<main>` タグを使用する。


## クォーテーション
基本属性値にはダブルクオテーションを使う。  
シングルクォーテーションはどうしても必要とされる場合のみ使用できる。
```
<!-- OK -->
<a class="maia-button maia-button-secondary">Sign in</a>

<!-- 非推奨 -->
<a class='maia-button maia-button-secondary'>Sign in</a>
```


## 外部リンク
外部サイトに対してリンクしているサイトには `target="_blank"` を指定する。  
更に、自身が所有・関連・運用するWebサイトやアカウントに関するページでない場合は、 `rel="noopener noreferrer"` を指定する。
```
<!-- OK -->
<a href="http://www.hogehoge.com" target="_blank" rel="noopener noreferrer">外部リンク</a>
<!-- OK -->
<a href="http://www.mysite.com" target="_blank">外部リンク（自身の運営する別サイト）</a>

<!-- NG -->
<a href="http://www.hogehoge.com" target="_blank">外部リンク</a>
```


## hタグ（見出し）
hタグはレベルに沿って順番を守って使用する。  
同一セクション上で `<h2>` が `<h1>` の前に来てはいけない。  
レベルを飛ばしてhタグを使用してはいけない。  
`<h1>` はページ中に1つだけの使用を推奨とする。
```
<!-- OK -->
<section>
	<h1>h1</h1>
	<h2>h2</h2>
	<h3>h3</h3>
	<h2>h2</h2>
	<h3>h3</h3>
</section>

<!-- NG -->
<section>
	<h2>h2</h2>
	<h3>h3</h3>
</section>
<!-- NG -->
<section>
	<h1>h1</h1>
	<h3>h3</h3>
	<h2>h2</h2>
</section>
```



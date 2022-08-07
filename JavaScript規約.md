# JavaScriptのスタイル
## 文の終端
常にセミコロンを使う。
```
/* OK */
let name = 'Taketake';

/* NG */
let name = 'Taketake'
```

## 1行の長さ
1行80文字以内を目安として適宜改行する。

## 空行
以下の箇所で空行を追加する。
### if や for などのフロー制御文の前
```
if (true) {
	console.log(true)
}
// 空行
if (false) {
	console.log(false)
}
```

### メソッド（処理）の前
```
if (true) {
	getResult();
}
// 空行
function getResult() {
	return true;
}
```

### メソッドの中のローカル変数と最初の文の前
```
function getResult() {
	let value = 1;
// 空行
	return value++;
}
```

### メソッド内の論理的セクションの前
```
function getResult() {
	let value = 1;
// 空行
	value = value + 1;
}
```

# 命名規則
変数や関数などに使用する命名規則はキャメルケース小文字で始まり、その後に頭文字が大文字で単語が続く）を使う。
```
/* OK */
let nameName;

/* NG */
let NameName;

/* NG */
let name_name;
```

## 変数と関数
変数は名詞、関数は動詞を使う。
```
/* OK */
let count = 10;
let myName = 'Taketake';
let found = true;

/* NG: 関数と間違いやすい */
let getCount = 10;
let isFound = true;

/* OK */
function getName() {
  return myName;
}

/* NG: 変数と間違いやすい */
function theName() {
  return myName;
}
```

### 動詞参考例
- can, has, is はブーリアンを返す動詞
- get は非ブーリアンを返す動詞
- set は値を保存するために使われる動詞

## 定数
すべて大文字、単語の間はアンダースコアとする。
```
/* OK */
const MAX_COUNT = 10;
const URL = 'https://simplesimples.com/';
```

## JavaScript用セレクタ
JavaScriptの処理をさせるために名付けるセレクタにはidを使用せずclassを使用する。  
クラス名には必ず文頭に `js-` のプレフィックスを付与する。  
`js-` のプレフィックスが付与されているクラスにはCSSでスタイリングを行ってはいけない。  
※ただし、処理順の関係で初期表示のためのスタイルが必要な場合は例外とする。（display: none; など）
```
/* OK */
<h1 class="js-hoge">h1</h1>
element = document.querySelector('.js-hoge');

/* NG */
<h1 id="js-hoge">h1</h1>
element = document.querySelector('#js-hoge');

/* NG */
<h1 class="hoge">h1</h1>
element = document.querySelector('.hoge');
```

# リテラル値
## 文字列
文字列にはダブルクオートよりもシングルクオートを使う。  
常に1行内に収める。スラッシュを使って文字列内で改行してはいけない。
```
/* OK */
let name = 'Hi, I am Taketake.';
let name = "Hi, I'm Taketake.";

/* NG: シングルクオートのなかにシングルクオート */
let name = 'Hi, I\'m Taketake.';

/* NG: 次行に折り返している */
let longString = 'アイウエオ\
かきくけこ';
```

## 数値
数値は10進数の整数、e表記の整数、16進数の整数、小数点の前後に少なくとも1桁ずつある小数にする。8進数リテラルリテラルは使わない。
```
/* OK */
let count = 10; 　// Integer
let price = 10.0;　 // Decimal
let price = 10.00;　 // Decimal
let num = 0xA2; 　// 16進数

/* NG: 小数点で終わっている */
let price = 10.;

/* NG: 小数点で始まっている */
let price = .1;

/* NG: 8進数は非推奨 */
let num = 010;
```

## null
nullは、下記のケースで使う。
### OK
- オブジェクトの値が代入されないかもしれない変数を初期化するとき
- 初期化された変数と比較するとき
- 関数にオブジェクトを渡すとき
- 関数からオブジェクトを返却するとき

```
/* OK */
let person = null;
/* OK */
function getPerson() {
  return (condition)? new Person('Taketake'): null;
}

/* OK */
let person = getPerson();
if (person !== null) {
  doSomething();
}
```

### NG
- 引数が渡されたどうかをテストするときには、null は使わない
- 初期化されていない変数と値 null の比較テストをしない
```
/* NG: 初期化されていない変数とテストしている */
let person;
if (person != null) {
  doSomething();
}

/* NG: 引数が渡されたかをテストしている */
function doSomething(arg1, arg2) {
  if (arg2 != null) {
    doSomethingElse();
  }
}
```

## undefined
undefined は使わない。変数が宣言されているかどうかを利用するときにのみ、typeof演算子を使って undefined を使う。  
それ以外、つまり後でオブジェクトの値が代入されるかもしれないし、されないかもしれない変数を使うときは、null で初期化しておく。
```
/* OK */
if (typeof variable === 'undefined') {
  doSomething();
}

/* NG: undefinedリテラルを使用 */
if (variable === undefined) {
  doSomething();
}
```


# 変数、演算子
## 変数・定数の宣言
ECMAScript 6を使用できる環境ではvarを使用せず、letかconstを使用して宣言する。  
再代入を行わない変数は必ずconstを用いて定数として宣言する。
```
/* OK */
let name = 'Hello!';
name += 'World!';
const NAME = 'Hello!World!'

/* NG */
let name = 'Hello!World!'
```

## 等価性
特別な理由がない限り、== と != ではなく、 === と !== を利用する。
```
// 数値の5と文字列の5
console.log(5 == '5');    // true
console.log(5 === '5');    // false

// 数値の25と16進数の25
console.log(25 == '0x19');    // true
console.log(25 === '0x19');    // false

// 数値の1とtrue
console.log(1 == true);    // true
console.log(1 === true);    // false

// 数値の0とfalse
console.log(0 == false);    // true
console.log(0 === false);    // false

// null と undefined
console.log(null == undefined);    // true
console.log(null === undefined);    // false
```
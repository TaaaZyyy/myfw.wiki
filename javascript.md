# javascript基礎
## コールバック関数
ひとことで言うと、「引数として渡される関数」です。
他関数の引数として使用し、特定のタイミングで実行させることができます。「あの処理が終わった後に、この関数を実行したい」など。

### 引数の中で宣言(無名関数)
```
$('#trigger').click(function(e) {  // <-このfunctionがcallback
  console.log(e.currentTarget);
  return false;
});
```

### 予め宣言済みの関数を使用
#### 1. 引数なし
```
$('#trigger').click(showLog);
```
#### 2. 引数あり(function()をかませる)
```
myTurn(function() {
  sacrificeCard('ブルーアイズホワイトドラゴン');
});
```
#### 3. 引数あり(bind関数を使用)
```
myTurn(sacrificeCard.bind(null, 'ブルーアイズホワイトドラゴン'));
```
#### 4. 引数あり(呼び出し先の関数内で引数を設定)
```
function(callback, callback_arg) {
  console.log('オレのターン!');
  callback(callback_arg);
};
```



## argumentsオブジェクト
引数を配列のように扱える
配列ではなく、Iterator扱い
配列にするには
`Array.prototype.slice.call(arguments)`

## forEach
配列の繰り返し処理
```
strings.forEach((string, index) => {
    message += string;
    if (index < values.length) {
      message += `<b>${values[index]}<b>`
    }
  });
```
```
arr.forEach(function(value,index,arry) { ... });
// arr: 配列
// 引数 value: イテレート処理を行う配列の要素
// 引数 index: 配列の要素のインデックス
// 引数 arr: forEachを適用している配列
```



## map関数
配列を処理して新たな配列をつくる
```
arr.map(function(value,index,arry){...});
// arr: 配列
// 引数 value: イテレート処理を行う配列の要素
// 引数 index: 配列の要素のインデックス
// 引数 arr: mapを適用している配列
// 戻り値: 新たな配列の1要素
```




## クラス宣言
* 無名関数によるコンストラクタ
* コンストラクタの中でthisを使い、プロパティに値を設定
* newを使い、インスタンス化
* メソッドを定義するときはprototypeを使用する
* cf.エクマスクリプトのクラス宣言(Javaに似た形)

```
var Person = function(name, age) {
  this.name = name;
  this.age = age;
};
Person.prototype.jump = function() {
  console.log("Jump!");
};
var person = new Person("Tarou", 30);
person;
person.jump();
```

# EM6
## const, let
const: 定数(参照)。配列、ハッシュに追加することはできる。
let: 変数。ブロックスコープ。同じスコープで同じ変数名を再宣言することを禁止する。
var: 変数。関数スコープ: 関数の中であればブロックの外でも使用することができてしまう。使わないほうがいい。


## アロー関数
1. アロー関数はコールバックまたは無名関数の拡張であり、functionの記述に置き換わる。
2. アロー関数の引数が一つならば丸かっこを省略可能
3. 引数が複数あるか一つもない場合、丸括弧は必須
4. 中身が一部だけならば、処理内容の中括弧とreturnを省略できる
5. 4のやり方でオブジェクトを戻り値にするときは、丸かっこを囲む必要がある。

```
// 引数 => 戻り値
let funcName1 = x => x + 1;
let funcName2 = () => a + b;
let funcName3 = (x, y) => x + y;
let funcName4 = (a, b) => {
  let chuck = 42;
  return a + b + chuck;
};

var materials = ['Hydrogen','Helium','Lithium','Beryllium'];
console.log(materials.map(x => x.length));
//                       ↑ 引数  ↑ 戻り値
console.log(materials.map(x => {/* 処理 */}));
```


### アロー関数のthis
アロー関数のthisは親のthisを引き継ぐ
アロー関数の注意点
1. argumentsは使えない
2. コンストラクタにはふむきである


## 引数、スプレット
### 引数のデフォルト
```
function buy(item= {name:"milk"}, amount = [1,2,3]) {
}
```
### レスト演算子(...仮引数)
`function print(ele1,ele2,...arr){`
不特定複数の引数を配列で扱う
### スプレッド演算子(...配列)
配列を柔軟に扱う
配列のカギカッコを取り除いて展開(スプレッド)するイメージ


## テンプレートリテラル
文字列
### バッククオート
```
let message = `私の名前は${name}で、${age}歳です。`
```
${} はエクスプレッション(expression)という
エクスプレッション内はjavascriptのコードが書ける
```
let message = `私が好きな食べ物は、${foods.map(function(foods){  return `「${foods}」`}).join("、")}です。`;
```
### タグ付きテンプレート(tagged template)リテラル
`` output("a","b"); ``
`` output`"a","b"`; `` 丸括弧の代わりにバッククオートを使用する
第一引数がバッククオートで囲った部分のエクスプレッション以外の部分の配列。
第二引数以降がエクスプレッション部分(レスト演算子を使うと配列でまとめて取れる)。

### raw
エスケープシーケンスを文字列として表示する
```
function output(string, ...values) {
  console.log(string[0]);
  console.log(string.raw[0]);
}
output `私の名前は太郎です。\n18才です。`;
```

### String.raw``
Stringでも同じことができる
```
console.log(String.raw`あいう\nえお`);
```



## プロパティ
オブジェクトの各nameにあたる部分
### 単独記述
プロパティと変数名がおなじになることはよくある
その場合省略して表記することができる

### 計算表示(computed property name)
computed = javascript処理
[]は一種のエクスプレッション。動的に使用できる。プロパティ名をより柔軟に使用できる。
```
function getKey() {
  return "place";
}
let person = {
  firstname: "太郎",
  [key]: "山田",
  [getKey()]: "東京",
  ["birth" + getKey()]: "北海道"
};
console.log(person);
```

### メソッド
()に{}が続く場合、メソッドであることは明らか。
ecmascriptでは:functionを省略できる。
また、[]による動的表示もできる
```
let person = {
  firstname: "taro",
  age: 20,
//  getOlder: function(){this.age++;}
//  getOlder: () => {this.age++;}
  getOlder(){this.age++;}
// [getName()](){this.age++;}
};
person.getOlder();
console.log(person);
```


## モジュール(外部ファイル)
### モジュール化(外部ファイル化)
`` export function add(a, b) { ``
↓
```
import {add} from "./add";
let value = add(3,2);
```

### エイリアス
```
import {add as myAdd} from "./add";
let value2 = myAdd(3,2);
```

### ワイルドカード
```
import * as myAll from "./add";
let value = myAll.add(3,2);
```

### 重複呼び出し
```
import {add} from "./add";
import {add as myAdd} from "./add";
// import {
//   add as myAdd,
//   sub as mySub,
//   someone as guy
// } from "./add";
import * as myAll from "./add";
export function add(a, b) {
  return a + b;
}
export * from "./util";
```
### default
変数、関数、クラスを呼び出せる
```
export default {
  name: "Tom",
  add: add
}
```
↓
```
import myAll from "./add";
```



## クラス
### クラスの宣言
```
class Person {
  // コンストラクタの宣言
  constructor(name, age) {
    // プロパティの宣言
    this.name = name;
    this.age = age;
  }
  // メソッド宣言
  jump() {
    console.log("Jump!");
  }
}
```

### 継承
クラスの継承
extendsを使用
コンストラクタで親のコンストラクタを呼び出す必要がある
メソッドの上書きも可能
```
class Employee extends Person {
  constructor(name, age, years) {
    super(name, age);
    this.years = years;
  }
```

### 親クラスのメソッド
super.親クラスのメソッド名
でオーバーライド前のメソッドにアクセス可能

### 静的メソッド
宣言
```
// 静的な宣言の例 (クラスブロックの中で)
   static setName(person, name) {
       person.name = name;
   }
```
```
// 静的メソッドの使用
Person.setName(employee, "二郎");
```

### ゲッターとセッター
```
class Person {
  constructor(name, age) {
    this._name = name;
    this._age = age;
  }
  get name() {
    return `「${this._name}」`
  }
  set name(name) {
    this._name = name;
  }
}
let person = new Person("Taro", 20);
person;
// ゲッター  ()は不要
let name = person.name;
name;
// セッター
person.name = "Jiro"
```




## 分割代入
### 配列
簡潔かつわかりやすいコーディングが可能
```
var numbers = [1, 2, 3, 4];
var [a,b,c,d] = numbers;
// var [,,c,d] = numbers; // 一部のみ代入
// var [,c,d] = numbers;
[c,d] = [a,b];
```
```
function setConfig([isOn, amount]) {
  _isOn = isOn;
  _amount = amount;
}
setConfig([true,29]);
```

### オブジェクト
#### 代入先の変数名はオブジェクトのプロパティと同じにする場合
```
function getConfig() {
  return {
    isOn: true,
    amount: 10,
    hello: "Hello, world!",
    shouldDelete: true
  }
}

// 従来
// var config = getConfig();
// var isOn = config.isOn;
// var amount = config.amount;

// 分割代入
let {isOn, amount} = getConfig();
```
#### 任意の変数名を使用する場合
```
function getConfig() {
  return {
    isOn: true,
    amount: 10,
    servers: {
      a: "abcd",
      b: "efgh"
    }
  }
}
let {
  isOn: onOffInfo,
  amount: dataAmount,
  servers: {
    a: ServerA
  }
} = getConfig();
onOffInfo;
dataAmount;
ServerA;
```

#### オブジェクトの分割代入は仮引数で使用される
```
// 従来
// var config = {};
// function setConfig(isOn, amount) {
//   config.isOn = isOn;
//   config.amount = amount;
// }
// setConfig(true, 10);

// ES
var config = {};
function setConfig({isOn, amount}) {
  // 単独記述によるプロパティ宣言
  config = {isOn,amount};
}
setConfig({
  isOn: false,
  amount: 20
});
config;
```

### デフォルト
#### 配列
```
const arr = [1, 2];
let [a, b=2000, c=300] = arr;
a; // 1
b; // 2
c; // 300
```

#### オブジェクト
```
const obj = {
  isOn: true,
  amount: 10
};
var {isOn: serverOn, amount=1000, value="hoge"} = obj;
serverOn; // true
amount; // 10
value; // hoge
```


## イテラブル
### シンボル
```
// シンボル
// シンボルはプリミティブ型のデータ
let symbol = Symbol();
symbol;
console.log(typeof symbol); // symbol

// 引数を渡すことで独自のシンボルを作成することが可能
// 一旦作成したシンボルはそれ自身のみと等しくなる
// つまり比較したときにtrueとなるものをあとから作成することはできない
let symbolA = Symbol("symbol");
let symbolB = Symbol("symbol");
console.log(symbolA === symbolB); // false

// シンボルはオブジェクトのプロパティとして機能する
let obj = {
  [symbolA]: "hello, world!"
};
console.log(obj[symbolA]); // hello, world!

// しかし、通常のプロパティとしてはアクセスできない
// for in ループでもアクセスできない
obj; // {}
console.log(Object.getOwnPropertyNames(obj)); // []
console.log(JSON.stringify(obj)); // {}
console.log(Object.keys(obj)); // []

// アクセスする方法
// getOwnPropertySymbolsメソッド を使用する
// 戻り値は配列
console.log(Object.getOwnPropertySymbols(obj)); // [Symbol {}]
firstSymbol = Object.getOwnPropertySymbols(obj)[0];
console.log(symbolA === firstSymbol); // true

// エクマスクリプトを開発している人のための機能
// 互換性を解決するもの
// 作成するプロパティが既存のどのプロパティと競合しないようにするためのもの
// 一般的な開発ではあまり使用されない
```

### イテレータ
* イテラブル
    * イテレータを持つオブジェクト(ループ処理できるオブジェクト)
* イテレータは、 `[Symbol.iterator]()` で取得できる
* イテレータは `next()` を持つ
    * `next()` を使うごとに格納しているデータを取り出す
* `newxt()` の戻り値は `.value` と `.done` を持つ
    * `value` : 値そのもの
    * `done` : すでに最後まで取り出されたら `true` になる(このとき、 `value` は `undifiend` である)

### カスタムイテレータ
```
// 従来 → インデックスを使用
let arr = [10, 20, 30];
for (let i = 0; i < arr.length; i++) {
  console.log(i);
}
```
```
// イテレータ
// 配列は自動でイテレータが設定されている
let iter = arr[Symbol.iterator](); // ★
console.log(iter.next()); // ​​​​​{ value: 10, done: false }​​​​
```
```
// 独自のイテレータ
// Symbol.iteratorメソッドを定義する
let nums = {
  [Symbol.iterator](){
    // valueプロパティとなるデータをここに記述する
    let data = [1,2,3,4];
    let num = 0;
    // next関数を返す
    return {
      next(){
        return {
          value: data[num],
          done: num++ >= data.length
        }
      }
    }
  }
};
let iter = nums[Symbol.iterator]();
console.log(iter.next()); // ​​​​​{ value: 1, done: false }​​
```
### for/ofループ
```
let arr = [10, 20, 30];

// for/inループ
for (n in arr) {
  console.log(n); // 0,1,2
}

// for/ofループ
for (n of arr) {
  console.log(n); // 10, 20, 30
}

// インデックスにアクセスしたい場合
for (n of arr.keys()) {
  console.log(n); // 0, 1, 2
}

// インデックスと値を両方扱いたいとき
for (n of arr.entries()) {
  console.log(n); // [0, 10], [1,20], [2,30]
}
```

## ジェネレータ(generator)
### ジェネレータの宣言
1. function*を使って宣言する
2. 中でyieldを使う
    yield = 産出する、生み出す

ジェネレータの戻り値はイテレータ
yield は return に似ていて、直後の値をvalueとして返す

イテレータをより複雑にした処理を行い得る

### メソッドジェネレータ


### 活用例
* フィボナッチ数列
    * yeild で処理が止まるため、無限ループを有効活用できる
    * next()は引数をもたせ、generatorの中で使用することができる
        * yieldの戻り値として使用する
        * このときはyieldで処理は止まらない
### 簡略法

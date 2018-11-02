# EM6
## const, let
const: 定数(参照)。配列、ハッシュに追加することはできる。
let: 変数。ブロックスコープ。同じスコープで同じ変数名を再宣言することを禁止する。
var: 変数。関数スコープ: 関数の中であればブロックの外でも使用することができてしまう。使わないほうがいい。


## アロー関数
1. アロー関数はコールバックまたは無名関数の拡張であり、functionの記述に置き換わる。
2. アロー関数の引数が一つならば丸かっこを省略可能
3. 引数が複数あるか一つしかない場合、丸括弧は必須
4. 中身が一部だけならば、処理内容の中括弧とreturnを省略できる
5. 4のやり方でオブジェクトを戻り値にするときは、丸かっこを囲む必要がある。

```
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

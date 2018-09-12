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

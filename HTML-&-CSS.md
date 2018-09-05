## CSS
### フォント
font-family
font-size
font-weight: 太さ（nomal/bold）
line-height: 行間（単位無しで相対的な行間指定）
text-align
text-decoration: 装飾線（none/underline/overline/line-through）

### 単位
* 相対単位
    * px: ディスプレイ画素を1とする
    * %
    * em: 親要素の大文字Mの高さを1とする
    * rem: root要素（html要素）の大文字Mの高さを1とする
* 絶対単位
    * pt: 1/72インチ相当（2.54cm）
実務ではem、remを使用することが多い。

### webフォント
* 欧文フォント
    Webフォントが普及している。
* 和文フォント
    普及していない。文字数が多くデータ量が多く、課題が多い。
[Google Fonts](https://fonts.google.com/)
[Google Fonts 日本語版](https://googlefonts.github.io/japanese/)
[モリサワフォント](https://typesquare.com/ja/service/)
[fontawesome(アイコン)](https://fontawesome.com/?from=io)



## 段組み
### フロートレイアウト
フロートレイアウトで段組みレイアウトを実装するポイント
1. widthプロパティで、各要素の幅を指定する。
2. 横並びにしたい要素にfloatプロパティを指定してフロートさせる。
3. clearプロパティでフロートを解除する。

### CSS Flexible Box Layout
`display: flex;` を使う
配置は一次元

### CSS Grid Layout
`dixplay: grid` を使う
配置は二次元
https://qiita.com/kura07/items/e633b35e33e43240d363



## Bootstrap
メリット
すばやくアイデアのプロトタイプを形にする
すばやくアプリケーション全体を構築できる
デメリット
良くも悪くもテンプレート。似たようなデザインのサイトになりがち
↓
管理画面とか

### グリッドシステム
<!-- 基本 -->
div.col>div.col*3>
<!-- 幅指定（画面を12分割して指定） -->
div.col>div.col-2*3>
<!-- 画面サイズ別に幅指定を変更する -->
なし sm （スマホ） mg （タブレット） lg （PC） xl
div.col>div.col-md-1.col-sm-3*12>
<!-- 入れ子も可能 -->



## javascript
ECMAScript

### 関数
- function命令
    ```function 関数名(引数) {}```
- 関数リテラル（匿名関数、無名関数
    ```var 関数名 = function(引数) {}```
- Functionコンストラクタ
    ```var 変数名 = new Function(引数の文字列,関数本体の処理);```



## DOM(Document Object Model)
### DOMツリー
HTMLのタグ構造をツリーで表したもの
Documentを頂点とする
DOMツリーの一つ一つのオブジェクトがノード
* Document
    * html
        * head
        * body

### ブラウザオブジェクトの階層構造
* Windowオブジェクト: ブラウザを操作するための機能を集めたオブジェクト。ブラウザオブジェクトの最上位
    * Documentオブジェクト: Windowオブジェクト内に表示された、HTMLで表現されているコンテンツを保持しているオブジェクト。
        * Formオブジェクト: Formに関する情報を提供。Formの操作。
            * Elementオブジェクト: HTMLドキュメントにおける、要素（タグ）のこと
        * Anchorオブジェクト: ページ上のアンカー（aタグ）に関する情報を扱う。
        * Imagesオブジェクト: 画像に関する情報の提供。画像を操作する機能の提供。
    * Locationオブジェクト: 現在表示されているページのロケーション（表示URLアドレス）に関する情報を保持
    * Historyオブジェクト: ブラウザの履歴の操作。画面上に表示しているページの移動などの操作。
    * Navigator: ブラウザ名やバージョンなど、ブラウザ固有の情報を提供する。
    * Screenオブジェクト: ディスプレイに関する情報を提供。

### DOM操作メソッド
* document.getElementById(id)
* document.getElementsByTagName(tagName)
* document.getElementsByName(name) : ラジオボタン、チェックボックスなどname属性が等しい要素軍の取得に利用
* document.getElementsByClassName(name)
* document.createElement(name) : ノードを作成するだけのため、別途階層に追加する処理が必要
* document.createTextNode() : ノードを作成するだけのため、別途階層に追加する処理が必要
* element.appendChild(node) : 指定された要素を下剤の最後の子要素として追加
* parentNode.replaceChild(newChild,oldChild) : oldChildをnewChildに置き換える
* element.setAttribute(要素名,要素値)
* var oldChild = element.removeChild(child)

### Elementオブジェクト
innerText: コンテンツを取得
parentNode: 親ノードの取得



## イベントとイベントハンドラ
* どの要素に
* どのイベントが発生したときに
* どのイベントハンドラを使うか

### 開始タグの中の属性を使って関連付ける方法
```<input type="button" value="クリックしてください" onclick="clicked()">```

### プロパティを使って関連付ける方法
```オブジェクト名.onイベント名 = function() {イベントハンドラ};```

### イベント
onclick
onload: 関連付けられた要素が読み込み終わったときに起こるイベント

### addEventListener
一つの要素や一つのイベントに対して複数のイベントハンドラを設定できる
onxxは一つの要素や一つのイベントに対して一つしかイベントハンドラを設定できない
```要素オブジェクト.addEventListener(イベントの種類,function(){イベントハンドラ},false);```
イベントの種類は文字列で指定 `click` とか



## AWS
### IAM
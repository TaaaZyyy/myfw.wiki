## 概要


## Lightningコンポーネントバンドル作成
`sfdx force:lightning:component:create -n name -d directory`

## 利用できるLightningバンドルを設定
`<aura:component>` に以下を設定
* Lightningタブ: `implements="force:appHostable`
* Lightningページ: `implements="flexipage:availableForAllPageTypes"` および `access="global"`
* Lightningレコードページ: `implements="flexipage:availableForRecordHome, force:hasRecordId"` および `access="global"`
* Lightningコミュニティページ: `implements="forceCommunity:availableForAllPageTypes"` および `access="global"`
* Lightningクイックアクション: `mplements="force:lightningQuickAction"`

## 構築中のLightningコンポーネントを表示可能にする
Lightning コンポーネントの構築中に、2 通りの方法でコンポーネントをプレビューできます。
* コンポーネントを Lightning アプリケーションに追加する
* コンポーネントをページに配置する。

## .cmpの作成
### SLDSを参考にして、要素を組み立てていく
- [Blueprint Overview - Lightning Design System](https://www.lightningdesignsystem.com/components/overview/)
### Lightningコンポーネントライブラリを参考にして、要素を組み立てていく
- [Components - Salesforce Lightning Component Library](https://developer.salesforce.com/docs/component-library/overview/components)
- `https://<myDomain>.lightning.force.com/componentReference/suite.app`


## データのバインド (attribute)
.cmp に `<aura:attribute name="" type="" default="">` を追加する
- [サポートされる aura:attribute の型 | Lightning コンポーネント開発者ガイド | Salesforce Developers](https://developer.salesforce.com/docs/atlas.ja-jp.214.0.lightning.meta/lightning/ref_aura_attribute.htm)
- [属性と式 単元 | Salesforce Trailhead](https://trailhead.salesforce.com/ja/trails/lex_dev/modules/lex_dev_lc_basics/units/lex_dev_lc_basics_attributes_expressions)

## form
### 単方向
ボタンを押したときに反映する

1. .cmp で input の aura:id を設定

    ```
    <input class="slds-input" aura:id="myInput" type="text"/>
    <button class="slds-button slds-button_brand slds-m-top_small" name="Update" type="submit" onclick="{!c.updateValue}">Update</button> 
    ```

2. .js で 入力値を参照

    ```var val = component.find("myInput").getElement().value;```

### 双方向データバインド (バインディング)
attributeを参照する複数の場所で即時に変更が反映される(入力しながら反映される！)

```
<lightning:input aura:id="myInput" type="text" value="{!v.greeting}"/>
```


- [フォームを使用したデータの入力 単元 | Salesforce Trailhead](https://trailhead.salesforce.com/ja/trails/lex_dev/modules/lex_dev_lc_basics/units/lex_dev_lc_basics_forms)

## javascriptコントローラ
コントローラとは、コードのコレクションであり、「何かが発生した」ときのアプリケーションの動作を定義します。「何か」とは、ユーザ入力、タイマーなどのイベント、データ更新などです。次の一連の手順では、クライアント側 JavaScript コントローラを使用して、更新ボタンが、クリックされたらアクションを実行するようにします。

`return null` をつけないと再読込される？
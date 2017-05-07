## リンク
[HTML5,CSS3,Javascript対応状況がわかるサイトまとめ](http://qiita.com/svjunic/items/0087a5d187838d136840)

## オブジェクトとは
主役は「モノ」そのもの  
オブジェクトを利用する演算子 new演算子  
new演算しはオブジェクトのインスタンスを作成する。

## クロージャ
引数を内部のfunctionに受け渡す仕組み

```html:sample
function test(hoge) {  
  return function (hage) {  
      return hoge + hage;  
  }  
}  
var fn = test(1);  
alert(fn(2));  
alert(fn(10));
```

## コールバック
引数として渡される関数
```
function test(collback) {
  alert("メソッド実行だお");
  collback();
}
test(function () { alert("コールバック実行だお") });
```

## プロトタイプ
Javascriptにはクラスがなくプロトタイプ「ひな形」が存在する。  
Javascriptでは関数(Functionオブジェクト)にクラスとしての役割を与えている

Javascriptのクラス定義  
```
var Member = function(){};
```

インスタンス化
```
var mem = new Member();
```

### コンストラクタ
オブジェクトを生成することを想定した関数オブジェクト

```
var Member = function (firstName, lastName) {
   this.firstName = firstName;
   this.lastName = lastName;
   this.getName = function () {
   return this.lastName + ' ' + this.firstName;
 }
};
var mem = new Member('四方田', '春海');
document.writeln(mem.getName());
```

### クラスのプロパティとメソッド
* プロパティ　→　値がオブジェクト
* メソッド　　→　値が関数オブジェクト  
上記の例では、firstNameがプロパティ、getNameがメソッド
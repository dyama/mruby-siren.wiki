## 要約

Trans クラスは、幾何形状のトランスフォーメーション(変形)のための行列(移動、回転、拡縮)情報を保持するためのクラスです。 Open CASCADE にける [gp_Trsf](http://dev.opencascade.org/doc/refman/html/classgp___trsf.html) クラスに対応しています。

## 特異メソッド

* `new -> Trans`
  - 空の Trans オブジェクトを作成します。

## インスタンスメソッド

* `inspect -> String`, `to_s -> String`
  - Trans オブジェクトが格納している行列を人間の目で読める文字列として返します。

* `invert -> nil`
  - .
* `invert! -> nil`
  - .
* `matrix -> nil`
  - .
* `matrix= -> nil`
  - .
* `mirror! -> nil`
  - .
* `multiply -> nil`
  - .
* `multiply! -> nil`
  - .
* `negative? -> nil`
  - .
* `power -> nil`
  - .
* `power! -> nil`
  - .
* `reverse -> nil`
  - .
* `reverse! -> nil`
  - .
* `rotate! -> nil`
  - .
* `rotatef -> nil`
  - .
* `rotatef= -> nil`
  - .
* `scale! -> nil`
  - .
* `scalef -> nil`
  - .
* `scalef= -> nil`
  - .
* `to_a -> nil`, `to_ary -> nil`
  - .
* `translate! -> nil`
  - .
* `translatef -> nil`
  - .
* `translatef= -> nil`
  - .

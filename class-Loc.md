## 要約

Loc クラスは、幾何形状のロケーション情報を定義するためのクラスです。ロケーション情報は、幾何形状のローカル座標系を表し、方向や大きさ、位置などのトランスフォーメーション(変形)情報をネストして保持しています。 Open CASCADE における [TopLoc_Location](http://dev.opencascade.org/doc/refman/html/class_top_loc___location.html) クラスに対応しています。

## インスタンスメソッド

* `identity?`
  - ロケーションが恒等写像状態であれば真を返します。

* `identity!`
  - ロケーションを恒等写像の状態にします。破壊的メソッドです。

* `first_datum`
* `first_power`
* `next`
* `trans`
* `inverted`
* `multiplied`
* `divided`
* `predivided`
* `powered`
* `hashcode`
* `equal?`
* `self == other`
* `dump`
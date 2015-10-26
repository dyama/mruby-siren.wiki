## 要約

ベクトルを扱うためのクラスです。これは Open CASCADE の gp_Vec クラスの機能をラッピングしたクラスであり、Ruby の Vector クラスとは別のものです。

## 特異メソッド

* `new(x, y, z) -> Vec`
  - Vec オブジェクトを作成します。 引数を省略すると、 `[0, 0, 0]` の要素を持つベクトルが作成されます。

* `zero -> Vec`, `origin -> Vec`
  - `[0, 0, 0]` の要素のベクトルを返します。

* `xdir -> Vec`, `ydir -> Vec`, `zdir -> Vec`
  - それぞれ `[1, 0, 0]`, `[0, 1, 0]`, `[0, 0, 1]` の要素のベクトルを返します。

## インスタンスメソッド

* `self == other -> bool`
* `self + other -> Vec`
* `self - other -> Vec`
* `-self -> Vec`
* `self * float -> Vec`
* `self / float -> Vec`

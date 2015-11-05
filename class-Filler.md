## 要約

Filler クラスは、高度な幾何演算によって複雑な曲面を生成するためのクラスです。主に穴埋め（Filling）用途に用いられます。 Open CASCADE の [BRepFill_Filling](http://dev.opencascade.org/doc/refman/html/class_b_rep_fill___filling.html) クラスに相当します。

## 特異メソッド

* `new(degree=3, nb_pts_on_cur=15, nb_iter=2, anisotropie=false, tol2d=0.00001, tol3d=0.0001, tolang=0.01, tolcurv=0.1, maxdeg=8, maxsegments=9) -> self`
  - Filler オブジェクトを作成します。

## インスタンス メソッド

* `add_bound(edge, order) -> nil`
  - 生成する曲面の外周線となるエッジを追加します。

* `add(edge|point) -> nil`
  - 生成する曲面が通過する点・エッジを追加します。

* `build -> nil`
  - 曲面生成処理を実行します。

* `done? -> bool`
  - 曲面生成処理に成功していたら真を返します。

* `face -> Shape | nil`
  - 曲面生成処理にて生成されたフェイスを返します。

* `g0error(index=nil) -> float`
* `g1error(index=nil) -> float`
* `g2error(index=nil) -> float`


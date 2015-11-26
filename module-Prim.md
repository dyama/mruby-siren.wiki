## 要約

Prim モジュールは、プリミティブを作成するモジュール関数を提供するモジュールです。 Open CASCADE における [BRepPrimAPI](http://dev.opencascade.org/doc/refman/html/package_brepprimapi.html) パッケージに対応しています。

## モジュール関数

* `box(size, pos=Vec::origin) -> Shape`
  - 直方体のソリッドを生成します。

* `sphere(radius, pos=Vec::origin) -> Shape`
  - 球状のソリッドを生成します。

* `cylinder(op, dir, radius, height, angle) -> Shape`
  - 円柱状のソリッドを生成します。

* `cone(op, dir, radius1, radius2, height, angle) -> Shape`
  - 円錐状のソリッドを生成します。

* `torus(op, dir, radius1, radius2, angle) -> Shape`
  - ドーナツ状のソリッドを生成します。

* `halfspace(surf, [x, y, z]) -> Shape`
  - ハーフスペースと呼ばれる、surf (FACEまたはSHELL) を境界に持つ特殊なソリッドを生成します。 第2引数で指定した座標側がソリッドの内側になります。指定した側のソリッドの大きさは無限大になります。このメソッドを使って作成したソリッドモデルは、主にブーリアン演算時に cut する際に用います。

* `oneaxis -> Shape`
  - 未実装です。呼び出すと例外を吐きます。

* `prism -> Shape`
  - 未実装です。呼び出すと例外を吐きます。

* `revol -> Shape`
  - 未実装です。呼び出すと例外を吐きます。

* `revolution -> Shape`
  - 未実装です。呼び出すと例外を吐きます。

* `sweep -> Shape`
  - 未実装です。呼び出すと例外を吐きます。

* `wedge -> Shape`
  - 未実装です。呼び出すと例外を吐きます。

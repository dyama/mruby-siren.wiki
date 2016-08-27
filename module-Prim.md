## 要約

Prim モジュールは、プリミティブを作成するモジュール関数を提供するモジュールです。 Open CASCADE における [BRepPrimAPI](http://dev.opencascade.org/doc/refman/html/package_brepprimapi.html) パッケージに対応しています。

このモジュールに含まれるメソッドは、[[Siren モジュール|module-Siren]] からも呼び出すことができます。

## モジュール関数

* `box(size, pos=[0, 0, 0]) -> Shape`, `box2p(p1, p2) -> Shape`, `boxax(size, pos, dir) -> Shape`
  - 直方体のソリッドを生成します。box(size)は左上、box(size, pos)は右上、box2pは左下、boxaxは右下の図です。
  - ![](http://dev.opencascade.org/doc/overview/html/modeling_algos_image026.png)

* `sphere(radius, pos=[0, 0, 0]) -> Shape`
  - 球状のソリッドを生成します。
  - ![](http://dev.opencascade.org/doc/overview/html/modeling_algos_image031.png)

* `cylinder(op, dir, radius, height, angle) -> Shape`
  - 円柱状のソリッドを生成します。
  - ![](http://dev.opencascade.org/doc/overview/html/modeling_algos_image029.png)

* `cone(op, dir, radius1, radius2, height, angle) -> Shape`
  - 円錐状のソリッドを生成します。
  - ![](http://dev.opencascade.org/doc/overview/html/modeling_algos_image030.png)

* `torus(op, dir, radius1, radius2, angle) -> Shape`
  - ドーナツ状のソリッドを生成します。
  - ![](http://dev.opencascade.org/doc/overview/html/modeling_algos_image032.png)

* `halfspace(surf, [x, y, z]) -> Shape`
  - ハーフスペース(半空間)と呼ばれる、surf (FACEまたはSHELL) を境界に持つ特殊な領域のソリッドを生成します。 第2引数で指定した座標側がソリッドの内側になります。指定した側のソリッドの大きさは無限大になります。指定した surf によって、世界が二分されるイメージです。このメソッドを使って作成したソリッドモデルは、主にブーリアン演算時に cut する際に用います。

* `prism -> Shape`
  - 多面体ソリッドを生成します。未実装です。呼び出すと例外を吐きます。
  - ![](http://dev.opencascade.org/doc/overview/html/modeling_algos_image034.png)

* `revol -> Shape`
  - 未実装です。呼び出すと例外を吐きます。
  - ![](http://dev.opencascade.org/doc/overview/html/modeling_algos_image035.png)

* `revolution -> Shape`
  - 回転体ソリッドを生成します。未実装です。呼び出すと例外を吐きます。

* `wedge -> Shape`
  - ウェッジ(斧の刃のような形状)のソリッドを生成します。未実装です。呼び出すと例外を吐きます。
  - ![](http://dev.opencascade.org/doc/overview/html/modeling_algos_image027.png)

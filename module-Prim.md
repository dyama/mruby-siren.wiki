## 要約

Prim モジュールは、プリミティブを作成するモジュール関数を提供するモジュールです。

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

* `halfspace -> Shape`
  - .

* `oneaxis -> Shape`
  - .

* `prism -> Shape`
  - .

* `revol -> Shape`
  - .

* `revolution -> Shape`
  - .

* `sweep -> Shape`
  - .

* `wedge -> Shape`
  - .

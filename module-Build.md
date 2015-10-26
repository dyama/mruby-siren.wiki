## 要約

Build モジュールは、 [[Shape|class-Shape]] オブジェクトを生成するためのメソッド群が用意されています。 Open CASCADE における BRepBuilderAPI パッケージに相当します。

## モジュール関数

* `copy(shape, copy_geom=true) -> Shape`
  - shape を複製します。 copy_geom が真の時、ジオメトリーも含めて複製します。

* `vertex(XYZ) -> Shape`
  - バーテックスを作成します。

* `line(sp, tp) -> Shape`
  - 線分を作成します。

* `infline(op, dir) -> Shape`
  - 無限直線を作成します。

* `polyline(ps) -> Shape`
  - 点列 ps からポリラインを作成します。

* `curve(ps, vs=nil) -> Shape`
  - 点列 ps を通過する曲線を作成します。vs は入出力ベクトルの列です。 ps の要素数と vs の要素数は一致する必要があります。入出力ベクトルを明示的に指定しなくてもよい vs 中の要素には nil を指定します。

* `wire(es, tol=0.001) -> Shape`
  - エッジのリストからワイヤーを生成します。

* `arc -> Shape`
  - .
* `arc3p -> Shape`
  - .
* `circle -> Shape`
  - .
* `circle3p -> Shape`
  - .
* `plane -> Shape`
  - .
* `face -> Shape`
  - .
* `infplane -> Shape`
  - .
* `polygon -> Shape`
  - .
* `nurbscurve -> Shape`
  - .
* `beziersurf -> Shape`
  - .
* `nurbssurf -> Shape`
  - .
* `sewing -> Shape`
  - .
* `solid -> Shape`
  - .
* `compound -> Shape`
  - .

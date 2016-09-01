## 要約

Build モジュールは、 [[Shape|class-Shape]] オブジェクトを生成するためのメソッド群が用意されています。 Open CASCADE における [BRepBuilderAPI](http://dev.opencascade.org/doc/refman/html/package_brepbuilderapi.html) パッケージに相当します。

このモジュールに含まれるメソッドは、[[Siren モジュール|module-Siren]] からも呼び出すことができます。

## モジュール関数

* `copy(shape, copy_geom=true) -> Shape`
  - shape を複製します。 copy_geom が真の時、ジオメトリーも含めて複製します。

* `vertex([x, y, z]) -> Shape`
  - バーテックスを作成します。

* `line(sp, tp) -> Shape`
  - 線分を作成します。

* `infline(op, dir) -> Shape`
  - 無限直線を作成します。

* `polyline([p1, p2, ... ]) -> Shape`
  - 2要素以上の点を含む点列からポリラインを作成します。

* `curve([p1, p2, ...], [v1, v2, ...]=nil) -> Shape`
  - 指定した点列を通過する曲線を生成します。第1引数は、2つ以上の要素を持つ頂点の列を指定します。第2引数は、各頂点を通過する際、その頂点に曲線がどのような角度で入るかを指定する接ベクトルの列です。 頂点数と接ベクトルの要素数は一致する必要があります。接ベクトルを明示的に指定しなくてもよい頂点には nil を指定します。

* `wire([e1, ...], tol=0.001) -> Shape`
  - 1つ以上のエッジを含むリストからワイヤーを生成します。第2引数はワイヤーとして各々のエッジを結合するための距離トレランスです。

* `arc(op, dir, vx, radius, start_angle, term_angle) -> Shape`
  - 円弧を作成します。各引数は次のとおりです。
    - op 原点
    - dir 方向
    - vx v軸方向
    - radius 半径
    - start_angle 開始角(ラジアン)
    - term_angle 終了角(ラジアン)

* `arc3p(p1, p2, p3) -> Shape`
  - 3点を通過する円弧を作成します。

* `circle(op, dir, radius) -> Shape`
  - 原点、方向、半径を指定して円を作成します。

* `circle3p(p1, p2, p3) -> Shape`
  - 3点を通過する円を作成します。

* `plane(op, norm, vdir, umin, umax, vmin, vmax) -> Shape`
  - 矩形状の平面を作成します。各引数は次のとおりです。
    - op 原点
    - norm 法線方向
    - vdir v軸方向
    - umin u軸方向の範囲の最小値
    - umax u軸方向の範囲の最大値
    - vmin v軸方向の範囲の最小値
    - vmax v軸方向の範囲の最大値

* `face(wire, force_plane) -> Shape`
  - 与えられた wire を外周線とする面を生成します。 force_plane を真にすると、強制的に平面として作成を試みます。

* `infplane(op, norm) -> Shape`
  - 原点 op を通過し、法線方向 norm を持つ無限平面を作成します。

* `polygon([p1, p2, p3, ...], force_plane) -> Shape`
  - 与えられた点列を外周線とする面を生成します。 force_plane を真にすると、強制的に平面として作成を試みます。

* `nurbscurve(degree, knots, mults, poles, ws=nil, first=nil, last=nil) -> Shape`
  - NURBS 曲線を生成します。

* `beziersurf(ps, ws=[]) -> Shape`
  - Bezier曲面を生成します。

* `nurbssurf(udeg, vdeg, uknots, vknots, poles, wire=nil) -> Shape`
  - NURBS 曲面を生成します。

* `sewing([face1, face2, ...], tol=nil) -> Shape`
  - フェイスのリストからシェルを作成します。

* `solid(shell) -> Shape`
  - シェルからソリッドを作成します。

* `compound([shape1, shape2, ...]) -> Shape`
  - 1つ以上のシェイプのリストからコンパウンドを作成します。

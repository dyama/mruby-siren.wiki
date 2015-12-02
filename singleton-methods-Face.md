## 要約

`Shape#shapetype` が `ShapeType::FACE` の Shape オブジェクトを FACE と呼び、次の特異メソッドを含みます。

## 特異メソッド

* `normal -> Vec`
  - uvパラメータにおける法線ベクトルを返します。

* `to_bezier -> Shape`
  - ジオメトリーを NURBS 曲面から BEZIER 曲面に変換します。

* `split(wire) -> [face, ...]`
  - 指定された面上線 wire で曲面を分割したものを返します。

* `triangle(liner_deflection, angle) -> Shape`
  - 曲面を3角形頂点座標のリストに変換します。
    - liner_deflection : 曲面の歪み量
    - angle : 角度
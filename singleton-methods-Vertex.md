## 要約

[[Siren|module-Siren]]::[[Shape|class-Shape]] 型のオブジェクトのうち、[[Siren|module-Siren]]::[[Shape|class-Shape]].shapetype が [[Siren|module-Siren]]::[[Shape|class-Shape]]::VERETEX のものは、次の特異メソッドを持ちます。VERTEX とは、3次元の点を表わすオブジェクトです。

## 特異メソッド

----
### 3次元座標値を配列で返す

    xyz -> [x, y, z]
    to_a -> [x, y, z]

VERTEX の3次元座標値を配列として返します。

#### 例)
    point = Siren.vertex [1, 2, 3]
    p point.xyz  # => [1, 2, 3]
    p point.to_a # => [1, 2, 3]
----
### 座標値から Vec 型を生成する

    to_v -> Vec

バーテックスの3次元座標値の x, y, z 要素を持つ [[Vec|class-Vec]] 型のオブジェクトを返します。

#### 例)
    point = Siren.vertex [1, 2, 3]
    p point.to_v # => #<Vec:0x1f9bf50 @x=1.000000, @y=2.000000, @z=3.000000>
----

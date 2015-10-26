[[ShapeType|module-ShapeType]] モジュールは、[[Shape|class-Shape]] オブジェクトの内部タイプを表す定数値を格納しているモジュールです。 Open CASCADE の [TopAbs_ShapeEnum](http://dev.opencascade.org/doc/refman/html/_top_abs___shape_enum_8hxx.html) 列挙子に対応しています。

![](http://siren.xyz/res/shapetype.png)

|番号|定数値|名称|
|----|----|----|
|0|COMPOUND|コンパウンド|
|1|COMPSOLID|コンポジット・ソリッド|
|2|SOLID|ソリッド|
|3|SHELL|シェル|
|4|FACE|フェイス|
|5|WIRE|ワイヤー|
|6|EDGE|エッジ|
|7|VERTEX|バーテックス|
|8|SHAPE|シェイプ|

## モジュール関数

* `to_s(typeno) -> String`
  - `typeno` で指定された番号に対応するシェイプタイプ名を文字列として返します。いずれのものにもマッチしない番号だった場合、文字列 `UNKNOWN` を返します。

* `to_i(typename) -> Integer`
  - `typename` で指定された文字列に対応するシェイプタイプ番号を整数値で返します。いずれのものにもマッチしない文字列だった場合、例外が発生します。

## 定数

* `COMPOUND -> Integer`
  - 全てのシェイプを内包できるタイプです。コンパウンドモデルはそれ自身で形状を表すものではなく、例えるならばファイルシステムでいう「フォルダ」に相当します。

* `COMPSOLID -> Integer`
  - 現在のところ使用しません。

* `SOLID -> Integer`
  - 閉じたシェルからなる中身が詰まったシェイプです。シェルによってシェイプの内側と外側が明確に分けられているため、容積計算ができます。

* `SHELL -> Integer`
  - 1つ以上の境界を持つフェイスが切れ目なく一つにまとまったシェイプです。

* `FACE -> Integer`
  - 閉じたワイヤーを境界に持つ有限曲面と境界を持たない無限曲面の表すタイプです。平面も含まれています。

* `WIRE -> Integer`
  - 1つ以上の無限曲線ではないエッジが切れ目なく一つにまとまった曲線です。

* `EDGE -> Integer`
  - 曲線タイプです。直線も含まれています。より具体的に述べると、1つの曲線式から成る曲線の単位です。

* `VERTEX -> Integer`
  - 点タイプです。

* `SHAPE -> Integer`
  - 0から7番までのいずれかのタイプを示すための概念的なタイプです。明示的にシェイプを作ったら、0から7番のいずれかになり、このタイプになることはありません。
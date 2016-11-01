## 要約

Siren::Compound とは、すべての Siren::Shape を内包可能なオブジェクトです。[[Siren::Shape クラス|class-Shape]]の派生クラスです。Siren::Shape オブジェクトのグループとして用いることができます。

## 特異メソッド

    new(shape, ...) -> Compound
    new([shape, ...], ...) -> Compound

Siren::Shape 型のオブジェクトを内包する Siren::Compound オブジェクトを生成します。

例)

    include Siren
    c1 = Compound.new box
    c2 = Compound.new box, box
    c3 = Compound.new [box]
    c4 = Compound.new [box, box]
    c5 = Compound.new [box, box], box
    c6 = Compound.new [box, box], [box, box]

引数に配列を与えた場合、 `Compound.new` 内部で `Array#flatten` されてから要素が追加されます。そのため、ネストした配列を与えてもすべての要素が Compound オブジェクトに格納されます。

## インスタンスメソッド

    push(shape) -> Compound
    <<(shape) -> Compound

Siren::Compound オブジェクトに Siren::Shape オブジェクトを追加します。

----

    delete(shape) -> Compound

Siren::Compound オブジェクトに内包される Siren::Shape オブジェクトを削除します。

例)

    include Siren
    mybox = box
    mycomp = Compound.new mybox
    p mycomp.subshapes.size # => 1
    mycomp.delete mybox
    p mycomp.subshapes.size # => 0

## 補足

### Compound が内包する Shape を取得する

目的に応じ、次のメソッドを利用します。

* [[Siren|module-Siren]]::[[Shape|class-Shape]].subshapes
* [[Siren|module-Siren]]::[[Shape|class-Shape]].explore
* [[Siren|module-Siren]]::[[Shape|class-Shape]].compounds
* [[Siren|module-Siren]]::[[Shape|class-Shape]].compsolids
* [[Siren|module-Siren]]::[[Shape|class-Shape]].solids
* [[Siren|module-Siren]]::[[Shape|class-Shape]].shells
* [[Siren|module-Siren]]::[[Shape|class-Shape]].faces
* [[Siren|module-Siren]]::[[Shape|class-Shape]].wires
* [[Siren|module-Siren]]::[[Shape|class-Shape]].edges
* [[Siren|module-Siren]]::[[Shape|class-Shape]].vertices 
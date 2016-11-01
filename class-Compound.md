## 要約

Siren::Compound とは、すべての Siren::Shape を内包可能なオブジェクトです。[[Siren::Shape クラス|class-Shape]]の派生クラスです。Siren::Shape オブジェクトのグループとして用いることができます。 Compound オブジェクトが内包する要素は、Siren::Shape#subshapes や Siren::Shape#faces といったメソッドで取得することができます。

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

また、引数を与えない場合、空の(要素を持たない) Compound オブジェクトが生成されます。

## インスタンスメソッド

    push(shape) -> Compound
    <<(shape) -> Compound

Siren::Compound オブジェクトに Siren::Shape オブジェクトを追加します。 Siren::Compound#new と同様に、Siren::Shape オブジェクトを要素に持つ配列を与えることもできます。

例)

    include Siren
    mycomp = Compound.new
    p mycomp.empty? # => true
    mycomp.push box
    p mycomp.subshapes.size # => 1
    mycomp << [box, box, box]
    p mycomp.subshapes.size # => 4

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

----

    empty? -> true|false

内包する subshapes がない場合、真を返します。 `subshapes.size == 0` と同じです。


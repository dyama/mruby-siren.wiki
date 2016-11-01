## 要約

Siren::Compound とは、すべての Siren::Shape を内包可能なオブジェクトです。[[Siren::Shape クラス|class-Shape]]の派生クラスです。Siren::Shape オブジェクトのグループとして用いることができます。

## 特異メソッド

    new(shape, ...) -> Compound
    new([shape, ...], ...) -> Compound

## インスタンスメソッド

    push(shape) -> Compound
    <<(shape) -> Compound

    delete(shape) -> Compound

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
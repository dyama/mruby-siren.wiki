## 要約

[[Siren|module-Siren]]::[[Shape|class-Shape]] 型のオブジェクトのうち、[[Siren|module-Siren]]::[[Shape|class-Shape]].shapetype が [[Siren|module-Siren]]::[[Shape|class-Shape]]::WIRE のものは、次の特異メソッドを持ちます。WIRE とは、1つ以上の EDGE 群が連結している状態を表すオブジェクトです。WIRE に含まれる EDGE は、ばらばらに離れたり、枝分かれした状態では存在しません。必ず1本のつながりとなった状態になります。


## 特異メソッド

* `ordered_edges -> Array`
  - Wire に含まれる Edge のリストを接続している順番で返します。 `Shape#explore` メソッドでも Wire に内包する Edge を取得することができますが、こちらは接続順序を無視した並び順で Edge を返します。
## 要約

[[Siren|module-Siren]]::[[Trans|class-Trans]] クラスは、幾何形状のトランスフォーメーション(変形)のための行列(移動、回転、拡縮)情報を保持するためのクラスです。 Open CASCADE にける [gp_Trsf](http://dev.opencascade.org/doc/refman/html/classgp___trsf.html) クラスに対応しています。

### 行列

初期状態の行列の要素は以下のとおりです。

|   | X | Y | Z | 値 |
|---|---|---|---|----|
| X |1.0|0.0|0.0| X 軸の方向 |
| Y |0.0|1.0|0.0| Y 軸の方向 |
| Z |0.0|0.0|1.0| Z 軸の方向 |
| T |0.0|0.0|0.0| 移動量 |

## 特異メソッド

* `new -> Trans`
  - 初期状態の Trans オブジェクトを作成します。

## インスタンスメソッド

* `inspect -> String`, `to_s -> String`
  - Trans オブジェクトが格納している行列を人間の目で読める文字列として返します。

* `invert -> Trans`, `reverse -> Trans`
  - 逆行列を返します。

* `invert! -> self`, `reverse! -> self`
  - 逆行列に変換します。破壊的メソッドです。

* `matrix -> Array`, `to_a -> Array`, `to_ary -> Array`
  - 行列を Array オブジェクトとして返します。

* `matrix = Array -> nil`
  - Array オブジェクトで行列を設定します。

* `mirror!(op, norm=nil, vx=nil) -> nil`
  - 鏡面移動します。 norm, vx の両方を省略すると、点対象の鏡面移動を行います。 vx のみを省略すると線対象、すべて指定すると面対象となります。

* `multiply(other) -> Trans`
  - この Trans オブジェクトと other をかけ合わせた Trans オブジェクトを返します。

* `multiply!(other) -> self`
  - この Trans オブジェクトと other をかけ合わせて設定します。破壊的メソッドです。

* `negative? -> nil`
  - 

* `power(n) -> Trans`
  - この Trans オブジェクトを n 回べき乗した Trans オブジェクトを返します。

* `power!(n) -> self`
  - この Trans オブジェクトを n 回べき乗します。破壊的メソッドです。

* `rotate!(op, dir, angle) -> self`
  - 軸を指定して angle 分回転します。破壊的メソッドです。

* `rotatef -> [[x, y, z], angle]`
  - 

* `rotatef = [[x, y, z], angle] -> nil`
  - 

* `scale!(f) -> self`
  - この Trans オブジェクトを係数 f (拡大率)を用い拡縮します。破壊的メソッドです。

* `scalef -> float`
  - 拡縮係数(拡大率)を取得します。

* `scalef = float -> nil`
  - 拡縮係数(拡大率)を設定します。

* `tranform!(from_pos, from_norm, from_vx, to_pos, to_norm, to_vx) -> self`
* `tranform!(to_pos, to_norm, to_vx) -> self`
  - pos(位置), norm(方向), vx(X軸方向)をそれぞれ指定して、from から to に座標変換を行います。
  - from を省略した場合、from_pos = [0, 0, 0], from_norm = [0, 0, 1], from_vx = [1, 0, 0] が用いられます。

* `translate!(vec) -> self`
  - この Trans オブジェクトをベクトル vec で平行移動します。破壊的メソッドです。

* `translatef -> [x, y, z]`
  - 移動量を取得します。

* `translatef = [x, y, z] -> nil`
  - 移動量を設定します。

## サンプルスクリプト集

### フラクタル ツリー

枝を生成するメソッド `tree()` を再帰的に呼び出し、フラクタルツリーを生成するスクリプトです。

siren スクリプト: https://github.com/dyama/mruby-siren/blob/master/examples/tree.rb

![](http://siren.xyz/res/tree.png)

### IGES 曲線を DXF ポリラインに変換

IGES に含まれる曲線を抽出し、DXF のポリラインとして変換・出力するスクリプトです。

siren スクリプト: https://github.com/dyama/mruby-siren/blob/master/examples/iges-curve2dxf-polyline.rb

![](http://siren.xyz/res/iges2dxf.png)

### 最小二乗法による二次元直線の算出

複数の座標値を入力し、最小二乗法を用いて二次元直線の式 `y = a * x + b` の算出を行うスクリプトです。

siren スクリプト: https://github.com/dyama/mruby-siren/blob/master/examples/least-squares-method-2d.rb

![](http://siren.xyz/res/least-square.png)

### 商船の船型曲面の生成

主要寸法を基に、商船(バルクキャリアー)の船型曲面を生成するスクリプトです。

siren スクリプト: https://github.com/dyama/mruby-siren/blob/master/examples/make-hull.rb

![](http://siren.xyz/res/hullsurf.png)

### 交線の発生

トーラス(ドーナツ状の物体)と斜めに傾いた無限平面との交線を発生させ、その線を用いて断面を張っています。

siren スクリプト: https://github.com/dyama/mruby-siren/blob/master/examples/intersect-line.rb

![](http://siren.xyz/res/intersect-line.png)
## 要約

Siren::Solid (ソリッド・立体物)とは、内側と外側の境界を持ち体積を持つ形状です。また、ソリッドモデルの一つに含まれるプリミティブとは、点・線・面といった低水準の形状を組み合わせたもので、箱・球・円柱など、形状に名前が付いているものを指します。

## 特異メソッド

### ソリッドを生成する

    new(shell) -> solid

Siren::Shell オブジェクトより、Siren::Solid オブジェクトを生成します。

----
### ボックスを生成する

    box(size=[1, 1, 1], pos=[0, 0, 0]) -> Shape
    box2p(p1=[0, 0, 0], p2=[1, 1, 1]) -> Shape
    boxax(size, pos, dir) -> Shape

直方体の Siren::[[Solid|class-Solid]] オブジェクトを生成します。`box` は直方体の大きさ `size` と位置 `pos` を指定して生成します。`box2p` は指定した2つの点 `p1`, `p2` が対角線となるような直方体を生成します。

#### 例)
    box1 = Siren::Solid.box [10, 10, 10]
    box2 = Siren::Solid.box2p [0, 0, 0], [10, 0, 0]

なお、同名のメソッドが `Siren` モジュールにも別名として定義されているため、クラス名を省略して呼び出すこともできます。

----
### スフィアを生成する

    sphere(radius=1, pos=[0, 0, 0]) -> Shape

半径 `radius` と位置 `pos` を指定して、球状の Siren::[[Solid|class-Solid]] オブジェクトを生成します。

#### 例)
    earth = Siren::Solid.sphere 10

なお、同名のメソッドが `Siren` モジュールにも別名として定義されているため、クラス名を省略して呼び出すこともできます。

----
### シリンダーを生成する

    cylinder(op, dir, radius, height, angle) -> Shape

原点 `op`、方向 `dir`、半径 `radius`、高さ `height`、角度(ラジアン値) `angle` を指定して円柱の Siren::[[Solid|class-Solid]] オブジェクトを生成します。

#### 例)
    mycylinder = Siren::Solid.cylinder [0, 0, 0], [0, 0, 1], 10, 10, Math::PI * 2

なお、同名のメソッドが `Siren` モジュールにも別名として定義されているため、クラス名を省略して呼び出すこともできます。

----
### コーンを生成する

    cone(op, dir, radius1, radius2, height, angle) -> Shape

円錐状の Siren::[[Solid|class-Solid]] オブジェクトを生成します。
- radius1 … 底辺の半径
- radius2 … 上辺の半径

#### 例)
    mycone= Siren::Solid.cone [0, 0, 0], [0, 0, 1], 5, 3, 10, Math::PI * 2

なお、同名のメソッドが `Siren` モジュールにも別名として定義されているため、クラス名を省略して呼び出すこともできます。

----
### トーラスを生成する

    torus(op, dir, radius1, radius2, angle) -> Shape

ドーナツ状の Siren::[[Solid|class-Solid]] オブジェクトを生成します。
- radius1 … 全体の半径
- radius2 … チューブの半径

#### 例)
    mytorus= Siren::Solid.torus [0, 0, 0], [0, 0, 1], 10, 2.5, Math::PI * 2

なお、同名のメソッドが `Siren` モジュールにも別名として定義されているため、クラス名を省略して呼び出すこともできます。

----
### ハーフスペースを生成する

    halfspace(surf, [x, y, z]) -> Shape

ハーフスペース(半空間)と呼ばれる、surf (Siren::FaceまたはSiren::Shell) を境界に持つ特殊な領域の Siren::[[Solid|class-Solid]] オブジェクトを生成します。 第2引数で指定した座標側がソリッドの内側になります。指定した側のソリッドの大きさは無限大になります。指定した surf によって、世界が二分されるイメージです。このメソッドを使って作成したソリッドモデルは、主にブーリアン演算時に cut する際に用います。

#### 例)
    include Siren
    hs = Solid.halfspace(Face.infplane(Vec.o, Vec.x), Vec.x)
      # => #<Siren::Solid:0x0000000>

なお、同名のメソッドが `Siren` モジュールにも別名として定義されているため、クラス名を省略して呼び出すこともできます。

----
### プリズムを生成する

    prism -> Shape

多面体の Siren::[[Solid|class-Solid]] オブジェクトを生成します。未実装です。呼び出すと例外を吐きます。

----
###

    revol -> Shape

未実装です。呼び出すと例外を吐きます。

----
### リボルを生成する

    revolution -> Shape

回転体の Siren::[[Solid|class-Solid]] オブジェクトを生成します。未実装です。呼び出すと例外を吐きます。

----
### ウェッジを生成する

    wedge -> Shape

ウェッジ(斧の刃のような形状)の Siren::[[Solid|class-Solid]] オブジェクトを生成します。未実装です。呼び出すと例外を吐きます。

![](http://dev.opencascade.org/doc/overview/html/modeling_algos_image027.png)

## インスタンスメソッド

----
### ソリッドの体積を返す

    volume -> Float

Siren::Solid オブジェクトの体積を計算して返します。

#### 例)
    Siren::Solid.box([1, 2, 3]).new.volume #=> 6

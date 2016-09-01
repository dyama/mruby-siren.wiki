[[Siren|module-Siren]] モジュールには、次のファイル入出力メソッドがあります。

## Shape をファイルに書き出す

----
### BRep ファイルに保存する

`save_brep(shape, path) -> nil`

指定した shape を文字列 path で指定した Open CASCADE BRep ファイルに出力します。 失敗時には例外が発生します。

#### 例)
    mybox = Siren.box [10, 10, 10]
    Siren.save_brep mybox, "mybox.brep"
----
### IGES ファイルに保存する

`save_iges(shape, path) -> nil`

指定した shape を文字列 path で指定した IGES ファイルに出力します。 失敗時には例外が発生します。

#### 例)
    mybox = Siren.box [10, 10, 10]
    Siren.save_iges mybox, "mybox.iges"
----
### ファイルに保存する

`save_model(shape, path) -> nil`

指定した shape を文字列 path で指定したファイルに出力します。ファイル形式は指定したファイルパスに含まれる拡張子により、次のように自動的に決定されます。失敗時には例外が発生します。

|拡張子|ファイル形式|
|-----|-----------|
|.brep または .brp|Open CASCADE BRep|
|.iges または .igs|IGES|
|.step または .stp|STEP|
|.stl|STL|

なお、拡張子は大文字・小文字を問いません。

#### 例)
    mybox = Siren.box [10, 10, 10]
    Siren.save_model mybox, "mybox.brep" # BRep ファイルとして保存
    Siren.save_model mybox, "mybox.iges" # IGES ファイルとして保存
    Siren.save_model mybox, "mybox.step" # STEP ファイルとして保存
    Siren.save_model mybox, "mybox.stl"  # STL ファイルとして保存
----
### STEP ファイルに保存する

`save_step(shape, path) -> nil`

指定した shape を文字列 path で指定した STEP ファイルに出力します。 失敗時には例外が発生します。

#### 例)
    mybox = Siren.box [10, 10, 10]
    Siren.save_step mybox, "mybox.step"
----
### STL ファイルに保存する

`save_stl(shape, path) -> nil`

指定した shape を文字列 path で指定した Standard Template Library (STL) ファイルに出力します。 失敗時には例外が発生します。

#### 例)
    mybox = Siren.box [10, 10, 10]
    Siren.save_stl mybox, "mybox.stl"
----
## ファイルから Shape を読み込む

----
### BRep ファイルを読み込む

`load_brep(path) -> Shape`

指定した文字列 path の Open CASCADE BRep ファイルを読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。失敗時には例外が発生します。

#### 例)
    myshape = Siren.load_brep "myshape.brep"
----
### IGES ファイルを読み込む

`load_iges(path) -> Shape`

指定した文字列 path の IGES ファイルを読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。失敗時には例外が発生します。

#### 例)
    myshape = Siren.load_iges "myshape.iges"
----
### ファイルを読み込む

`load_model(path) -> Shape`

指定した文字列 path のファイルを読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。ファイル形式は指定したファイルパスに含まれる拡張子により、次のように自動的に決定されます。失敗時には例外が発生します。

|拡張子|ファイル形式|
|-----|-----------|
|.brep または .brp|Open CASCADE BRep|
|.iges または .igs|IGES|
|.step または .stp|STEP|
|.stl|STL|

なお、拡張子は大文字・小文字を問いません。

#### 例)
    myshape = Siren.load_model "myshape.brep" # BRep ファイルを読み込む
    myshape = Siren.load_model "myshape.iges" # IGES ファイルを読み込む
    myshape = Siren.load_model "myshape.step" # STEP ファイルを読み込む
    myshape = Siren.load_model "myshape.stl"  # STL ファイルを読み込む
----
### STEP ファイルを読み込む

`load_step(path) -> Shape`

指定した文字列 path の STEP ファイルを読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。失敗時には例外が発生します。

#### 例)
    myshape = Siren.load_step "myshape.step"
----
### STL ファイルを読み込む

`load_stl(path) -> Shape`

指定した文字列 path の STL ファイルを読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。失敗時には例外が発生します。

#### 例)
    myshape = Siren.load_stl "myshape.stl"
----
## その他

#### `dump(shape) -> nil`
指定した shape を文字列として標準出力にダンプします。
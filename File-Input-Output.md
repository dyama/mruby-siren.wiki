[[Siren|module-Siren]] モジュールには、次のファイル入出力メソッドがあります。

## ファイルに Shape を書き出す

----
### Open CASCADE BRep ファイルに保存する

`save_brep(shape, path) -> nil`

指定した shape を文字列 path で指定した Open CASCADE BRep ファイルに出力します。 失敗時には例外を発生させます。

例)

    mybox = Siren.box [10, 10, 10]
    Siren.save_brep mybox, "mybox.brep"
----
### IGES ファイルに保存する

`save_iges(shape, path) -> nil`

指定した shape を文字列 path で指定した IGES ファイルに出力します。 失敗時には例外を発生させます。

例)

    mybox = Siren.box [10, 10, 10]
    Siren.save_iges mybox, "mybox.brep"
----
#### `save_model(shape, path) -> nil`

#### `save_step(shape, path) -> nil`

#### `save_stl(shape, path) -> nil`

## ファイルから Shape を読み込む

#### `load_brep(path) -> Shape`
指定した文字列 path の Open CASCADE BRep ファイルを読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。

#### `load_iges(path) -> Shape`

#### `load_model(path) -> Shape`

#### `load_step(path) -> Shape`

#### `load_stl(path) -> Shape`

## その他

#### `dump(shape) -> nil`
指定した shape を文字列として標準出力にダンプします。
[[Siren|module-Siren]] モジュールには、次のファイル入出力メソッドがあります。

## Open CASCADE BRep ファイル

#### `save_brep(shape, path) -> nil`
指定した shape を文字列 path で指定した Open CASCADE BRep ファイルに出力します。 失敗時には例外を吐きます。

#### `load_brep(path) -> Shape`
指定した文字列 path の Open CASCADE BRep ファイルを読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。

#### `dump(shape) -> nil`
指定した shape を文字列として標準出力にダンプします。

## IGES ファイル

* `save_iges(shape, path) -> nil`

* `load_iges(path) -> Shape`

## STEP ファイル

* `save_step(shape, path) -> nil`

* `load_step(path) -> Shape`

## STL ファイル

* `save_stl(shape, path) -> nil`

* `load_stl(path) -> Shape`

## 拡張子による自動判別

* `save_model(shape, path) -> nil`

* `load_model(path) -> Shape`

## 要約

IGES モジュールは、IGES ファイルを読み書きするためのモジュール関数を提供します。Open CASCADE の TKIGES ツールキットに相当します。

## モジュール関数

* `save(shape, path) -> nil`
  - 指定した shape を IGES ファイルに出力します。 失敗時には例外を吐きます。

* `load(path, one_shape=false) -> [Shape, ...] | Shape`
  - 指定した path に含まれる形状を読み込み、 [[Shape|class-Shape]] オブジェクトのリストとして返します。第2引数を真にすると、一つのオブジェクトとして返します。
## 要約

STL モジュールは、STL ファイルを読み書きするためのモジュール関数を提供します。

## モジュール関数

* `save(shape, path, ascii=true) -> nil`
  - 指定した shape をファイルに出力します。 ascii を偽にすると、バイナリ形式の STL ファイルとして出力します。

* `load(path) -> Shape`
  - 指定した path に含まれる形状を読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。
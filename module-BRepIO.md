## 要約

BRepIO モジュールは、Open CASCADE BRep ファイルを読み書きするためのモジュール関数を提供します。 siren で取り扱うトポロジー、ジオメトリーを含めたすべての情報を格納することができる形式です。

このモジュールに含まれるメソッドは、[[Siren モジュール|module-Siren]] からも呼び出すことができます。

## モジュール関数

* `save(shape, path) -> nil`
  - 指定した shape を BRep ファイルに出力します。 失敗時には例外を吐きます。

* `load(path) -> Shape`
  - 指定した path に含まれる形状を読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。

* `dump(shape) -> nil`
  - 指定した shape を文字列として標準出力にダンプします。
## 要約

STEP モジュールは、 STEP ファイルを読み書きするためのモジュール関数を提供します。Open CASCADE の TKSTEP ツールキットに相当します。

このモジュールに含まれるメソッドは、[[Siren モジュール|module-Siren]] にも別名があります。

## モジュール関数

* `save(shape, path) -> nil`, `write(shape, path) -> nil`
  - 指定した shape をファイルに出力します。
  - 例:
```
    box = Prim.box [10, 10, 10]
    STEP.save box, "/tmp/box.step"
      => nil
```

* `load(path) -> Shape`, `read(path) -> Shape`
  - 指定した path に含まれる形状を読み込み、 [[Shape|class-Shape]] オブジェクトとして返します。(*未実装)
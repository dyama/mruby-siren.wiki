## 要約

Heal モジュールは、幾何形状の修復や最適化処理を行うモジュール関数を提供するためのモジュールです。

このモジュールに含まれるメソッドは、[[Siren モジュール|module-Siren]] からも呼び出すことができます。

## モジュール関数

* `outerwire(face[, tolerance=1.0e-1]) -> Shape`
  - 与えられた face の外周線を取得し、[[Shape|class-Shape]] 型のワイヤーまたはコンパウンドとして返します。 face に含まれているものの、外周線として使われていない曲線は、このメソッドにより取り除かれます。
  - 与えられた face が ShapeType::FACE だった場合、第2引数のトレランスは用いられません。 face が ShapeType::SHELL や SOLID, COMPOUND のような複合曲面だった場合にのみ、トレランスの値が作用します。

* `fix(shape) -> Shape`
  - 与えられた shape の幾何形状を修復して返します。
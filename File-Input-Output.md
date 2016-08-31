[[Siren|module-Siren]] モジュールには、次のファイル入出力メソッドがあります。

## Open CASCADE BRep ファイル

* `save_brep(shape, path) -> nil`

* `load_brep(path) -> Shape`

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

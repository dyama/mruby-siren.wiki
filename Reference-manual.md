## siren リファレンス マニュアル

ここでは、 siren が提供するクラスとモジュールについての説明を行います。

## 要約

* このリファレンスマニュアルに記載されている内容は、現在のところ、最新版の siren をターゲットにしています。リリース版の siren とは文法が違う場合があります。
* Ruby の挙動と実装は、mruby によって提供されています。現在の mruby は、Ruby 1.9 の記法をサポートしています。Ruby の記法に関する情報は、[Ruby リファレンスマニュアル](http://docs.ruby-lang.org/ja/1.9.3/doc/index.html)を参照してください。

## 目次

### モジュール

* [[Siren モジュール|module-Siren]]
  * [[シェイプ生成メソッド]]
  * [[プリミティブ生成メソッド]]
  * [[ファイル入出力メソッド]]
  * [[オフセットシェイプ生成メソッド]]

### クラス

* [[Siren::BndBox クラス|class-BndBox]]
* [[Siren::Curve クラス|class-Curve]]
  * [[Siren::Line クラス|class-Line]]
  * [[Siren::Circle クラス|class-Circle]]
  * [[Siren::Ellipse クラス|class-Ellipse]]
  * [[Siren::Hyperbola クラス|class-Hyperbola]]
  * [[Siren::Parabola クラス|class-Parabola]]
  * [[Siren::BezierCurve クラス|class-BezierCurve]]
  * [[Siren::BSplineCurve クラス|class-BSplineCurve]]
  * [[Siren::OffsetCurve クラス|class-OffsetCurve]]
* [[Siren::Shape クラス|class-Shape]]
  * [[VERETEX 特異メソッド|singleton-methods-Vertex]]
  * [[EDGE 特異メソッド|singleton-methods-Edge]]
  * [[WIRE 特異メソッド|singleton-methods-Wire]]
  * [[FACE 特異メソッド|singleton-methods-Face]]
  * [[SHELL 特異メソッド|singleton-methods-Shell]]
  * [[SOLID 特異メソッド|singleton-methods-Solid]]
  * [[COMPOUND 特異メソッド|singleton-methods-Compound]]
* [[Siren::Surface クラス|class-Surface]]
  * [[Siren::Plane クラス|class-Plane]]
  * [[Siren::Cylinder クラス|class-Cylinder]]
  * [[Siren::Cone クラス|class-Cone]]
  * [[Siren::Sphere クラス|class-Sphere]]
  * [[Siren::Torus クラス|class-Torus]]
  * [[Siren::BezierSurface クラス|class-BezierSurface]]
  * [[Siren::BSplineSurface クラス|class-BSplineSurface]]
  * [[Siren::Revolution クラス|class-Revolution]]
  * [[Siren::Extrusion クラス|class-Extrusion]]
  * [[Siren::OffsetSurface クラス|class-OffsetSurface]]
* [[Siren::Trans クラス|class-Trans]]
* [[Siren::Vec クラス|class-Vec]]

### API クラス

* [[Siren::Filler クラス|class-Filler]]

### Ruby 提供クラスの拡張

* [[Array クラス拡張|class-Array]]
* [[Float クラス拡張|class-Float]]
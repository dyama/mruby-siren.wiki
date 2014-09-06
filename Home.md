* Class
  * BndBox
    * min -> Vec
    * max -> Vec
  * Exp
    * new(Shape, ShapeType) -> Exp
    * clear -> nil
    * current -> Shape
    * depth -> Integer
    * init(Shape, ShapeType) -> nil
    * next -> nil
    * more -> bool
    * to_a -> Array
    * reinit -> nil
  * Shape
    * bndbox -> BndBox
    * location -> (Vec)
    * null? -> bool
    * mirror!(op, norm) -> nil
    * move!(Trans) -> nil
    * to_s -> String
    * translate!(Vec) -> nil
    * rotate!(op, norm, angle) -> nil
    * scale!(op, factor) -> nil
    * shapetype -> Integer(to be ShapeType)
  * Trans
    * new -> Trans
    * multiply(Trans) -> nil
    * multiplied(Trans) -> Trans
    * scalef -> Float
    * set_mirror(op, norm) -> nil
    * set_rotation(op, norm, angle) -> nil
    * set_scale(op, factor) -> nil
    * set_scalef -> Float
    * set_transformation1(op, zv, xv) -> nil
    * set_transformation2(op1, zv1, xv1, op2, zv2, xv2) -> nil
    * set_translation(vector) -> nil
  * Vec
    * new(x, y, z) -> Vec
    * to_a -> Array
    * to_s -> String
    * to_xyz -> Array
    * x -> Float
    * y -> Float
    * z -> Float

* Module
  * Algo
  * Base
  * Bool
  * BRepIO
  * Build
  * Feat
  * Geom
  * GProp
  * Heal
  * IGES
  * Offset
  * Prim
  * Proj

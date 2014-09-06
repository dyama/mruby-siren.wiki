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
    * to_a -> Array[Shape]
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
    * to_xyz -> Array[x, y, z]
    * x -> Float
    * y -> Float
    * z -> Float

* Module
  * Algo
    * section(shape1, shape2) -> Shape
  * Base
    * edge2pts(edge, deflect) -> Array[Vec]
  * Bool
    * common(shape1, shape2) -> Shape
    * cut(shape1, shape2) -> Shape
    * fuse(shape1, shape2) -> Shape
  * BRepIO
    * load(path) -> Shape
    * save(shape, path) -> nil
  * Build
  * Feat
    * splitEF(edge, face) -> Shape
  * Geom
  * GProp
    * area(shape) -> Float
    * cog(shape) -> Vec
    * volume(shape) -> Float
  * Heal
    * outerwire(shape) -> Shape
  * IGES
    * load(path, one_shape = false) -> Shape | Array[Shape]
    * save(Array[shape], path) -> nil
  * Offset
    * loft(Array[wire], smooth = true, is_solod = false, is_ruled = true) -> Shape
    * offset(shape, distance, tolerance = 1.0) -> Shape
    * sweep_path(shape, edge/wire) -> Shape
    * sweep_vec(shape, vec) -> Shape
  * Prim
  * Proj
    * wire(wire, face, vec) -> Shape
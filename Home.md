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
    * hashcode(upper) -> Integer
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
    * compound(Array[shape]) -> Shape
    * copy(shape) -> Shape
    * curve(Array[point], Array[Vec]) -> Shape
    * line(sp, tp) -> Shape
    * plane(pos, norm, vdir, umin, umax, vmin, vmax) -> Shape
    * polygon(Array[point]) -> Shape
    * polyline(Array[point]) -> Shape
    * sewing(Array[face], tolerance = nil) -> Shape
    * solid(shell) -> Shape
    * vertex(x, y, z) -> Shape
  * Feat
    * splitEF(edge, face) -> Shape
  * Geom
    * bs2bzsurf(shape) -> Shape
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
    * box(size, pos = Vec[0, 0, 0]) -> Shape
    * cone(pos, norm, r1, r2, height, angle) -> Shape
    * cylinder(pos, norm, r, height, angle) -> Shape
    * sphere(r, pos = Vec[0, 0, 0]) -> Shape
    * torus(pos, norm, r1, r2, angle) -> Shape
    * _halfspace_
    * _oneaxis_
    * _prism_
    * _revol_
    * _revolution_
    * _sweep_
    * _wedge_
  * Proj
    * wire(wire, face, vec) -> Shape
* Class
  * BndBox - _Bnd_Box_
    * min -> Vec
    * max -> Vec
  * Exp - _TopExp_Explorer_
    * new(Shape, ShapeType) -> Exp
    * clear -> nil
    * current -> Shape
    * depth -> Integer
    * init(Shape, ShapeType) -> nil
    * next -> nil
    * more -> bool
    * to_a -> Array[Shape]
    * reinit -> nil
  * Shape - _TopoDS_Shape_
    * bndbox -> BndBox
    * equal?(shape) -> bool
    * explore(ShapeType){ |shape, depth| ... } -> self
    * hashcode(upper) -> Integer
    * location -> (Vec)
    * null? -> bool
    * mirror(op, norm) -> Shape
    * mirror!(op, norm) -> nil
    * move(Trans) -> Shape
    * move!(Trans) -> nil
    * to_s -> String
    * translate(Vec) -> Shape
    * translate!(Vec) -> nil
    * rotate(op, norm, angle) -> Shape
    * rotate!(op, norm, angle) -> nil
    * partner?(shape) -> bool
    * same?(shape) -> bool
    * scale(op, factor) -> Shape
    * scale!(op, factor) -> nil
    * shapetype -> Integer(to be ShapeType)
  * Trans - _gp_Trsf_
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
  * Vec - _gp_Vec_
    * new(x, y, z) -> Vec
    * to_a -> Array
    * to_s -> String
    * to_xyz -> Array[x, y, z]
    * x -> Float
    * y -> Float
    * z -> Float

* Module
  * Algo - _TKGeomAlgo_
    * section(shape1, shape2) -> Shape
  * Base - _TKGeomBase_
    * bs2bzsurf(shape) -> Shape
    * edge2pts(edge, deflect) -> Array[Vec]
  * Bool - _TKBool_
    * common(shape1, shape2) -> Shape
    * cut(shape1, shape2) -> Shape
    * fuse(shape1, shape2) -> Shape
  * BRepIO - _TKBRep_ - _BRepTools_
    * load(path) -> Shape
    * save(shape, path) -> nil
  * Build - _TKBRep_ - _BRep_ - _BRepBuilderAPI_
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
  * Feat - _TKFeat_
    * splitEF(edge, face) -> Shape
  * GProp - _TKG2d_ - _GProp_
    * area(shape) -> Float
    * cog(shape) -> Vec
    * volume(shape) -> Float
  * Heal - _TKShHealing_
    * outerwire(shape) -> Shape
  * IGES - _TKIGES_
    * load(path, one_shape = false) -> Shape | Array[Shape]
    * save(Array[shape], path) -> nil
  * Offset - _TKOffset_
    * loft(Array[wire], smooth = true, is_solod = false, is_ruled = true) -> Shape
    * offset(shape, distance, tolerance = 1.0) -> Shape
    * sweep_path(shape, edge/wire) -> Shape
    * sweep_vec(shape, vec) -> Shape
  * Prim - _TKPrim_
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
  * Proj - _TKBool_
    * wire(wire, face, vec) -> Shape
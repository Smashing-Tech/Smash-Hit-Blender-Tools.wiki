Creating the `.mesh` file that goes alongside a segment is a bit of a chore. Doing so completely accurately is much harder. Doing *that* quickly (that is, where you don't need to wait forever) in Python (the programming language used in Blender Tools) is even harder. As such, the mesh baker in Blender Tools is not yet 100% accurate and is sometimes quite buggy (especially because I do not make a lot of stages myself anymore and cannot fully bugtest). So, of course, this page documents known bugs and things that are purposefully implemented differently from Smash Hit.

## Purposefully different

  * **Per-vertex lighting**: Per-vertex lighting is noticeably different form Smash Hit. While Smash Hit uses raycasts along a unit hemisphere, which take a longer time to compute, Blender Tools uses collisions between boxes which is much faster to compute. While both are of similar precision, the Blender Tools baker is differs in results from the Smash Hit baker.
  * **Tile size**: The default implementation of tile size is not clear ([See issue #4](https://github.com/knot126/Smash-Hit-Blender-Tools/issues/4)) and can be used inconsistently in some cases, even in official Smash Hit segments. As such, we use an implementation that is consistent with how other properties work, but that may be inaccurate in some cases. In addition, tileSize with two non-integer arguments is supported since this was how MeshBake previously implemented the tileSize property.

## Bugs

  * **Tile rotations**: Tile rotations are sometimes not correct, though they are supported now.
  * **Clipping**: For the edges of boxes, the method used to calculate texture coordinates when a tile does not completely fit is different, stretching the tile to fit instead of clipping the end.
  * **Hidden-surface culling is broken**: Or rather is basically non-existent, so some segments will unexpectedly induce lag.
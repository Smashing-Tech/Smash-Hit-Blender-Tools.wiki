Creating the `.mesh` file that goes alongside a segment is a bit of a chore. Doing so completely accurately is much harder. Doing *that* quickly (that is, where you don't need to wait forever) in Python (the programming language used in Blender Tools) is even harder. As such, the mesh baker in Blender Tools is not yet 100% accurate and is sometimes quite buggy (especially because I do not make a lot of stages myself anymore and cannot fully bugtest). So, of course, this page documents known bugs and things that are purposefully implemented differently from Smash Hit.

## Purposefully different

  * **Per-vertex lighting**: Per-vertex lighting is noticeably different form Smash Hit. While Smash Hit uses raycasts along a unit hemisphere, which take a longer time to compute, Blender Tools uses collisions between boxes which is much faster to compute. While both are of similar precision, the Blender Tools baker is differs in results from the Smash Hit baker.
  * **Tile size**: The default implementation of tile size is not clear at all (See issue #4) and actually does not appear to ever be used consistently. Blender Tools does something more logical though it's not accurate to the baker at all. This is more of a bug, but it could remain a feature.

## Bugs

  * **Tile rotations**: Tile rotations are sometimes not correct, though they are supported now.
  * **Clipping**: For the edges of boxes, the method used to calculate texture coordinates when a tile does not completely fit is different, stretching the tile to fit instead of clipping the end.
  * **Culling is broken**: Because I can't Computer Graphics properly.
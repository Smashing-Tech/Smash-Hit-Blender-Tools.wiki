Once you have created a stage and saved it as a Blender file, you need to export it as a Smash Hit stage XML file.

## Opening the Export Dialogue

<img src="https://user-images.githubusercontent.com/73200930/167303155-dfcdf206-81f2-4583-946a-436bf9fb733a.png" alt="Screenshot from 2022-05-08 15-23-03" width="500"/>

Go to **File -> Export** and then chose either **Segment (.xml.mp3)** or **Compressed Segment (.xml.gz.mp3)**. Compressed segments will take less space in the APK, but they will be harder to edit by hand later.

## Tweaking Export Options

<img src="https://user-images.githubusercontent.com/73200930/167303244-69a19eff-e767-40b1-a429-bb60c22b12e9.png" alt="Screenshot from 2022-05-08 15-26-04" width="900"/>

There are many export options exposed through the export dialogue that you can tweak to your preference. The defaults try to produce a segment that looks as much like Smash Hit's exporter as possible, but this does not always work. Many of the options are only used in Mesh box baking mode.

  * **Segment strech**: This will attempt to stretch the segment length without also streching any of the smaller boxes. This is meant for supporting Smash Hit VR without putting in additional effort to redesign the stages to be comfortable there; however, it can be useful for making stages easier or harder in general, too.
  * **Box baking**: This controls how boxes will be made visible in the segment since Smash Hit does pre-computation of geometry that needs to be replicated or worked around.
    * **Mesh**: This will use *Blender Tools Mesh Bake* to create a `.mesh` file alongside the segment XML. As of Smash Hit Blender Tools 1.99.15, this looks almost like Smash Hit during normal gameplay, except for [missing vertex lighting](https://github.com/knot126/Smash-Hit-Blender-Tools/issues/5).
    * **Stone hack**: This will use a custom `stone` obstacle to create the visible boxes. The boxes will not be able to have tiles and only colour can be replicated. A stone obstacle must be present in the Smash Hit APK.<sup>[[Note 1]](#Notes)</sup>
    * **None**: Does not try to make boxes visible. This is useful when you just want to export the segment and .
  * **Template**: The full path to the `templates.xml.mp3` file in your Smash Hit APK, required to properly bake mesh files when the segment uses templates. If you aren't using templates with boxes or are using the stone hack, then this can be left blank. If you are using APK Editor Studio on Windows or Linux, this feild will automatically fill with the path to the `templates.xml.mp3` file in the Smash Hit APK that you currently have open in APK Editor Studio.
  * **Disable header comment**: Disables the header comment that shows the segment was created with the Blender Tools.
  * **Tile texture count**: The number of columns and rows for tiles in the `tiles.png.mtx.mp3` file. This can be used to add extra tiles to Smash Hit without removing any existing tiles.
  * **Tile texture cutoff**: The amount that each tile will be cropped on the left/right and top/bottom to avoid blending with other textures. This is kept for older segments and shouldn't be changed unless you know what you are doing.
  * **Disable lighting (deprecated)**: Disables all forms of lighting. This option will be removed in the 2.0 final release or sooner and was only meant for old segments that wanted to keep a consistent look.
  * **Bake unseen faces**: Bakes unseen triangles into the mesh file. This causes the mesh file to be larger, but is useful when making segments for display on the main menu where culling prevents some faces from being seen.
  * **Ignore tileSize parameter**: This will cause `tileSize` to be ignored and set to 1.0. This helps exporting segments from Checkpoint 2; [see issue #4 for more info](https://github.com/knot126/Smash-Hit-Blender-Tools/issues/4).
  * **Enable traced lighting (experimental)**: This will enable the beta implementation of per-vertex lighting which is probably not accurate. This is currently very slow due (2 min for starting door segment) to being similar to ray-tracing without any optimisations written in an already slow programming language, and the current method of replicating the algorithms used in Smash Hit exactly may be sacrificed in order to gain performance.
  * **Party mode (for debugging)**: Try it :o)

## Tips

  * Export options will not be saved when you close Blender. Try not to edit the options too much.

## Notes

  1. This setting is retained for segments that used older versions of Blender Tools (pre-1.99.x) which either did not have mesh baking (pre-0.107.x) or did not have accurate mesh baking.
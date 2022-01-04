**Boxes** (sometimes called ***stone***, especially on the Smash Hit Wiki) are one of the five types of entities in Smash Hit. Boxes can be used to create walls, floors, ceilings and other structures.

## Object Properties

### Template

This is the template that the box will use. See *[Templates](Templates)*.

### Visible

Visible controls weather the box will be seen in the mesh that is exported and allows overriding box templates for this specific box.

When this is ticked, the visible property on the box will be set to "1" and other options related to the box's tile (texture), tile size, colour and tile rotation will be available to control for this individual box. Any template options will be overridden.

When the box has a template set (that is, "template" is not blank), and visible is not ticked, then the visible property will be left out of the tag and it will be determined by the template. If the box does not have a template set and it does not have visible ticked, then a zero is written for the visible property.

### Tile

*See also: [Tiles on Smashing Tech](https://smashingtech.fandom.com/wiki/Tiles.png.mtx)*

The tile is the image that will be displayed on the stone. There are 64 available tiles to use by default, which can be seen in the article linked above. They vary from the more abstract tiles used in the game to wood used in the floor of the moregames menu - and there is also the back of a basketball hoop, if you want that.

The row and column of the tile index `t` can determined from the image by the following:

```
row = t % 8
column = t // 8
```

Where `%` is modulo (the remainder of division) and `//` is integer division.

### Tile size

The tile size is the side of the tiles. For example, a `1 * 1 * 1` cube with a tile size of `1 * 1` would have one tile per side.

### Colour

The colour controls the vertex colour; this will colourise the box and its tiles to look a certain colour.

### Tile rotation

Tile rotation never seems to be used much in the final game and it is not supported by any mesh bakers currently.

### Reflective

The reflective option affects weather or not the box will show reflections of some objects, which makes the box look shiny. An example of the reflections is best seen in Checkpoint 1, where there are many reflections.
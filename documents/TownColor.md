# TownColor.png function and mapping

This small 128 x 128 file controls or modulates all objects in Townscaper.

The texture mapping inside the game is quite special. If you look at the xy coordinates of the image, you see that the single pixels in that map encode the faces, lines and corner colors, and internally probably uses clever integer math for mapping:

|                  | x    | y    |
|------------------|------|------|
| Faces            | even | odd  |
| Corners          | odd  | even |
| Vertical lines   | odd  | odd  |
| Horizontal lines | even | even |

Note that x and y start counting at 0
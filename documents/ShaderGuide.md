# Shader Guide

Much of the info here is derived from a [great reddit post by **sticky-light**](https://www.reddit.com/r/Townscaper/comments/pf0dek/townscaper_texture_mapping/) - totally worth a read!!

## Blender Node based material
Please note that I am absolutely not an avid Blender user, so corrections and additions certainy are welcome. The current working state of the shaders is avaiable in the repo under code tab

### Picking the house color

[[/images/BlenderNodeMaterial.png]]

### Tile coloring
The TSStepper node simulates the kind of stepping behaviour of the original game, which samples odd coordinates for the faces and even coordinates for the grid lines. It's close, but far from perfect. The grid lines in the game seem to take the texture scaling into account, which the shader does not - especially in the house bases the shader has still far too width lines.
[[/images/TSStepperNode.png]]

### Roof colors
This implements the logic lined out [[here|RoofColor]], mixing a constant color with the complementary color of the house color.
[[/images/RoofColorNode.png]]


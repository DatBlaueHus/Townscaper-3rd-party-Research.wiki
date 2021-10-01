# TownPalette.png function and mapping

## Function
The TownPalette.png provides the colors for the houses in the game, and if you have shaders which mimic the game shader also in shaders which can be applied to Townscaper's export

## How does it work?

This chapter requires some basic understanding of [UV mapping](https://en.wikipedia.org/wiki/UV_mapping). Shortly said, UV mapping is about mapping a plane onto a model. Usually, the coordinates here are in the range of 0..1, exceeding values are wrapped.

Now here yomes a central trick that is used to assign the house colors: The u coordinate here is in the range of 0..<16, and the integer part of it encodes the color channel!

So to pick the house color, you have to take floor(u), divide by 16 (which is the width of the palette file) to get the 

[[/images/ExamplePalette.png]]

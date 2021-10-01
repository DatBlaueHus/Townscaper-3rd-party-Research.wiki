# TownPalette.png function and mapping
Playing around with the TownPlette is incredible rewarding and fun. There is little you can do that changes your towns with so little effort and pretty much zero risk.

## Function
The TownPalette.png provides the colors for the houses in the game.

## Where to find it?

### Mac

On Mac, go into Finder, press **cmd+shift+G** and fill

**~/Library/Application Support/com.OskarStalberg.Townscaper/Textures**

into the GoTo dialog and press enter.

### Windows

One can directly paste the following in Windows File Explorer and hit Enter to open it:

**C:\Users\<username>\AppData\LocalLow\Oskar Stalberg\Townscaper\Textures**

## What does it contain
Basically is contains a very small PNG file of 16 x 2 pixels. The first line is completely transparent (from the mapping it looks like this would be applicable to the roofs, yet in the game this doesn't do anything.
The second line contains the house colors.
[[/images/ExamplePalette.png]]

## What can you do with it in the game?
Basically you can use any image editor, and paint into that file. As soon as you save and bring Townscaper back to front, your game is loaded using the new colors.

Note that new colors also affect the roof colors, finde more details [[here|RoofColor]]


## How does it work in exported files?

This chapter requires some basic understanding of [UV mapping](https://en.wikipedia.org/wiki/UV_mapping). Shortly said, UV mapping is about mapping a plane onto a model. Usually, the coordinates here are in the range of 0..1, exceeding values are wrapped.

Now here yomes a central trick that is used to assign the house colors: The u coordinate in the exports - and I suspect also inside the game – is in the range of 0..<16, and the integer part of it encodes the color channel!

Mathematically you take floor(u), divide by 16 (which is the width of the palette file) to get the u coordinate to sample the TownPalette.png for house colors.

So to pick the house color for the export, you have to use shaders that mimic the game shader. Of course, if you now what you are doing, you could use this to pick completely different shaders for each of the 16 house types.


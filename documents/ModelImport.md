# Model Import

If you export the model as OBJ, you have to be aware of a number of topics that you ned to address.

Some of them are import settings, some of them are bugs, and some are simply resulting out of the inner workings of Townscaper.

## Import settings

* Y is up
* Take care to Split by Group: If you do not separate groups named House, Windows, ..., then you need to adjust your import settings! You absolutely need this later!
* Depending on the program, you might have to mirror coordinates or flip faces

I.e. settings for Cinema 4D:

[[/images/Cinema4DImportDialog.png]]


## Careful, eventually your model is flipped!

Up is fine, but left/right seems to be wrong pretty often. So carefully check if your model is not flipped. At least in Blender there is no way to fix this in the import to the best of my limited knowledge, so you need to mirror the whole file in x or z!


## You are not ready yet

If everything worked right, your import should look like this:

[[/images/RawImport.png]]

That is of course a far cry from the display in the game, but that is to be expected. The windows stick to the outside – and have their normals flipped, and the texture on the houses look completely off. 

Well, the texture is the original game texture, which is a measily 128 x 128 px.

There is no way to simply export Townscaper's shader magic, so you have to do some [[Model Postprocessing|ModelPostprocessing]]
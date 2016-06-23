SmartTexture is your safe way to load BMP, JPG, TGA and PNG textures to GPU.
It is GPU feature set aware, so in case the image does not satisfy GPU requirements, it gets normalized to form which will be suitable for given hardware.

## How to start using it
Download the latest version of unit from [Releases](https://github.com/petrSchreiber/SmartTexture/releases/)

Since then, you should be able to reference it easily as:

    #include "smartTexture.tbasicu"

## Examples of usage
You need to perform just two actions - load the data, and send it to GPU.
This is achieved via two simple functions, called on SmartTexture variable.

    dim t as SmartTexture
    t.FromFile("C:\myImage.png")
    t.Make(1, %TBGL_TEX_MIPMAP)

_Make_ can take up to 3 parameters:
- textureIndex
- texture filtering (any supported by TBGL)
- anisotropy level

Once this is done, you can bind the texture and start using it!
##Where to get support
Please join us at the heart of ThinBASIC - at official forums. There is dedicated [discussion]
(http://www.thinbasic.com/community/showthread.php?12676-SmartTexture-unit-for-texture-loading)
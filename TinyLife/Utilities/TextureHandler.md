# [TextureHandler](./TextureHandler.md)

Namespace: [TinyLife]() > [Utilities]()

Assembly: Tiny Life.dll

## Summary
The texture handler stores data for the game's textures, including all of the game's internal textures and various utility methods.  It also stores the game's [RuntimeTexturePacker](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Data/RuntimeTexturePacker.md) which is used to pack all textures into a big texture for performance.

## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ApplyWallpaperMasks ( [`Texture2D`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.Texture2D), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32), [`Action`](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1)\<[`UniformTextureAtlas`](./TextureHandler.md)> ) | Applies the game's predefined wallpaper maskings (based on [WallMode](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/WallMode.md)) to the given wallpaper texture.  When adding custom [Wallpaper](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wallpaper.md) types, this method should be used.  Note that, as part of this method, the resulting texture is implicitly added onto the game's [RuntimeTexturePacker](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Data/RuntimeTexturePacker.md). | 



# [Wall](./Wall.md)

Namespace: [TinyLife]() > [World]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Wall.md), [IPricedObject](./IPricedObject.md)

## Summary
A wall is an element of a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map.md) that stops traversal and that has a [Wallpaper](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wallpaper.md) and optionally an [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) attached to it.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Wall ( [`Point`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Point)[] ) | Creates a new wall at the given position, with the implicitly given verticality | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Positions | The two positions that this wall is placed in.  The two positions refer to the tile coordinate of the tile on the front face of the wall, and the tile coordinate of the tile on the back face of the wall. | 
| Wallpapers | The two wallpapers attached to this [Wall](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md), on either one of its sides | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Opening | The [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) attached to this wall, or null if there is none.  Use [Opening)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall/SetOpening(TinyLife/World/Map,TinyLife/World/Opening).md) to set this value. | 
| Vertical | Stores whether this wall is vertical. A vertical wall is one where the [Positions](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) have the same y, but different x coordinates. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Draw ( [`Map`](./Map.md), [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) | Draws this wall in the world, along with its [Wallpapers](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) and [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) | 
| GetDepth ( [`Map`](./Map.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single) ) | Returns the depth that should be used for a wall placed at this wall's positions.  This method is used for rendering [Wallpaper](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wallpaper.md) and [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md). | 
| GetDisplayMode (  ) | Returns the [WallMode](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/WallMode.md) that this wall should be rendered with.  If the [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) is nonnull, its [WallMode](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/OpeningType.md) is returned. | 
| GetIndexForCamera (  ) | Returns the side of the wall that should be rendered.  For [Vertical](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) walls, the position with the highest X value is returned.  For non-[Vertical](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) walls, the position with the highest Y value is returned. | 
| GetPrice (  ) |  | 
| IsDown (  ) | Returns whether this wall should be rendered with a lower height than its actual height.  If this value returns true, [Vector2)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall/Draw(TinyLife/World/Map,Microsoft/Xna/Framework/GameTime,Microsoft/Xna/Framework/Graphics/SpriteBatch,Microsoft/Xna/Framework/Vector2).md) only draws the first 5 or so pixels of the wall to allow for a simple view of what is behind the wall.  This value is based on the lot visibility, the [WallMode](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Options.md) and more. | 
| SetOpening ( [`Map`](./Map.md), [`Opening`](./Opening.md) ) | Changes the [Opening](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Wall.md) in this wall to the specified one | 
| Validate (  ) | This method is called when this object is loaded from disk. | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| DisplayModes | All defined values of the [WallMode](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/WallMode.md) enumeration | 
| Price | The price of building a single wall element | 



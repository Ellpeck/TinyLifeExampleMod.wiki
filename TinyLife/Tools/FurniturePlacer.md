# [FurniturePlacer](./FurniturePlacer.md)

Namespace: [TinyLife]() > [Tools]()

Assembly: Tiny Life.dll

## Summary
A helper class that represents a tool part which allows the placement and movement of furniture objects.  This class is used by [FurnitureTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/FurnitureTool.md) and [MoveTool](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/MoveTool.md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| FurniturePlacer ( [`Action`](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1)\<[`Furniture`](./../Objects/Furniture.md)> ) | Creates a new furniture placer with the given settings | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| SelectedColors | The color indices that are currently selected for the [SelectedFurniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/FurniturePlacer.md) | 
| SelectedFurniture | The [FurnitureType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) that is currently selected for placement | 
| SelectedPreview | An instance of the [SelectedFurniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/FurniturePlacer.md) | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch) ) | Draws the [SelectedPreview](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/FurniturePlacer.md) of this furniture placer | 
| ForceWallsUp (  ) |  | 
| GetMouseCursor (  ) |  | 
| HighlightSelectedObject (  ) |  | 
| SelectFurniture ( [`FurnitureType`](./../Objects/FurnitureType.md), [`Furniture`](./../Objects/Furniture.md), [`Action`](https://docs.microsoft.com/en-us/dotnet/api/System.Action-1)\<[`Furniture`](./../Objects/Furniture.md)>, [`Direction2`](./FurniturePlacer.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Selects the given [FurnitureType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md).  If `exact` is enabled, the `preview` is the exact furniture instance that will be placed. If it is false, a new instance of the given `furniture` will be created upon placement. | 
| Update (  ) | Updates this furniture placer.  This should be called in [GameTime)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Tools/Tool/Update(Microsoft/Xna/Framework/GameTime).md) each frame. | 



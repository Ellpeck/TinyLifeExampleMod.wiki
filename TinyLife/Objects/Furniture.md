# [Furniture](./Furniture.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Furniture.md), [IPricedObject](./../World/IPricedObject.md)

## Summary
A furniture is an instance of a [FurnitureType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) which is placed in the world, or in a [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md)'s hand.  To register a custom furniture, use [TypeSettings)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/Register(TinyLife/Objects/FurnitureType/TypeSettings).md).

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Furniture ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid), [`FurnitureType`](./FurnitureType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) | Creates a new furniture instance.  By default, this is done using [Int32](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/Construct(System/Int32.md). | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Colors | The indices of the colors that this furniture has.  Refer to [ColorSchemes](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/TypeSettings.md) for the actual colors that these indices represent. | 
| Rotation | The current rotation of this furniture.  Since furniture has a wide variety of looks, the specific value of the rotation doesn't necessarily have much practical meaning. | 
| Type | The [FurnitureType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType.md) that this furniture has | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Area | A [RectangleF](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/RectangleF.md) that represents the area that this furniture piece is currently taking up, based on its [Direction2)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/GetSize(MLEM/Misc/Direction2).md) and its [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) | 
| ParentFurniture | The [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) that this furniture is currently latched on to.  If this value is non-null, [ParentObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) returns the object spot that this furniture is in. | 
| ParentObjectSpot | The [ObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectSpot.md) that this furniture is currently in.  If this value is non-null, [ParentFurniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) returns the furniture that this object spot belongs to. | 
| VisualPosition | The position (in world space) that this furniture is at.  This only differs from this object's [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) if the [ParentObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md)'s [YOffset](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/AbstractSpot.md) is non-zero. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AddChild ( [`FurnitureType`](./FurnitureType.md), [`Direction2`](./Furniture.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid)>, [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2)> ) | Adds a child to this furniture, setting its parent ([ObjectSpot)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture/SetParent(TinyLife/Objects/Furniture,TinyLife/Objects/ObjectSpot).md)) to this furniture. | 
| AddChild ( [`Furniture`](./Furniture.md), [`Direction2`](./Furniture.md), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2)> ) | Adds a child to this furniture, setting its parent ([ObjectSpot)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture/SetParent(TinyLife/Objects/Furniture,TinyLife/Objects/ObjectSpot).md)) to this furniture.  The object spot selected is the first available object spot. | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)> ) |  | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)>, [`Direction2`](./Furniture.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | Draws this furniture in the world with the given settings.  This is a more generalized version of [Color})](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture/Draw(Microsoft/Xna/Framework/GameTime,Microsoft/Xna/Framework/Graphics/SpriteBatch,Microsoft/Xna/Framework/Vector2,System/Nullable{Microsoft/Xna/Framework/Color}).md) | 
| DrawUi ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Element`](./Furniture.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[] ) | Draws this furniture in a ui context, rather than a world context.  Scale is determined based on the element that is passed. | 
| GetActionSpotInfo ( [`Person`](./Person.md), [`ActionSpot`](./ActionSpot.md), [`Direction2`](./Furniture.md) ) | Returns a [ActionInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) that corresponds to the given [ActionSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ActionSpot.md) and rotation | 
| GetAiPriority ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) |  | 
| GetCategories ( [`Person`](./Person.md) ) |  | 
| GetChildren (  ) | Returns a list of all of the children of this furniture.  Children are all furnitures in the world that have their [ParentFurniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) set to this furniture instance. | 
| GetDescription (  ) | Returns a set of lines that are displayed in build mode when this furniture is hovered over, either in the buy menu or in the [FurnitureStorage](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Household.md).  By default, an empty set is returned. | 
| GetFreeActionSpot ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) | Returns the first free action spot from [ObjectCategory)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture/GetFreeActionSpots(TinyLife/Objects/Person,TinyLife/Objects/ObjectCategory).md). | 
| GetFreeActionSpotInfo ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) | Returns the first free action spot from [ObjectCategory)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture/GetFreeActionSpot(TinyLife/Objects/Person,TinyLife/Objects/ObjectCategory).md), but packed into an [ActionInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md). | 
| GetFreeActionSpots ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) | Returns a list of [ActionSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ActionSpot.md) instances that are part of this furniture, which are considered free.  Free, in this instance, is any spot that has the given category and is not currently occupied by another person. | 
| GetFreeObjectSpot ( [`FurnitureType`](./FurnitureType.md), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2)> ) | Returns the first free [ObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectSpot.md) on this furniture.  Free, in this case, is any object spot that isn't already occupied by a different furniture. | 
| GetPrice (  ) |  | 
| Intersects ( [`RectangleF`](./Furniture.md) ) |  | 
| OnAdded (  ) |  | 
| OnRemoved (  ) |  | 
| RemoveChildren ( [`Predicate`](./Furniture.md)\<[`T`](./Furniture.md)> ) | Removes all of the children from this furniture that match the given predicate.  Children are all furnitures in the world that have their [ParentFurniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) set to this furniture instance. | 
| SetChild ( [`ObjectSpot`](./ObjectSpot.md), [`FurnitureType`](./FurnitureType.md), [`Direction2`](./Furniture.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid)> ) | Sets the child element in the given object spot to the given furniture.  If there are already children in the given object spot, those are removed prior to adding the new child. | 
| SetChild ( [`ObjectSpot`](./ObjectSpot.md), [`Furniture`](./Furniture.md), [`Direction2`](./Furniture.md) ) | Sets the child element in the given object spot to the given furniture.  If there are already children in the given object spot, those are removed prior to adding the new child. | 
| SetParent ( [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md) ) | Sets the parent of this furniture, changing its [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) and settings its [ParentObjectSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) value. | 
| Validate (  ) |  | 



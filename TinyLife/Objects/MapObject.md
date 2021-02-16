# [MapObject](./MapObject.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./MapObject.md)

## Summary
An instance of this class represents an object that can be, or is, part of a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md).  If this object's [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) is set to -1, -1, that is usually an indicator that the object is currently not in the world.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| MapObject ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid), [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) | Creates a new map object with the given settings | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Id | The [Guid](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Guid.md) of this object instance | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| CurrentLot | A property that returns the [CurrentLot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) that this object is currently on | 
| IsInWorld | A property that returns true if this object is currently present on a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) | 
| Map | The map that this object is currently on.  If this is null, the object is not currently on a map. | 
| Position | The position on the [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md) of this object.  If this is set to -1, -1, that is usually an indicator that the object is currently not in the world. | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ActionUpdate ( [`Action`](./../Actions/Action.md), [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) | This method is called when an [Action](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/Action.md) that this object is involved in updates, which is every [GameTime)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/Microsoft/Xna/Framework/Game/Update(Microsoft/Xna/Framework/GameTime).md) frame.  This object counts as involved in the action if its [ActionInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md)'s [ObjectCategory)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo/GetInvolvedObjects--1(TinyLife/Objects/ObjectCategory).md) includes this object | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)> ) | Draws this object on the current [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md), at the current [Position](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md). | 
| GetAiPriority ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) | Returns an integer that represents a priority for the [PersonAi](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/PersonAi.md)'s interaction with this object.  A higher priority means that this object will be picked over other objects (with lower priority).  The default return value is 0, meaning that no special priority is assigned to this object.  For any [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) with the [Bed](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) category that is the person's [LastBedSleptIn](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md), 10 is returned. | 
| GetCategories ( [`Person`](./Person.md) ) | Returns a set of [ObjectCategory](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) flags that this object has, based on the given [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md). | 
| GetHoverInfo (  ) | Returns a [Tooltip](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Ui/Elements/Tooltip.md) object that is displayed whenever the mouse is hovered over this object in the world.  By default, this method returns null, which will cause no tooltip to be displayed. | 
| HasCategory ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) | A shorthand that checks whether [Person)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject/GetCategories(TinyLife/Objects/Person).md) overlaps with the given `category` flags | 
| Intersects ( [`RectangleF`](./MapObject.md) ) | Returns whether this map object intersects with the given rectangle.  This is used for [RectangleF)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/World/Map/GetObjects--1(MLEM/Misc/RectangleF).md) | 
| OnActionCompleted ( [`Action`](./../Actions/Action.md), [`CompletionType`](./MapObject.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| OnAdded (  ) | This method is called when this object is added to a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md).  By default, it does nothing. | 
| OnRemoved (  ) | This method is called when this object is removed from a [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md).  By default, it does nothing. | 
| SetMapAndValidate ( [`Map`](./../World/Map.md) ) | This method is the same as [Validate](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject/Validate.md), but it also sets the [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject.md). | 
| Validate (  ) | This method is called when this object is loaded from disk.  Returning false on this method causes the object to be removed from the map.  By default, this method does nothing. | 


## Static Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Categories | A list of all of the [ObjectCategory](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) flags that exist | 
| PersonRotationOrder | The order of [Direction2](https://github.com/hargitomi97/sigstat/blob/master/docs/md/MLEM/Misc/Direction2.md) that the texture atlas for [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) has for its textures, from left to right | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| GetModCategory ( [`String`](https://docs.microsoft.com/en-us/dotnet/api/System.String) ) | Adds and returns a custom [ObjectCategory](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/ObjectCategory.md) with the given name.  Note that the returned category is not [Object)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Enum/IsDefined(System/Type,System/Object).md), and thus, does not have a name.  The returned category is guaranteed to be unique and mapped to the given name. Additionally, it can be used in combined flags, as it is not a combined flag itself. | 



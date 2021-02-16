# [ActionInfo](./ActionInfo.md)

Namespace: [TinyLife]() > [Actions]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./ActionInfo.md)

## Summary
An action info is a set of information that is required to execute an action

## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ActionLocation | The location that this action should be executed in.  Note that this is mostly only relevant if there is no [ActionObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md). | 
| ActionObject | The [Guid](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Guid.md) of the object that this action is related to. Can be [Empty](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Guid.md), which indicates that there is no action object.  To retrieve the actual object, use [GetActionObject--1](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo/GetActionObject--1.md). | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ActionSpot | The [ActionSpot](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) that this action is related to. Can be null, even if the [ActionObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) exists. | 
| Map | The [Map](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) that the action is executed on | 
| Person | The [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) that is currently executing the action | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AddAuxiliaryObject ( [`MapObject`](./../Objects/MapObject.md) ) | Adds an additional object that, along with the [ActionObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md), is involved in this action.  Adding an auxiliary object causes [ObjectCategory)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo/GetInvolvedObjects--1(TinyLife/Objects/ObjectCategory).md) to consider it, as well as [Boolean)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/MapObject/ActionUpdate(TinyLife/Actions/Action,Microsoft/Xna/Framework/GameTime,System/TimeSpan,TinyLife/GameSpeed,System/Boolean).md) to be called for it. | 
| GetActionObject (  ) | Returns the object that this action is related to, or null if there is none or the object isn't of the given type. | 
| GetInvolvedObject ( [`ObjectCategory`](./../Objects/ObjectCategory.md) ) | A helper method that returns the first available entry from [ObjectCategory)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo/GetInvolvedObjects--1(TinyLife/Objects/ObjectCategory).md) or null if there is none | 
| GetInvolvedObjects ( [`ObjectCategory`](./../Objects/ObjectCategory.md) ) | Returns a set of objects of the given type `T` that match the given `category`.  The objects considered are the [ActionObject](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md), the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md)'s [GetHeldObject--1](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/GetHeldObject--1.md) and the auxiliary objects added using [MapObject)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo/AddAuxiliaryObject(TinyLife/Objects/MapObject).md). | 
| OccupyFreeActionSpot ( [`ObjectCategory`](./../Objects/ObjectCategory.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Direction2`](./ActionInfo.md)> ) | This is a shorthand method for [ObjectCategory)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture/GetFreeActionSpot(TinyLife/Objects/Person,TinyLife/Objects/ObjectCategory).md) and [Direction2})](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person/OccupyActionSpot(TinyLife/Objects/Furniture,TinyLife/Objects/ActionSpot,System/Boolean,System/Nullable{MLEM/Misc/Direction2}).md).  Note that this method needs to be called every update frame for the person to keep occupying the action spot. | 
| ToFreeActionSpot ( [`ObjectCategory`](./../Objects/ObjectCategory.md) ) | This is a shorthand method for [ObjectCategory)](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture/GetFreeActionSpotInfo(TinyLife/Objects/Person,TinyLife/Objects/ObjectCategory).md) that is applied to our action object ([GetActionObject--1](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo/GetActionObject--1.md)). | 
| Validate ( [`Person`](./../Objects/Person.md) ) | Validates this action info.  This method should only be called when this action info is read from disk. | 


## Static Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| FromLocation ( [`Person`](./../Objects/Person.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) | Returns a new [ActionInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) based on the given location (and no objects) | 
| FromObjectGeneric ( [`Person`](./../Objects/Person.md), [`MapObject`](./../Objects/MapObject.md) ) | Returns a new [ActionInfo](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Actions/ActionInfo.md) basd on the given object, but no object spot | 



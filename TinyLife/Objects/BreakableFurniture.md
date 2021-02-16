# [BreakableFurniture](./BreakableFurniture.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./BreakableFurniture.md), [IPricedObject](./../World/IPricedObject.md), [IUpdatingObject](./IUpdatingObject.md)

## Summary
Breakable furniture is [Furniture](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Furniture.md) that can be [Broken](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/BreakableFurniture.md) and then repaired.  An object of this class is automatically returned in [Int32](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/Construct(System/Int32.md) if no [ConstructedType](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/FurnitureType/TypeSettings.md) is set.

## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| BreakableFurniture ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid), [`FurnitureType`](./FurnitureType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Broken | A field that stores whether this furniture is currently broken | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| ActionUpdate ( [`Action`](./../Actions/Action.md), [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| GetDescription (  ) |  | 
| GetPrice (  ) |  | 
| Update ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan), [`GameSpeed`](./../GameSpeed.md) ) |  | 
| WearDown ( [`TimeSpan`](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan) ) | Causes this furniture to wear down, increasing the likelihood of it becoming [Broken](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/BreakableFurniture.md) and randomly breaking it | 



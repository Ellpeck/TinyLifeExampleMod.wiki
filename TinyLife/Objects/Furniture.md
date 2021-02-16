# [Furniture](./Furniture.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Furniture.md), [IPricedObject](./../World/IPricedObject.md)


## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Furniture ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid), [`FurnitureType`](./FurnitureType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Colors |  | 
| Rotation |  | 
| Type |  | 


## Properties

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Area |  | 
| ParentFurniture |  | 
| ParentObjectSpot |  | 
| VisualPosition |  | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| AddChild ( [`FurnitureType`](./FurnitureType.md), [`Direction2`](./Furniture.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid)>, [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2)> ) |  | 
| AddChild ( [`Furniture`](./Furniture.md), [`Direction2`](./Furniture.md), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2)> ) |  | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)> ) |  | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)>, [`Direction2`](./Furniture.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| DrawUi ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Element`](./Furniture.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[] ) |  | 
| GetActionSpotInfo ( [`Person`](./Person.md), [`ActionSpot`](./ActionSpot.md), [`Direction2`](./Furniture.md) ) |  | 
| GetAiPriority ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) |  | 
| GetCategories ( [`Person`](./Person.md) ) |  | 
| GetChildren (  ) |  | 
| GetDescription (  ) |  | 
| GetFreeActionSpot ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) |  | 
| GetFreeActionSpotInfo ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) |  | 
| GetFreeActionSpots ( [`Person`](./Person.md), [`ObjectCategory`](./ObjectCategory.md) ) |  | 
| GetFreeObjectSpot ( [`FurnitureType`](./FurnitureType.md), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2)> ) |  | 
| GetPrice (  ) |  | 
| Intersects ( [`RectangleF`](./Furniture.md) ) |  | 
| OnAdded (  ) |  | 
| OnRemoved (  ) |  | 
| RemoveChildren ( [`Predicate`](./Furniture.md)\<[`T`](./Furniture.md)> ) |  | 
| SetChild ( [`ObjectSpot`](./ObjectSpot.md), [`FurnitureType`](./FurnitureType.md), [`Direction2`](./Furniture.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid)> ) |  | 
| SetChild ( [`ObjectSpot`](./ObjectSpot.md), [`Furniture`](./Furniture.md), [`Direction2`](./Furniture.md) ) |  | 
| SetParent ( [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md) ) |  | 
| Validate (  ) |  | 



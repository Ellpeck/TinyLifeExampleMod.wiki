# [Painting](./Painting.md)

Namespace: [TinyLife]() > [Objects]()

Assembly: Tiny Life.dll

Implements [IGenericDataHolder](./Painting.md), [IPricedObject](./../World/IPricedObject.md)


## Constructors

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Painting ( [`Guid`](https://docs.microsoft.com/en-us/dotnet/api/System.Guid), [`FurnitureType`](./FurnitureType.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Map`](./../World/Map.md), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2) ) |  | 


## Fields

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Creator | The [Guid](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Guid.md) of the [Person](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Person.md) that created, and is painting this painting.  This value defaults to [Empty](https://github.com/hargitomi97/sigstat/blob/master/docs/md/System/Guid.md), meaning no creator. | 
| PaintingType | The type of painting that this object displays | 
| Progress | The progress that has been done on this painting by the [Creator](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Painting.md) so far.  This value defaults to 1, which is 100%. | 
| Quality | The [Quality](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Painting.md) that this painting has.  This value default to [Average](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Skills/Quality.md), but may be different if there is a [Creator](https://github.com/hargitomi97/sigstat/blob/master/docs/md/TinyLife/Objects/Painting.md). | 


## Methods

| Name<div><a href="#"><img width=225></a></div> | Summary<div><a href="#"><img width=525></a></div> | 
| --- | --- | 
| Draw ( [`GameTime`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.GameTime), [`SpriteBatch`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Graphics.SpriteBatch), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Vector2`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Vector2), [`Nullable`](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1)\<[`Color`](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color)>, [`Direction2`](./Painting.md), [`Int32`](https://docs.microsoft.com/en-us/dotnet/api/System.Int32)[], [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean), [`Furniture`](./Furniture.md), [`ObjectSpot`](./ObjectSpot.md), [`Single`](https://docs.microsoft.com/en-us/dotnet/api/System.Single), [`Boolean`](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean) ) |  | 
| GetHoverInfo (  ) |  | 
| Validate (  ) |  | 



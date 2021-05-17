#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife_World 'TinyLife.World')
## IPricedObject Interface
A priced object is an object that has a floating point price value attached to it.  
In the world of Tiny Life, prices are written as "tiny bucks", but they don't necessarily resemble the prices of the American dollar.  
```csharp
public interface IPricedObject
```

Derived  
&#8627; [Clothes](Clothes 'TinyLife.Objects.Clothes')  
&#8627; [Furniture](Furniture 'TinyLife.Objects.Furniture')  
&#8627; [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
&#8627; [ExportedLot](ExportedLot 'TinyLife.World.ExportedLot')  
&#8627; [Lot](Lot 'TinyLife.World.Lot')  
&#8627; [Opening](Opening 'TinyLife.World.Opening')  
&#8627; [Roof](Roof 'TinyLife.World.Roof')  
&#8627; [Tile](Tile 'TinyLife.World.Tile')  
&#8627; [Wall](Wall 'TinyLife.World.Wall')  
&#8627; [Wallpaper](Wallpaper 'TinyLife.World.Wallpaper')  
### Methods
<a name='TinyLife_World_IPricedObject_GetPrice()'></a>
## IPricedObject.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](Painting 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](FurnitureTool 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price
  

#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[IPricedObject](./IPricedObject.md 'TinyLife.World.IPricedObject')
## IPricedObject.GetPrice() Method
Returns the price that this object can be bought or sold for.  
Note that, like in the case of the [Painting](./Painting.md 'TinyLife.Objects.Painting'), the returned price isn't necessarily the full price that the object can be sold for. Instead, the price returned here should be the price that this object has when bought or sold from the [FurnitureTool](./FurnitureTool.md 'TinyLife.Tools.FurnitureTool') or similar.  
```csharp
float GetPrice();
```
#### Returns
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The object's price  

#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[ExportedLot](./ExportedLot.md 'TinyLife.World.ExportedLot')
## ExportedLot.GetCoveredArea() Method
Returns a [MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF') that represents the area that this lot actually covers.  
The area covered by this lot is always bounded by its [Area](./ExportedLot-Area.md 'TinyLife.World.ExportedLot.Area'), but will be smaller if there are fewer objects on the lot.  
```csharp
public MLEM.Misc.RectangleF GetCoveredArea();
```
#### Returns
[MLEM.Misc.RectangleF](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Misc.RectangleF 'MLEM.Misc.RectangleF')  
The area that this lot covers  

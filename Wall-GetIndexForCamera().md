#### [Tiny Life](./Home.md 'Home')
### [TinyLife.World](./TinyLife-World.md 'TinyLife.World').[Wall](./Wall.md 'TinyLife.World.Wall')
## Wall.GetIndexForCamera() Method
Returns the side of the wall that should be rendered.  
For [Vertical](./Wall-Vertical.md 'TinyLife.World.Wall.Vertical') walls, the position with the highest X value is returned.  
For non-[Vertical](./Wall-Vertical.md 'TinyLife.World.Wall.Vertical') walls, the position with the highest Y value is returned.  
```csharp
public int GetIndexForCamera();
```
#### Returns
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The side of the wall that should be rendered  

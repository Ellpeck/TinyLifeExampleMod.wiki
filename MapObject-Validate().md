#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[MapObject](./MapObject.md 'TinyLife.Objects.MapObject')
## MapObject.Validate() Method
This method is called when this object is loaded from disk.  
Returning false on this method causes the object to be removed from the map.  
By default, this method does nothing.  
```csharp
public virtual bool Validate();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
false if the object is not valid, true otherwise  

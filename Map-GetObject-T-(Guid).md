#### [Tiny Life](Home 'Home')
### [TinyLife.World](TinyLife-World 'TinyLife.World').[Map](Map 'TinyLife.World.Map')
## Map.GetObject&lt;T&gt;(System.Guid) Method
Returns the object with the given id of the given type.  
If there is no object with that id, or its type does not match, null is returned.  
```csharp
public T GetObject<T>(System.Guid id)
    where T : TinyLife.Objects.MapObject;
```
#### Type parameters
<a name='TinyLife-World-Map-GetObject-T-(System-Guid)-T'></a>
`T`  
The type that the object is expected to have  

Constraints [MapObject](MapObject 'TinyLife.Objects.MapObject')  
  
#### Parameters
<a name='TinyLife-World-Map-GetObject-T-(System-Guid)-id'></a>
`id` [System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')  
The id that the returned object should have  
  
#### Returns
[T](#TinyLife-World-Map-GetObject-T-(System-Guid)-T 'TinyLife.World.Map.GetObject&lt;T&gt;(System.Guid).T')  
The object, or null if there is no matching one  

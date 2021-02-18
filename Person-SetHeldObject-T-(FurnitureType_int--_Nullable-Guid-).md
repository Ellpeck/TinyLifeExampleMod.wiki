#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife-Objects 'TinyLife.Objects').[Person](Person 'TinyLife.Objects.Person')
## Person.SetHeldObject&lt;T&gt;(TinyLife.Objects.FurnitureType, int[], System.Nullable&lt;System.Guid&gt;) Method
Sets the person's held object to the given furniture type, with the given data, and returns the created instance.  
```csharp
public T SetHeldObject<T>(TinyLife.Objects.FurnitureType type, int[] colors=null, System.Nullable<System.Guid> id=null)
    where T : TinyLife.Objects.Furniture;
```
#### Type parameters
<a name='TinyLife-Objects-Person-SetHeldObject-T-(TinyLife-Objects-FurnitureType_int--_System-Nullable-System-Guid-)-T'></a>
`T`  
The type that the created furniture is expected to have  

Constraints [Furniture](Furniture 'TinyLife.Objects.Furniture')  
  
#### Parameters
<a name='TinyLife-Objects-Person-SetHeldObject-T-(TinyLife-Objects-FurnitureType_int--_System-Nullable-System-Guid-)-type'></a>
`type` [FurnitureType](FurnitureType 'TinyLife.Objects.FurnitureType')  
The type of furniture to construct  
  
<a name='TinyLife-Objects-Person-SetHeldObject-T-(TinyLife-Objects-FurnitureType_int--_System-Nullable-System-Guid-)-colors'></a>
`colors` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors that the constructed furniture should have, or null to use the defaults  
  
<a name='TinyLife-Objects-Person-SetHeldObject-T-(TinyLife-Objects-FurnitureType_int--_System-Nullable-System-Guid-)-id'></a>
`id` [System.Nullable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')[System.Guid](https://docs.microsoft.com/en-us/dotnet/api/System.Guid 'System.Guid')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Nullable-1 'System.Nullable`1')  
The id that this furniture should have, or null to choose a random one  
  
#### Returns
[T](#TinyLife-Objects-Person-SetHeldObject-T-(TinyLife-Objects-FurnitureType_int--_System-Nullable-System-Guid-)-T 'TinyLife.Objects.Person.SetHeldObject&lt;T&gt;(TinyLife.Objects.FurnitureType, int[], System.Nullable&lt;System.Guid&gt;).T')  
The created furniture instance  

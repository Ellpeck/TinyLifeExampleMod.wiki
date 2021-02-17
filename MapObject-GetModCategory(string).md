#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[MapObject](./MapObject.md 'TinyLife.Objects.MapObject')
## MapObject.GetModCategory(string) Method
Adds and returns a custom [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory') with the given name.  
Note that the returned category is not [System.Enum.IsDefined(System.Type,System.Object)](https://docs.microsoft.com/en-us/dotnet/api/System.Enum.IsDefined#System_Enum_IsDefined_System_Type,System_Object_ 'System.Enum.IsDefined(System.Type,System.Object)'), and thus, does not have a name.  
The returned category is guaranteed to be unique and mapped to the given name. Additionally, it can be used in combined flags, as it is not a combined flag itself.  
```csharp
public static TinyLife.Objects.ObjectCategory GetModCategory(string name);
```
#### Parameters
<a name='TinyLife-Objects-MapObject-GetModCategory(string)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name that the category should have  
  
#### Returns
[ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
A new object category  

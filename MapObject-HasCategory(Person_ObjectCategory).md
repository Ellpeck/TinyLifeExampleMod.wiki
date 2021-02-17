#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[MapObject](./MapObject.md 'TinyLife.Objects.MapObject')
## MapObject.HasCategory(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory) Method
A shorthand that checks whether [GetCategories(TinyLife.Objects.Person)](./MapObject-GetCategories(Person).md 'TinyLife.Objects.MapObject.GetCategories(TinyLife.Objects.Person)') overlaps with the given [category](#TinyLife-Objects-MapObject-HasCategory(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-category 'TinyLife.Objects.MapObject.HasCategory(TinyLife.Objects.Person, TinyLife.Objects.ObjectCategory).category') flags  
```csharp
public bool HasCategory(TinyLife.Objects.Person person, TinyLife.Objects.ObjectCategory category);
```
#### Parameters
<a name='TinyLife-Objects-MapObject-HasCategory(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-person'></a>
`person` [Person](./Person.md 'TinyLife.Objects.Person')  
The person to query categories for  
  
<a name='TinyLife-Objects-MapObject-HasCategory(TinyLife-Objects-Person_TinyLife-Objects-ObjectCategory)-category'></a>
`category` [ObjectCategory](./ObjectCategory.md 'TinyLife.Objects.ObjectCategory')  
A set of categories, one of which this object needs to match  
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this object contains at least one of the given categories  

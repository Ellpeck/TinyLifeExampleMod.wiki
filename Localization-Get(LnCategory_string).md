#### [Tiny Life](./Home.md 'Home')
### [TinyLife](./TinyLife.md 'TinyLife').[Localization](./Localization.md 'TinyLife.Localization')
## Localization.Get(TinyLife.LnCategory, string) Method
Gets a localized string in the given category with the given key.  
If the localization is not found, the key, surrounded by question marks, is returned instead.  
```csharp
public static string Get(TinyLife.LnCategory category, string key);
```
#### Parameters
<a name='TinyLife-Localization-Get(TinyLife-LnCategory_string)-category'></a>
`category` [LnCategory](./LnCategory.md 'TinyLife.LnCategory')  
The category that contains the localization  
  
<a name='TinyLife-Localization-Get(TinyLife-LnCategory_string)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key to localize  
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The localization of the key  

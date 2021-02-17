#### [Tiny Life](./Home.md 'Home')
### [TinyLife](./TinyLife.md 'TinyLife').[Localization](./Localization.md 'TinyLife.Localization')
## Localization.Get(TinyLife.LnCategory, string, object[]) Method
Gets a localized string in the given category with the given key.  
If the localization is not found, the key, surrounded by question marks, is returned instead.  
```csharp
public static string Get(TinyLife.LnCategory category, string key, params object[] args);
```
#### Parameters
<a name='TinyLife-Localization-Get(TinyLife-LnCategory_string_object--)-category'></a>
`category` [LnCategory](./LnCategory.md 'TinyLife.LnCategory')  
The category that contains the localization  
  
<a name='TinyLife-Localization-Get(TinyLife-LnCategory_string_object--)-key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key to localize  
  
<a name='TinyLife-Localization-Get(TinyLife-LnCategory_string_object--)-args'></a>
`args` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An optional set of arguments that are passed to [System.String.Format(System.IFormatProvider,System.String,System.Object)](https://docs.microsoft.com/en-us/dotnet/api/System.String.Format#System_String_Format_System_IFormatProvider,System_String,System_Object_ 'System.String.Format(System.IFormatProvider,System.String,System.Object)')  
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The localization of the key  

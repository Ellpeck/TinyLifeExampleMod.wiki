#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## Localization Class
A class that houses the currently loaded language as well as allows for switching the currently selected language  
```csharp
public static class Localization
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Localization  
### Fields
<a name='TinyLife_Localization_LanguageNames'></a>
## Localization.LanguageNames Field
A list of the full names of all of the languages that the game supports  
```csharp
public static readonly Dictionary<string,string> LanguageNames;
```
#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
<a name='TinyLife_Localization_Names'></a>
## Localization.Names Field
A dictionary that maps a key to all of the names matching the specified key.  
By default, this dictionary contains "FirstNames" and "LastNames", which are the randomly generated names for people.  
```csharp
public static readonly Dictionary<string,string[]> Names;
```
#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
### Methods
<a name='TinyLife_Localization_Get(TinyLife_LnCategory_string_object__)'></a>
## Localization.Get(LnCategory, string, object[]) Method
Gets a localized string in the given category with the given key.  
If the localization is not found, the key, surrounded by question marks, is returned instead.  
```csharp
public static string Get(TinyLife.LnCategory category, string key, params object[] args);
```
#### Parameters
<a name='TinyLife_Localization_Get(TinyLife_LnCategory_string_object__)_category'></a>
`category` [LnCategory](LnCategory 'TinyLife.LnCategory')  
The category that contains the localization
  
<a name='TinyLife_Localization_Get(TinyLife_LnCategory_string_object__)_key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key to localize
  
<a name='TinyLife_Localization_Get(TinyLife_LnCategory_string_object__)_args'></a>
`args` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
An optional set of arguments that are passed to [System.String.Format(System.IFormatProvider,System.String,System.Object)](https://docs.microsoft.com/en-us/dotnet/api/System.String.Format#System_String_Format_System_IFormatProvider,System_String,System_Object_ 'System.String.Format(System.IFormatProvider,System.String,System.Object)')
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The localization of the key
  
<a name='TinyLife_Localization_Get(TinyLife_LnCategory_string)'></a>
## Localization.Get(LnCategory, string) Method
Gets a localized string in the given category with the given key.  
If the localization is not found, the key, surrounded by question marks, is returned instead.  
```csharp
public static string Get(TinyLife.LnCategory category, string key);
```
#### Parameters
<a name='TinyLife_Localization_Get(TinyLife_LnCategory_string)_category'></a>
`category` [LnCategory](LnCategory 'TinyLife.LnCategory')  
The category that contains the localization
  
<a name='TinyLife_Localization_Get(TinyLife_LnCategory_string)_key'></a>
`key` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The key to localize
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The localization of the key
  
<a name='TinyLife_Localization_GetKeys(TinyLife_LnCategory)'></a>
## Localization.GetKeys(LnCategory) Method
Returns all of the keys that are registered for localization for a given [LnCategory](LnCategory 'TinyLife.LnCategory')
```csharp
public static System.Collections.Generic.IEnumerable<string> GetKeys(TinyLife.LnCategory category);
```
#### Parameters
<a name='TinyLife_Localization_GetKeys(TinyLife_LnCategory)_category'></a>
`category` [LnCategory](LnCategory 'TinyLife.LnCategory')  
The localization category
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of keys
  
<a name='TinyLife_Localization_SetLanguage(string)'></a>
## Localization.SetLanguage(string) Method
Switches the current language to the language given.  
Note that, for most ui elements to update, they have to be re-created.  
```csharp
public static void SetLanguage(string language);
```
#### Parameters
<a name='TinyLife_Localization_SetLanguage(string)_language'></a>
`language` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The code of the language to set
  
  

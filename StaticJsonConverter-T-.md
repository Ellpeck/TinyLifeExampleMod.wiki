#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities')
## StaticJsonConverter&lt;T&gt; Class
A [Newtonsoft.Json.JsonConverter&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/Newtonsoft.Json.JsonConverter-1 'Newtonsoft.Json.JsonConverter`1') that doesn't actually serialize the object, but instead serializes the name given to it by the underlying [System.Collections.Generic.Dictionary&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2').  
```csharp
public class StaticJsonConverter<T> : JsonConverter<T>
```
Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Newtonsoft.Json.JsonConverter](https://docs.microsoft.com/en-us/dotnet/api/Newtonsoft.Json.JsonConverter 'Newtonsoft.Json.JsonConverter') &#129106; [Newtonsoft.Json.JsonConverter&lt;](https://docs.microsoft.com/en-us/dotnet/api/Newtonsoft.Json.JsonConverter-1 'Newtonsoft.Json.JsonConverter`1')[T](#TinyLife-Utilities-StaticJsonConverter-T--T 'TinyLife.Utilities.StaticJsonConverter&lt;T&gt;.T')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/Newtonsoft.Json.JsonConverter-1 'Newtonsoft.Json.JsonConverter`1') &#129106; StaticJsonConverter&lt;T&gt;  
#### Type parameters
<a name='TinyLife-Utilities-StaticJsonConverter-T--T'></a>
`T`  
The type of the object to convert  
  
### Constructors
- [StaticJsonConverter(System.Collections.Generic.Dictionary&lt;string,T&gt;)](./StaticJsonConverter-T--StaticJsonConverter(Dictionary-string_T-).md 'TinyLife.Utilities.StaticJsonConverter&lt;T&gt;.StaticJsonConverter(System.Collections.Generic.Dictionary&lt;string,T&gt;)')
### Methods
- [ReadJson(Newtonsoft.Json.JsonReader, System.Type, T, bool, Newtonsoft.Json.JsonSerializer)](./StaticJsonConverter-T--ReadJson(JsonReader_Type_T_bool_JsonSerializer).md 'TinyLife.Utilities.StaticJsonConverter&lt;T&gt;.ReadJson(Newtonsoft.Json.JsonReader, System.Type, T, bool, Newtonsoft.Json.JsonSerializer)')
- [WriteJson(Newtonsoft.Json.JsonWriter, T, Newtonsoft.Json.JsonSerializer)](./StaticJsonConverter-T--WriteJson(JsonWriter_T_JsonSerializer).md 'TinyLife.Utilities.StaticJsonConverter&lt;T&gt;.WriteJson(Newtonsoft.Json.JsonWriter, T, Newtonsoft.Json.JsonSerializer)')

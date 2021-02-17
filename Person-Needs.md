#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Objects](./TinyLife-Objects.md 'TinyLife.Objects').[Person](./Person.md 'TinyLife.Objects.Person')
## Person.Needs Field
This person's [Need](./Need.md 'TinyLife.Need') data. When this person is instantiated, all of their needs are gathered from [Types](./NeedType-Types.md 'TinyLife.NeedType.Types') automatically.  
To access this collection efficiently, use [GetNeed(TinyLife.NeedType)](./Person-GetNeed(NeedType).md 'TinyLife.Objects.Person.GetNeed(TinyLife.NeedType)') and [GetNeedPercentage(TinyLife.NeedType)](./Person-GetNeedPercentage(NeedType).md 'TinyLife.Objects.Person.GetNeedPercentage(TinyLife.NeedType)').  
```csharp
public readonly Dictionary<string,Need> Needs;
```
#### Field Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[Need](./Need.md 'TinyLife.Need')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')  

#### [Tiny Life](Home 'Home')
### [TinyLife.Uis](TinyLife_Uis 'TinyLife.Uis')
## InGameHint Class
An in-game hint is a tutorial notification that can display with a given [Condition](InGameHint#TinyLife_Uis_InGameHint_Condition 'TinyLife.Uis.InGameHint.Condition'), or that can be caused to be displayed manually using [Display()](InGameHint#TinyLife_Uis_InGameHint_Display() 'TinyLife.Uis.InGameHint.Display()').  
Each in-game hint is only displayed once, unless the list of displayed hints is reset in the [Options](Options 'TinyLife.Options').  
```csharp
public class InGameHint
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; InGameHint  
### Constructors
<a name='TinyLife_Uis_InGameHint_InGameHint(string_System_Func_bool_)'></a>
## InGameHint.InGameHint(string, Func&lt;bool&gt;) Constructor
Creates a new hint with the given settings  
```csharp
public InGameHint(string name, System.Func<bool> condition=null);
```
#### Parameters
<a name='TinyLife_Uis_InGameHint_InGameHint(string_System_Func_bool_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of the hint
  
<a name='TinyLife_Uis_InGameHint_InGameHint(string_System_Func_bool_)_condition'></a>
`condition` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')  
An optional condition to cause this hint to be displayed
  
  
### Fields
<a name='TinyLife_Uis_InGameHint_Condition'></a>
## InGameHint.Condition Field
An optional condition that causes this hint to be displayed  
```csharp
public readonly Func<bool> Condition;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-1 'System.Func`1')
  
<a name='TinyLife_Uis_InGameHint_Hints'></a>
## InGameHint.Hints Field
The registry for all [InGameHint](InGameHint 'TinyLife.Uis.InGameHint') values.  
Use [Register(InGameHint)](InGameHint#TinyLife_Uis_InGameHint_Register(TinyLife_Uis_InGameHint) 'TinyLife.Uis.InGameHint.Register(TinyLife.Uis.InGameHint)') to add to this list.  
```csharp
public static readonly IDictionary<string,InGameHint> Hints;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[InGameHint](InGameHint 'TinyLife.Uis.InGameHint')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
<a name='TinyLife_Uis_InGameHint_Name'></a>
## InGameHint.Name Field
The name of this hint  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
### Properties
<a name='TinyLife_Uis_InGameHint_HasBeenDisplayed'></a>
## InGameHint.HasBeenDisplayed Property
A property that determines whether this hint has already been displayed  
```csharp
public bool HasBeenDisplayed { get; }
```
#### Property Value
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')
  
### Methods
<a name='TinyLife_Uis_InGameHint_Display()'></a>
## InGameHint.Display() Method
Displays this hint as a [Notifications](Notifications 'TinyLife.Uis.Notifications') panel and adds it to the list of already displayed hints in the [Options](Options 'TinyLife.Options')
```csharp
public void Display();
```
  
<a name='TinyLife_Uis_InGameHint_Register(TinyLife_Uis_InGameHint)'></a>
## InGameHint.Register(InGameHint) Method
Registers the given hint to the [Hints](InGameHint#TinyLife_Uis_InGameHint_Hints 'TinyLife.Uis.InGameHint.Hints') registry  
```csharp
public static TinyLife.Uis.InGameHint Register(TinyLife.Uis.InGameHint hint);
```
#### Parameters
<a name='TinyLife_Uis_InGameHint_Register(TinyLife_Uis_InGameHint)_hint'></a>
`hint` [InGameHint](InGameHint 'TinyLife.Uis.InGameHint')  
The hint to register
  
#### Returns
[InGameHint](InGameHint 'TinyLife.Uis.InGameHint')  
The hint passed, for chaining
  

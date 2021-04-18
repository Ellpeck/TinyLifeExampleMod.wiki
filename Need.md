#### [Tiny Life](Home 'Home')
### [TinyLife](TinyLife 'TinyLife')
## Need Class
A need is a desire that a [Person](Person 'TinyLife.Objects.Person') can have to a given extent, defined by [Value](Need#TinyLife_Need_Value 'TinyLife.Need.Value').  
Each need is instantiated through its associated [NeedType](NeedType 'TinyLife.NeedType').  
```csharp
public class Need
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Need  
### Constructors
<a name='TinyLife_Need_Need(TinyLife_NeedType)'></a>
## Need.Need(NeedType) Constructor
Instantiate a new need from the given [NeedType](NeedType 'TinyLife.NeedType')
```csharp
public Need(TinyLife.NeedType type);
```
#### Parameters
<a name='TinyLife_Need_Need(TinyLife_NeedType)_type'></a>
`type` [NeedType](NeedType 'TinyLife.NeedType')  
The type to instantiate the need from
  
  
### Fields
<a name='TinyLife_Need_Max'></a>
## Need.Max Field
The maximum value that the [Value](Need#TinyLife_Need_Value 'TinyLife.Need.Value') can have  
```csharp
public const float Max = 100000;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Need_Type'></a>
## Need.Type Field
The [NeedType](NeedType 'TinyLife.NeedType') that this need instance originates from  
```csharp
public readonly NeedType Type;
```
#### Field Value
[NeedType](NeedType 'TinyLife.NeedType')
  
### Properties
<a name='TinyLife_Need_Percentage'></a>
## Need.Percentage Property
The [Value](Need#TinyLife_Need_Value 'TinyLife.Need.Value') divided by [Max](Need#TinyLife_Need_Max 'TinyLife.Need.Max'), yielding a floating point number between 0 and 1, representing the percentage fullness of this need  
```csharp
public float Percentage { get; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Need_Value'></a>
## Need.Value Property
The current value of this need.  
Automatically gets clamped to a number between 0 and [Max](Need#TinyLife_Need_Max 'TinyLife.Need.Max').  
```csharp
public float Value { get; set; }
```
#### Property Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  

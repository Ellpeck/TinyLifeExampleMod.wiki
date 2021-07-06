#### [Tiny Life](Home 'Home')
### [TinyLife.Emotions](TinyLife_Emotions 'TinyLife.Emotions').[EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')
## EmotionModifier.Instance Class
This class represents an applied instance of a [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier').  
It is used by [AddEmotion(EmotionModifier, int, TimeSpan, bool)](Person#TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool) 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan, bool)').  
```csharp
public class EmotionModifier.Instance
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Instance  
### Constructors
<a name='TinyLife_Emotions_EmotionModifier_Instance_Instance(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan)'></a>
## EmotionModifier.Instance.Instance(EmotionModifier, int, TimeSpan) Constructor
Creates a new [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') instance with the given settings  
```csharp
public Instance(TinyLife.Emotions.EmotionModifier type, int amount, System.TimeSpan time);
```
#### Parameters
<a name='TinyLife_Emotions_EmotionModifier_Instance_Instance(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan)_type'></a>
`type` [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')  
The emotion modifier of this instance
  
<a name='TinyLife_Emotions_EmotionModifier_Instance_Instance(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan)_amount'></a>
`amount` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The amount that this instance should yield
  
<a name='TinyLife_Emotions_EmotionModifier_Instance_Instance(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan)_time'></a>
`time` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The time that this instance should last for
  
  
### Fields
<a name='TinyLife_Emotions_EmotionModifier_Instance_Amount'></a>
## EmotionModifier.Instance.Amount Field
The amount that this emotion modifier's [Type](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_Type 'TinyLife.Emotions.EmotionModifier.Instance.Type') has  
```csharp
public readonly int Amount;
```
#### Field Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')
  
<a name='TinyLife_Emotions_EmotionModifier_Instance_TotalTime'></a>
## EmotionModifier.Instance.TotalTime Field
The total amount of in-game time that this emotion modifier lasts for  
```csharp
public readonly TimeSpan TotalTime;
```
#### Field Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
<a name='TinyLife_Emotions_EmotionModifier_Instance_Type'></a>
## EmotionModifier.Instance.Type Field
The emotion modifier that this instance contains  
```csharp
public readonly EmotionModifier Type;
```
#### Field Value
[EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')
  
### Properties
<a name='TinyLife_Emotions_EmotionModifier_Instance_Time'></a>
## EmotionModifier.Instance.Time Property
The amount of in-game time remaining of this modifier, out of [TotalTime](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_TotalTime 'TinyLife.Emotions.EmotionModifier.Instance.TotalTime')
```csharp
public System.TimeSpan Time { get; set; }
```
#### Property Value
[System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')
  
### Methods
<a name='TinyLife_Emotions_EmotionModifier_Instance_PassTime(System_TimeSpan)'></a>
## EmotionModifier.Instance.PassTime(TimeSpan) Method
Causes [Time](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_Time 'TinyLife.Emotions.EmotionModifier.Instance.Time') to pass by the given [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan').  
If [Time](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_Time 'TinyLife.Emotions.EmotionModifier.Instance.Time') is equal to [System.TimeSpan.MaxValue](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan.MaxValue 'System.TimeSpan.MaxValue'), nothing happens.  
```csharp
public void PassTime(System.TimeSpan passedInGame);
```
#### Parameters
<a name='TinyLife_Emotions_EmotionModifier_Instance_PassTime(System_TimeSpan)_passedInGame'></a>
`passedInGame` [System.TimeSpan](https://docs.microsoft.com/en-us/dotnet/api/System.TimeSpan 'System.TimeSpan')  
The amount of time that should pass
  
  
<a name='TinyLife_Emotions_EmotionModifier_Instance_Validate(TinyLife_Objects_Person)'></a>
## EmotionModifier.Instance.Validate(Person) Method
Validates this emotion modifier using the given [Person](Person 'TinyLife.Objects.Person') after it is loaded from disk.  
This method is automatically called in [Validate()](Person#TinyLife_Objects_Person_Validate() 'TinyLife.Objects.Person.Validate()').  
```csharp
public bool Validate(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Emotions_EmotionModifier_Instance_Validate(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
The person that this emotion modifier belongs to
  
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether this emotion modifier is still valid
  

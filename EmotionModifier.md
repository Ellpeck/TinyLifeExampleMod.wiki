#### [Tiny Life](Home 'Home')
### [TinyLife.Emotions](TinyLife_Emotions 'TinyLife.Emotions')
## EmotionModifier Class
An emotion modifier stores information about a [Person](Person 'TinyLife.Objects.Person')'s current or past actions or events that influenced their [Emotion](Person#TinyLife_Objects_Person_Emotion 'TinyLife.Objects.Person.Emotion') in some way.  
Each emotion modifier contributes to the person's emotion, and the emotion modifier with the highest combined [Amount](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_Amount 'TinyLife.Emotions.EmotionModifier.Instance.Amount') determines the person's [Emotion](Person#TinyLife_Objects_Person_Emotion 'TinyLife.Objects.Person.Emotion').  
Emotion modifiers can be applied automatically using [Condition](EmotionModifier#TinyLife_Emotions_EmotionModifier_Condition 'TinyLife.Emotions.EmotionModifier.Condition') or manually using [AddEmotion(EmotionModifier, int, TimeSpan, bool)](Person#TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool) 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan, bool)').  
```csharp
public class EmotionModifier
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; EmotionModifier  
### Constructors
<a name='TinyLife_Emotions_EmotionModifier_EmotionModifier(string_MLEM_Textures_TextureRegion_TinyLife_Emotions_EmotionType_System_Func_TinyLife_Objects_Person_int_)'></a>
## EmotionModifier.EmotionModifier(string, TextureRegion, EmotionType, Func&lt;Person,int&gt;) Constructor
Creates a new emotion modifier with the given settings  
```csharp
public EmotionModifier(string name, MLEM.Textures.TextureRegion icon, TinyLife.Emotions.EmotionType emotion, System.Func<TinyLife.Objects.Person,int> condition=null);
```
#### Parameters
<a name='TinyLife_Emotions_EmotionModifier_EmotionModifier(string_MLEM_Textures_TextureRegion_TinyLife_Emotions_EmotionType_System_Func_TinyLife_Objects_Person_int_)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The modifier's name
  
<a name='TinyLife_Emotions_EmotionModifier_EmotionModifier(string_MLEM_Textures_TextureRegion_TinyLife_Emotions_EmotionType_System_Func_TinyLife_Objects_Person_int_)_icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The modifier's icon
  
<a name='TinyLife_Emotions_EmotionModifier_EmotionModifier(string_MLEM_Textures_TextureRegion_TinyLife_Emotions_EmotionType_System_Func_TinyLife_Objects_Person_int_)_emotion'></a>
`emotion` [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')  
The modifier's resulting emotion type
  
<a name='TinyLife_Emotions_EmotionModifier_EmotionModifier(string_MLEM_Textures_TextureRegion_TinyLife_Emotions_EmotionType_System_Func_TinyLife_Objects_Person_int_)_condition'></a>
`condition` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
An optional condition for this modifier
  
  
### Fields
<a name='TinyLife_Emotions_EmotionModifier_Condition'></a>
## EmotionModifier.Condition Field
An (optional) condition that has to be met for this emotion modifier to be applied to a person.  
If this value is non-null, and the value returned by this function is greater than zero, this emotion modifier will be applied to a [Person](Person 'TinyLife.Objects.Person') with the [Amount](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_Amount 'TinyLife.Emotions.EmotionModifier.Instance.Amount') set to the return value.  
If this value is not set, the emotion modifier has to be applied manually using [AddEmotion(EmotionModifier, int, TimeSpan, bool)](Person#TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan_bool) 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan, bool)').  
```csharp
public readonly Func<Person,int> Condition;
```
#### Field Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](Person 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
<a name='TinyLife_Emotions_EmotionModifier_Emotion'></a>
## EmotionModifier.Emotion Field
The [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType') that this emotion modifier is set to cause (if the [Amount](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_Amount 'TinyLife.Emotions.EmotionModifier.Instance.Amount') is high enough).  
To retrieve this value for a specific person, [GetCausedEmotion(Person)](EmotionModifier#TinyLife_Emotions_EmotionModifier_GetCausedEmotion(TinyLife_Objects_Person) 'TinyLife.Emotions.EmotionModifier.GetCausedEmotion(TinyLife.Objects.Person)') should be used.  
```csharp
public readonly EmotionType Emotion;
```
#### Field Value
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')
  
<a name='TinyLife_Emotions_EmotionModifier_Icon'></a>
## EmotionModifier.Icon Field
This emotion modifier's icon which will be displayed in the emotions menu  
```csharp
public readonly TextureRegion Icon;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Emotions_EmotionModifier_Name'></a>
## EmotionModifier.Name Field
This emotion modifier's name  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Emotions_EmotionModifier_Types'></a>
## EmotionModifier.Types Field
A registry that contains all [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') instances from the game and mods  
```csharp
public static readonly IDictionary<string,EmotionModifier> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Methods
<a name='TinyLife_Emotions_EmotionModifier_GetCausedEmotion(TinyLife_Objects_Person)'></a>
## EmotionModifier.GetCausedEmotion(Person) Method
Returns the emotion that is actually caused in the passed [Person](Person 'TinyLife.Objects.Person'), which is either [Emotion](EmotionModifier#TinyLife_Emotions_EmotionModifier_Emotion 'TinyLife.Emotions.EmotionModifier.Emotion') or a context-dependent override.  
Specifically, this method returns [TinyLife.Emotions.EmotionType.Happy](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Happy 'TinyLife.Emotions.EmotionType.Happy') instead of [TinyLife.Emotions.EmotionType.Frisky](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Emotions.EmotionType.Frisky 'TinyLife.Emotions.EmotionType.Frisky') for a person who [IsAsexual](Person#TinyLife_Objects_Person_IsAsexual 'TinyLife.Objects.Person.IsAsexual').  
```csharp
public TinyLife.Emotions.EmotionType GetCausedEmotion(TinyLife.Objects.Person person);
```
#### Parameters
<a name='TinyLife_Emotions_EmotionModifier_GetCausedEmotion(TinyLife_Objects_Person)_person'></a>
`person` [Person](Person 'TinyLife.Objects.Person')  
  
#### Returns
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')  
  
<a name='TinyLife_Emotions_EmotionModifier_Register(TinyLife_Emotions_EmotionModifier)'></a>
## EmotionModifier.Register(EmotionModifier) Method
Registers the given emotion type into the [Types](EmotionModifier#TinyLife_Emotions_EmotionModifier_Types 'TinyLife.Emotions.EmotionModifier.Types') registry  
```csharp
public static TinyLife.Emotions.EmotionModifier Register(TinyLife.Emotions.EmotionModifier modifier);
```
#### Parameters
<a name='TinyLife_Emotions_EmotionModifier_Register(TinyLife_Emotions_EmotionModifier)_modifier'></a>
`modifier` [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')  
The modifier to register
  
#### Returns
[EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')  
The modifier, for chaining
  

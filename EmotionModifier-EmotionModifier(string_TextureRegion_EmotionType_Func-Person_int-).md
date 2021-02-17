#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Emotions](./TinyLife-Emotions.md 'TinyLife.Emotions').[EmotionModifier](./EmotionModifier.md 'TinyLife.Emotions.EmotionModifier')
## EmotionModifier(string, MLEM.Textures.TextureRegion, TinyLife.Emotions.EmotionType, System.Func&lt;TinyLife.Objects.Person,int&gt;) Constructor
Creates a new emotion modifier with the given settings  
```csharp
public EmotionModifier(string name, MLEM.Textures.TextureRegion icon, TinyLife.Emotions.EmotionType emotion, System.Func<TinyLife.Objects.Person,int> condition=null);
```
#### Parameters
<a name='TinyLife-Emotions-EmotionModifier-EmotionModifier(string_MLEM-Textures-TextureRegion_TinyLife-Emotions-EmotionType_System-Func-TinyLife-Objects-Person_int-)-name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The modifier's name  
  
<a name='TinyLife-Emotions-EmotionModifier-EmotionModifier(string_MLEM-Textures-TextureRegion_TinyLife-Emotions-EmotionType_System-Func-TinyLife-Objects-Person_int-)-icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The modifier's icon  
  
<a name='TinyLife-Emotions-EmotionModifier-EmotionModifier(string_MLEM-Textures-TextureRegion_TinyLife-Emotions-EmotionType_System-Func-TinyLife-Objects-Person_int-)-emotion'></a>
`emotion` [EmotionType](./EmotionType.md 'TinyLife.Emotions.EmotionType')  
The modifier's resulting emotion type  
  
<a name='TinyLife-Emotions-EmotionModifier-EmotionModifier(string_MLEM-Textures-TextureRegion_TinyLife-Emotions-EmotionType_System-Func-TinyLife-Objects-Person_int-)-condition'></a>
`condition` [System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Person](./Person.md 'TinyLife.Objects.Person')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')  
An optional condition for this modifier  
  

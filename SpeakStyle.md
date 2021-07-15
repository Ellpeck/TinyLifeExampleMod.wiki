#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## SpeakStyle Enum
A speak style is a category that speaking sounds can apply to.  
Each speak style contains a variety of sound effects that can be received using [GetRandomSpeakSound(SpeakStyle, List&lt;SoundEffect&gt;, Nullable&lt;TimeSpan&gt;)](Person#TinyLife_Objects_Person_GetRandomSpeakSound(TinyLife_Objects_SpeakStyle_System_Collections_Generic_List_Microsoft_Xna_Framework_Audio_SoundEffect__System_Nullable_System_TimeSpan_) 'TinyLife.Objects.Person.GetRandomSpeakSound(TinyLife.Objects.SpeakStyle, System.Collections.Generic.List&lt;Microsoft.Xna.Framework.Audio.SoundEffect&gt;, System.Nullable&lt;System.TimeSpan&gt;)') or played for a person using [Speak(SpeakStyle, float, float)](Person#TinyLife_Objects_Person_Speak(TinyLife_Objects_SpeakStyle_float_float) 'TinyLife.Objects.Person.Speak(TinyLife.Objects.SpeakStyle, float, float)').  
Note that these categories are rather vague, and that speech, in general, is not supposed to be immediately decypherable based on the speaking style used. As such, speak styles are just a very rough guidance for the sounds played.  
```csharp
public enum SpeakStyle

```

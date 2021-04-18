#### [Tiny Life](Home 'Home')
## TinyLife.Emotions Namespace
### Classes

***
[EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')

An emotion modifier stores information about a [Person](Person 'TinyLife.Objects.Person')'s current or past actions or events that influenced their [Emotion](Person#TinyLife_Objects_Person_Emotion 'TinyLife.Objects.Person.Emotion') in some way.  
Each emotion modifier contributes to the person's emotion, and the emotion modifier with the highest combined [Amount](EmotionModifier_Instance#TinyLife_Emotions_EmotionModifier_Instance_Amount 'TinyLife.Emotions.EmotionModifier.Instance.Amount') determines the person's [Emotion](Person#TinyLife_Objects_Person_Emotion 'TinyLife.Objects.Person.Emotion').  
Emotion modifiers can be applied automatically using [Condition](EmotionModifier#TinyLife_Emotions_EmotionModifier_Condition 'TinyLife.Emotions.EmotionModifier.Condition') or manually using [AddEmotion(EmotionModifier, int, TimeSpan)](Person#TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan) 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)').  

***
[EmotionModifier.Instance](EmotionModifier_Instance 'TinyLife.Emotions.EmotionModifier.Instance')

This class represents an applied instance of a [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier').  
It is used by [AddEmotion(EmotionModifier, int, TimeSpan)](Person#TinyLife_Objects_Person_AddEmotion(TinyLife_Emotions_EmotionModifier_int_System_TimeSpan) 'TinyLife.Objects.Person.AddEmotion(TinyLife.Emotions.EmotionModifier, int, System.TimeSpan)').  

***
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')

An emotion type is a type of feeling that a [Person](Person 'TinyLife.Objects.Person') can have.  
The emotion that a person has results from that person's applied [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')[Instance](EmotionModifier_Instance 'TinyLife.Emotions.EmotionModifier.Instance')s.  
### Enums

***
[EmotionType.TypeCategory](EmotionType_TypeCategory 'TinyLife.Emotions.EmotionType.TypeCategory')

An enumeration used for [Category](EmotionType#TinyLife_Emotions_EmotionType_Category 'TinyLife.Emotions.EmotionType.Category') that represents a general category an emotion can fit into.  
The values are ordered in a way such that, if two emotion amounts sum to the same value, the one with the lower category will be chosen.  

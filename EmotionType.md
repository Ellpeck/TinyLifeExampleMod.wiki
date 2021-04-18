#### [Tiny Life](Home 'Home')
### [TinyLife.Emotions](TinyLife_Emotions 'TinyLife.Emotions')
## EmotionType Class
An emotion type is a type of feeling that a [Person](Person 'TinyLife.Objects.Person') can have.  
The emotion that a person has results from that person's applied [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier')[Instance](EmotionModifier_Instance 'TinyLife.Emotions.EmotionModifier.Instance')s.  
```csharp
public class EmotionType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; EmotionType  
### Constructors
<a name='TinyLife_Emotions_EmotionType_EmotionType(string_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_TinyLife_Emotions_EmotionType_TypeCategory)'></a>
## EmotionType.EmotionType(string, TextureRegion, Color, TypeCategory) Constructor
Creates a new emotion type with the given settings  
```csharp
public EmotionType(string name, MLEM.Textures.TextureRegion icon, Microsoft.Xna.Framework.Color color, TinyLife.Emotions.EmotionType.TypeCategory category);
```
#### Parameters
<a name='TinyLife_Emotions_EmotionType_EmotionType(string_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_TinyLife_Emotions_EmotionType_TypeCategory)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The emotion type's name
  
<a name='TinyLife_Emotions_EmotionType_EmotionType(string_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_TinyLife_Emotions_EmotionType_TypeCategory)_icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The emotion type's icon
  
<a name='TinyLife_Emotions_EmotionType_EmotionType(string_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_TinyLife_Emotions_EmotionType_TypeCategory)_color'></a>
`color` [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')  
The emotion type's color
  
<a name='TinyLife_Emotions_EmotionType_EmotionType(string_MLEM_Textures_TextureRegion_Microsoft_Xna_Framework_Color_TinyLife_Emotions_EmotionType_TypeCategory)_category'></a>
`category` [TypeCategory](EmotionType_TypeCategory 'TinyLife.Emotions.EmotionType.TypeCategory')  
This emotion type's category
  
  
### Fields
<a name='TinyLife_Emotions_EmotionType_Category'></a>
## EmotionType.Category Field
The [TypeCategory](EmotionType_TypeCategory 'TinyLife.Emotions.EmotionType.TypeCategory') that this emotion type fits into.  
The category is used for ordering and organizing [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') instances.  
```csharp
public readonly TypeCategory Category;
```
#### Field Value
[TypeCategory](EmotionType_TypeCategory 'TinyLife.Emotions.EmotionType.TypeCategory')
  
<a name='TinyLife_Emotions_EmotionType_Color'></a>
## EmotionType.Color Field
The color that represents this emotion.  
The color is used as a backdrop for [EmotionModifier](EmotionModifier 'TinyLife.Emotions.EmotionModifier') instances of this type.  
```csharp
public readonly Color Color;
```
#### Field Value
[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')
  
<a name='TinyLife_Emotions_EmotionType_Icon'></a>
## EmotionType.Icon Field
This emotion's icon, which is used in the portrait section for a [Person](Person 'TinyLife.Objects.Person') that has this emotion  
```csharp
public readonly TextureRegion Icon;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Emotions_EmotionType_Name'></a>
## EmotionType.Name Field
This emotion's name  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Emotions_EmotionType_Types'></a>
## EmotionType.Types Field
A registry of all [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType') instances from the game and mods  
```csharp
public static readonly IDictionary<string,EmotionType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Methods
<a name='TinyLife_Emotions_EmotionType_Register(TinyLife_Emotions_EmotionType)'></a>
## EmotionType.Register(EmotionType) Method
Registers the given emotion type to the [Types](EmotionType#TinyLife_Emotions_EmotionType_Types 'TinyLife.Emotions.EmotionType.Types') registry  
```csharp
public static TinyLife.Emotions.EmotionType Register(TinyLife.Emotions.EmotionType type);
```
#### Parameters
<a name='TinyLife_Emotions_EmotionType_Register(TinyLife_Emotions_EmotionType)_type'></a>
`type` [EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')  
The type to register
  
#### Returns
[EmotionType](EmotionType 'TinyLife.Emotions.EmotionType')  
The passed type, for chaining
  

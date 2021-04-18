#### [Tiny Life](Home 'Home')
### [TinyLife.Actions](TinyLife_Actions 'TinyLife.Actions')
## Emote Class
An emote is a graphic that can be displayed in a bubble over a [Person](Person 'TinyLife.Objects.Person'), usually as part of a conversation.  
```csharp
public class Emote
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Emote  
### Constructors
<a name='TinyLife_Actions_Emote_Emote(MLEM_Textures_TextureRegion_TinyLife_Actions_EmoteCategory)'></a>
## Emote.Emote(TextureRegion, EmoteCategory) Constructor
Initializes a new emote with the given settings  
```csharp
public Emote(MLEM.Textures.TextureRegion texture, TinyLife.Actions.EmoteCategory categories);
```
#### Parameters
<a name='TinyLife_Actions_Emote_Emote(MLEM_Textures_TextureRegion_TinyLife_Actions_EmoteCategory)_texture'></a>
`texture` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture that this emote should display
  
<a name='TinyLife_Actions_Emote_Emote(MLEM_Textures_TextureRegion_TinyLife_Actions_EmoteCategory)_categories'></a>
`categories` [EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')  
The categories that this emote should have. Can be a combined flag.
  
  
### Fields
<a name='TinyLife_Actions_Emote_AllCategories'></a>
## Emote.AllCategories Field
A set of all valid [EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory') values  
```csharp
public static readonly EmoteCategory[] AllCategories;
```
#### Field Value
[EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='TinyLife_Actions_Emote_Categories'></a>
## Emote.Categories Field
A combined [EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory') flag that determines the categories that this emote belongs to  
```csharp
public readonly EmoteCategory Categories;
```
#### Field Value
[EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')
  
<a name='TinyLife_Actions_Emote_Texture'></a>
## Emote.Texture Field
The texture that is displayed for this emote  
```csharp
public readonly TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
### Methods
<a name='TinyLife_Actions_Emote_GetEmotes(TinyLife_Actions_EmoteCategory)'></a>
## Emote.GetEmotes(EmoteCategory) Method
Returns a set of all of the emotes in the given combined category flag  
```csharp
public static System.Collections.Generic.IEnumerable<TinyLife.Actions.Emote> GetEmotes(TinyLife.Actions.EmoteCategory possibleCategories);
```
#### Parameters
<a name='TinyLife_Actions_Emote_GetEmotes(TinyLife_Actions_EmoteCategory)_possibleCategories'></a>
`possibleCategories` [EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')  
The categories
  
#### Returns
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Emote](Emote 'TinyLife.Actions.Emote')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')  
A set of all emotes that match the categories
  
<a name='TinyLife_Actions_Emote_GetRandomEmote(TinyLife_Actions_EmoteCategory)'></a>
## Emote.GetRandomEmote(EmoteCategory) Method
Returns a random emote from a combined flag of possible categories  
```csharp
public static TinyLife.Actions.Emote GetRandomEmote(TinyLife.Actions.EmoteCategory possibleCategories);
```
#### Parameters
<a name='TinyLife_Actions_Emote_GetRandomEmote(TinyLife_Actions_EmoteCategory)_possibleCategories'></a>
`possibleCategories` [EmoteCategory](EmoteCategory 'TinyLife.Actions.EmoteCategory')  
The possible categories
  
#### Returns
[Emote](Emote 'TinyLife.Actions.Emote')  
A random emote from the given categories
  
<a name='TinyLife_Actions_Emote_Register(TinyLife_Actions_Emote)'></a>
## Emote.Register(Emote) Method
Registers a new [Emote](Emote 'TinyLife.Actions.Emote') with the given settings  
```csharp
public static void Register(TinyLife.Actions.Emote emote);
```
#### Parameters
<a name='TinyLife_Actions_Emote_Register(TinyLife_Actions_Emote)_emote'></a>
`emote` [Emote](Emote 'TinyLife.Actions.Emote')  
The emote to register
  
  

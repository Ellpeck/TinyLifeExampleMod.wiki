#### [Tiny Life](Home 'Home')
### [TinyLife.Skills](TinyLife_Skills 'TinyLife.Skills')
## PaintingType Class
This class represents a type of [Painting](Painting 'TinyLife.Objects.Painting') that can be created using the [TinyLife.Skills.SkillType.Painting](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Skills.SkillType.Painting 'TinyLife.Skills.SkillType.Painting').  
Painting types are registered using [Register(PaintingType)](PaintingType#TinyLife_Skills_PaintingType_Register(TinyLife_Skills_PaintingType) 'TinyLife.Skills.PaintingType.Register(TinyLife.Skills.PaintingType)').  
```csharp
public class PaintingType
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; PaintingType  
### Constructors
<a name='TinyLife_Skills_PaintingType_PaintingType(string_MonoGame_Extended_Range_int__float)'></a>
## PaintingType.PaintingType(string, Range&lt;int&gt;, float) Constructor
Creates a new painting type with the given settings  
```csharp
public PaintingType(string name, MonoGame.Extended.Range<int> levelRange, float baseMarkup);
```
#### Parameters
<a name='TinyLife_Skills_PaintingType_PaintingType(string_MonoGame_Extended_Range_int__float)_name'></a>
`name` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The name of this painting type
  
<a name='TinyLife_Skills_PaintingType_PaintingType(string_MonoGame_Extended_Range_int__float)_levelRange'></a>
`levelRange` [MonoGame.Extended.Range&lt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')  
The range of levels of the painting skill that should allow for creation of this painting
  
<a name='TinyLife_Skills_PaintingType_PaintingType(string_MonoGame_Extended_Range_int__float)_baseMarkup'></a>
`baseMarkup` [System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')  
The multiplier with which the created painting's price will be marked up
  
  
### Fields
<a name='TinyLife_Skills_PaintingType_BaseMarkup'></a>
## PaintingType.BaseMarkup Field
The multiplier with which the created [Painting](Painting 'TinyLife.Objects.Painting')'s price will be marked up.  
Before this multiplier is applied, the level and quality modifiers are also applied.  
```csharp
public readonly float BaseMarkup;
```
#### Field Value
[System.Single](https://docs.microsoft.com/en-us/dotnet/api/System.Single 'System.Single')
  
<a name='TinyLife_Skills_PaintingType_LevelRange'></a>
## PaintingType.LevelRange Field
The [MonoGame.Extended.Range&lt;&gt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1') of levels of the [TinyLife.Skills.SkillType.Painting](https://docs.microsoft.com/en-us/dotnet/api/TinyLife.Skills.SkillType.Painting 'TinyLife.Skills.SkillType.Painting') skill that allows creating this painting  
```csharp
public readonly Range<int> LevelRange;
```
#### Field Value
[MonoGame.Extended.Range&lt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/MonoGame.Extended.Range-1 'MonoGame.Extended.Range`1')
  
<a name='TinyLife_Skills_PaintingType_Name'></a>
## PaintingType.Name Field
The name of this painting type  
```csharp
public readonly string Name;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Skills_PaintingType_Texture'></a>
## PaintingType.Texture Field
The texture that this painting uses.  
The texture is loaded from the [GetCustomFurnitureTextures()](Mod#TinyLife_Mods_Mod_GetCustomFurnitureTextures() 'TinyLife.Mods.Mod.GetCustomFurnitureTextures()') as "Painting[Name](PaintingType#TinyLife_Skills_PaintingType_Name 'TinyLife.Skills.PaintingType.Name')"  
Note that this texture is just an overlay; the frame and white background are automatically drawn.  
```csharp
public readonly TextureRegion Texture;
```
#### Field Value
[MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')
  
<a name='TinyLife_Skills_PaintingType_Types'></a>
## PaintingType.Types Field
All registered [PaintingType](PaintingType 'TinyLife.Skills.PaintingType') instances in the game and in active mods  
```csharp
public static readonly IDictionary<string,PaintingType> Types;
```
#### Field Value
[System.Collections.Generic.IDictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')[PaintingType](PaintingType 'TinyLife.Skills.PaintingType')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IDictionary-2 'System.Collections.Generic.IDictionary`2')
  
### Methods
<a name='TinyLife_Skills_PaintingType_Register(TinyLife_Skills_PaintingType)'></a>
## PaintingType.Register(PaintingType) Method
Registers a painting type with the given settings to the [Types](PaintingType#TinyLife_Skills_PaintingType_Types 'TinyLife.Skills.PaintingType.Types') registry  
```csharp
public static void Register(TinyLife.Skills.PaintingType type);
```
#### Parameters
<a name='TinyLife_Skills_PaintingType_Register(TinyLife_Skills_PaintingType)_type'></a>
`type` [PaintingType](PaintingType 'TinyLife.Skills.PaintingType')  
The type to register
  
  

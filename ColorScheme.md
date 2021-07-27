#### [Tiny Life](Home 'Home')
### [TinyLife.Utilities](TinyLife_Utilities 'TinyLife.Utilities')
## ColorScheme Class
A color scheme is a list of [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color') instances with which an object can be colored.  
By default, a set of color schemes exist (defined in this class), but new ones can be created easily using [Create(object[])](ColorScheme#TinyLife_Utilities_ColorScheme_Create(object__) 'TinyLife.Utilities.ColorScheme.Create(object[])').  
```csharp
public class ColorScheme :
System.Collections.Generic.IReadOnlyCollection<Microsoft.Xna.Framework.Color>,
System.Collections.Generic.IEnumerable<Microsoft.Xna.Framework.Color>,
System.Collections.IEnumerable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ColorScheme  

Implements [System.Collections.Generic.IReadOnlyCollection&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1 'System.Collections.Generic.IReadOnlyCollection`1'), [System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1'), [System.Collections.IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable 'System.Collections.IEnumerable')  
### Properties
<a name='TinyLife_Utilities_ColorScheme_Count'></a>
## ColorScheme.Count Property
Stores the amount of [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color') instances that are part of this color scheme  
```csharp
public int Count { get; }
```
#### Property Value
[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')

Implements [Count](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IReadOnlyCollection-1.Count 'System.Collections.Generic.IReadOnlyCollection`1.Count')  
  
<a name='TinyLife_Utilities_ColorScheme_this_int_'></a>
## ColorScheme.this[int] Property
Returns the [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color') at the given index in this color scheme  
```csharp
public Microsoft.Xna.Framework.Color this[int index] { get; }
```
#### Parameters
<a name='TinyLife_Utilities_ColorScheme_this_int__index'></a>
`index` [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')  
The index to return the color for
  
#### Property Value
[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')
  
### Methods
<a name='TinyLife_Utilities_ColorScheme_Create(object__)'></a>
## ColorScheme.Create(object[]) Method
Create a new color scheme from the given colors.  
The colors passed can be of type [Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color'), [System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32') or [System.UInt32](https://docs.microsoft.com/en-us/dotnet/api/System.UInt32 'System.UInt32').  
```csharp
public static TinyLife.Utilities.ColorScheme Create(params object[] objs);
```
#### Parameters
<a name='TinyLife_Utilities_ColorScheme_Create(object__)_objs'></a>
`objs` [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
The colors that this color scheme should contain
  
#### Returns
[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')  
A new color scheme with the given colors
  
<a name='TinyLife_Utilities_ColorScheme_GetEnumerator()'></a>
## ColorScheme.GetEnumerator() Method
Returns an enumerator that iterates through the collection.
```csharp
public System.Collections.Generic.IEnumerator<Microsoft.Xna.Framework.Color> GetEnumerator();
```
#### Returns
[System.Collections.Generic.IEnumerator&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1')[Microsoft.Xna.Framework.Color](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Color 'Microsoft.Xna.Framework.Color')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerator-1 'System.Collections.Generic.IEnumerator`1')  
An enumerator that can be used to iterate through the collection.

Implements [GetEnumerator()](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1.GetEnumerator 'System.Collections.Generic.IEnumerable`1.GetEnumerator'), [GetEnumerator()](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.IEnumerable.GetEnumerator 'System.Collections.IEnumerable.GetEnumerator')  
  
<a name='TinyLife_Utilities_ColorScheme_Load(MLEM_Textures_TextureRegion)'></a>
## ColorScheme.Load(TextureRegion) Method
Loads a color scheme from the given texture region.  
Each pixel on the texture region is evaluated and any pixels with an alpha value greater than zero are added to the color scheme.  
```csharp
public static TinyLife.Utilities.ColorScheme Load(MLEM.Textures.TextureRegion region);
```
#### Parameters
<a name='TinyLife_Utilities_ColorScheme_Load(MLEM_Textures_TextureRegion)_region'></a>
`region` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The texture region to turn into a color scheme
  
#### Returns
[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')  
A color scheme with the colors from the texture region
  
### Operators
<a name='TinyLife_Utilities_ColorScheme_op_ImplicitTinyLife_Utilities_ColorScheme__(TinyLife_Utilities_ColorScheme)'></a>
## ColorScheme.implicit operator ColorScheme[](ColorScheme) Operator
Converts the color scheme to a singleton array of color schemes.  
Note that this returns a cached value, so the array is not recreated every time.  
```csharp
public static TinyLife.Utilities.ColorScheme[] implicit operator ColorScheme[](TinyLife.Utilities.ColorScheme scheme);
```
#### Parameters
<a name='TinyLife_Utilities_ColorScheme_op_ImplicitTinyLife_Utilities_ColorScheme__(TinyLife_Utilities_ColorScheme)_scheme'></a>
`scheme` [ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')  
The color scheme to convert
  
#### Returns
[ColorScheme](ColorScheme 'TinyLife.Utilities.ColorScheme')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')  
A singleton array with the color scheme in it
  

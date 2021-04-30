#### [Tiny Life](Home 'Home')
### [TinyLife.Objects](TinyLife_Objects 'TinyLife.Objects')
## Visibility Enum
An enumeration that represents visibility settings for [MapObject](MapObject 'TinyLife.Objects.MapObject') objects  
```csharp
public enum Visibility

```
#### Fields
<a name='TinyLife_Objects_Visibility_HideZoomedOut'></a>
`HideZoomedOut` 2  
A visibility setting that causes the object to be visible when the [MapSection](MapSection 'TinyLife.World.MapSection') it is in is in view, but only if the game [MLEM.Cameras.Camera](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Cameras.Camera 'MLEM.Cameras.Camera')'s [MLEM.Cameras.Camera.Scale](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Cameras.Camera.Scale 'MLEM.Cameras.Camera.Scale') is greather than 1  
  
<a name='TinyLife_Objects_Visibility_WhenVisible'></a>
`WhenVisible` 0  
A visibility setting that causes the object to be visible only when the [MapSection](MapSection 'TinyLife.World.MapSection') it is in is in view  
  
<a name='TinyLife_Objects_Visibility_WhenVisibleExt'></a>
`WhenVisibleExt` 1  
A visibility setting that causes the object to be visible when the [MapSection](MapSection 'TinyLife.World.MapSection') it is in, or any adjacent map section, is in view  
  

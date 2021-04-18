#### [Tiny Life](Home 'Home')
### [TinyLife.Uis](TinyLife_Uis 'TinyLife.Uis')
## Cursor Class
The Cursor class contains ways to change the [Microsoft.Xna.Framework.Input.MouseCursor](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Input.MouseCursor 'Microsoft.Xna.Framework.Input.MouseCursor') visuals to different [CursorType](CursorType 'TinyLife.Uis.CursorType') values  
```csharp
public static class Cursor
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Cursor  
### Methods
<a name='TinyLife_Uis_Cursor_SetCursor(TinyLife_Uis_CursorType)'></a>
## Cursor.SetCursor(CursorType) Method
Sets the currently used cursor to the given [CursorType](CursorType 'TinyLife.Uis.CursorType').  
Note that, every [MLEM.Startup.MlemGame.Update(Microsoft.Xna.Framework.GameTime)](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Startup.MlemGame.Update#MLEM_Startup_MlemGame_Update_Microsoft_Xna_Framework_GameTime_ 'MLEM.Startup.MlemGame.Update(Microsoft.Xna.Framework.GameTime)') frame, the cursor is reset to the default.  
```csharp
public static void SetCursor(TinyLife.Uis.CursorType type);
```
#### Parameters
<a name='TinyLife_Uis_Cursor_SetCursor(TinyLife_Uis_CursorType)_type'></a>
`type` [CursorType](CursorType 'TinyLife.Uis.CursorType')  
The cursor type to set
  
  

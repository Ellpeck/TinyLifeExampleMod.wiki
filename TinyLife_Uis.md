#### [Tiny Life](Home 'Home')
## TinyLife.Uis Namespace

| Classes | |
| :--- | :--- |
| [CharacterCreator](CharacterCreator 'TinyLife.Uis.CharacterCreator') | The character creator is displayed when a person (or household) is being edited in terms of their [Clothes](Clothes 'TinyLife.Objects.Clothes') and [PersonalityType](PersonalityType 'TinyLife.PersonalityType')s.<br/> |
| [Cursor](Cursor 'TinyLife.Uis.Cursor') | The Cursor class contains ways to change the [Microsoft.Xna.Framework.Input.MouseCursor](https://docs.microsoft.com/en-us/dotnet/api/Microsoft.Xna.Framework.Input.MouseCursor 'Microsoft.Xna.Framework.Input.MouseCursor') visuals to different [CursorType](CursorType 'TinyLife.Uis.CursorType') values<br/> |
| [InGameHint](InGameHint 'TinyLife.Uis.InGameHint') | An in-game hint is a tutorial notification that can display with a given [Condition](InGameHint#TinyLife_Uis_InGameHint_Condition 'TinyLife.Uis.InGameHint.Condition'), or that can be caused to be displayed manually using [Display()](InGameHint#TinyLife_Uis_InGameHint_Display() 'TinyLife.Uis.InGameHint.Display()').<br/>Each in-game hint is only displayed once, unless the list of displayed hints is reset in the [Options](Options 'TinyLife.Options').<br/> |
| [Notifications](Notifications 'TinyLife.Uis.Notifications') | This class holds information about the current and past notifications that are displayed in the top center of the screen.<br/>To create custom notifications, use [Add(MapObject, string, NotifType)](Notifications#TinyLife_Uis_Notifications_Add(TinyLife_Objects_MapObject_string_TinyLife_Uis_NotifType) 'TinyLife.Uis.Notifications.Add(TinyLife.Objects.MapObject, string, TinyLife.Uis.NotifType)') or [Add(TextureRegion, string, NotifType)](Notifications#TinyLife_Uis_Notifications_Add(MLEM_Textures_TextureRegion_string_TinyLife_Uis_NotifType) 'TinyLife.Uis.Notifications.Add(MLEM.Textures.TextureRegion, string, TinyLife.Uis.NotifType)').<br/> |

| Enums | |
| :--- | :--- |
| [CursorType](CursorType 'TinyLife.Uis.CursorType') | An enumeration that defines types of cursor graphics that can be set using [SetCursor(CursorType)](Cursor#TinyLife_Uis_Cursor_SetCursor(TinyLife_Uis_CursorType) 'TinyLife.Uis.Cursor.SetCursor(TinyLife.Uis.CursorType)') |
| [NotifType](NotifType 'TinyLife.Uis.NotifType') | An enumeration that represents a type that a [Notifications](Notifications 'TinyLife.Uis.Notifications') panel can have.<br/>The notification type mainly changes the color that its panel is displayed with.<br/> |

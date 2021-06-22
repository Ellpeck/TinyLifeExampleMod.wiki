#### [Tiny Life](Home 'Home')
### [TinyLife.Uis](TinyLife_Uis 'TinyLife.Uis')
## Notifications Class
This class holds information about the current and past notifications that are displayed in the top center of the screen.  
To create custom notifications, use [Add(MapObject, string, NotifType)](Notifications#TinyLife_Uis_Notifications_Add(TinyLife_Objects_MapObject_string_TinyLife_Uis_NotifType) 'TinyLife.Uis.Notifications.Add(TinyLife.Objects.MapObject, string, TinyLife.Uis.NotifType)') or [Add(TextureRegion, string, NotifType)](Notifications#TinyLife_Uis_Notifications_Add(MLEM_Textures_TextureRegion_string_TinyLife_Uis_NotifType) 'TinyLife.Uis.Notifications.Add(MLEM.Textures.TextureRegion, string, TinyLife.Uis.NotifType)').  
```csharp
public static class Notifications
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Notifications  
### Methods
<a name='TinyLife_Uis_Notifications_Add(MLEM_Textures_TextureRegion_string_TinyLife_Uis_NotifType)'></a>
## Notifications.Add(TextureRegion, string, NotifType) Method
Adds a new notification related to nothing.  
The passed icon is displayed instead of an object.  
```csharp
public static void Add(MLEM.Textures.TextureRegion icon, string content, TinyLife.Uis.NotifType type=TinyLife.Uis.NotifType.Info);
```
#### Parameters
<a name='TinyLife_Uis_Notifications_Add(MLEM_Textures_TextureRegion_string_TinyLife_Uis_NotifType)_icon'></a>
`icon` [MLEM.Textures.TextureRegion](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Textures.TextureRegion 'MLEM.Textures.TextureRegion')  
The icon that should be displayed in the notification
  
<a name='TinyLife_Uis_Notifications_Add(MLEM_Textures_TextureRegion_string_TinyLife_Uis_NotifType)_content'></a>
`content` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The content of the notification. Should be localized using [Localization](Localization 'TinyLife.Localization')
  
<a name='TinyLife_Uis_Notifications_Add(MLEM_Textures_TextureRegion_string_TinyLife_Uis_NotifType)_type'></a>
`type` [NotifType](NotifType 'TinyLife.Uis.NotifType')  
The type that this notification should have, which determines the color of its background
  
  
<a name='TinyLife_Uis_Notifications_Add(TinyLife_Objects_MapObject_string_TinyLife_Uis_NotifType)'></a>
## Notifications.Add(MapObject, string, NotifType) Method
Adds a new notification related to the given map object.  
The passed object is also the one that will be displayed in the notification.  
```csharp
public static void Add(TinyLife.Objects.MapObject obj, string content, TinyLife.Uis.NotifType type=TinyLife.Uis.NotifType.Info);
```
#### Parameters
<a name='TinyLife_Uis_Notifications_Add(TinyLife_Objects_MapObject_string_TinyLife_Uis_NotifType)_obj'></a>
`obj` [MapObject](MapObject 'TinyLife.Objects.MapObject')  
The map object that this notification relates to
  
<a name='TinyLife_Uis_Notifications_Add(TinyLife_Objects_MapObject_string_TinyLife_Uis_NotifType)_content'></a>
`content` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
The content of the notification. Should be localized using [Localization](Localization 'TinyLife.Localization')
  
<a name='TinyLife_Uis_Notifications_Add(TinyLife_Objects_MapObject_string_TinyLife_Uis_NotifType)_type'></a>
`type` [NotifType](NotifType 'TinyLife.Uis.NotifType')  
The type that this notification should have, which determines the color of its background
  
  

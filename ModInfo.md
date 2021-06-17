#### [Tiny Life](Home 'Home')
### [TinyLife.Mods](TinyLife_Mods 'TinyLife.Mods')
## ModInfo Class
A mod info is a set of properties that every [Mod](ModInfo#TinyLife_Mods_ModInfo_Mod 'TinyLife.Mods.ModInfo.Mod') instance is assigned  
```csharp
public class ModInfo :
System.IDisposable
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; ModInfo  

Implements [System.IDisposable](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable 'System.IDisposable')  
### Fields
<a name='TinyLife_Mods_ModInfo_Content'></a>
## ModInfo.Content Field
A [MLEM.Data.Content.RawContentManager](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.Content.RawContentManager 'MLEM.Data.Content.RawContentManager') that this mod can use to load its content.  
This content manager's base directory automatically points to the mod's Content folder.  
```csharp
public readonly RawContentManager Content;
```
#### Field Value
[MLEM.Data.Content.RawContentManager](https://docs.microsoft.com/en-us/dotnet/api/MLEM.Data.Content.RawContentManager 'MLEM.Data.Content.RawContentManager')
  
<a name='TinyLife_Mods_ModInfo_Id'></a>
## ModInfo.Id Field
The id of the mod, which is based on the [Mod](ModInfo#TinyLife_Mods_ModInfo_Mod 'TinyLife.Mods.ModInfo.Mod')'s class name  
```csharp
public readonly string Id;
```
#### Field Value
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')
  
<a name='TinyLife_Mods_ModInfo_Logger'></a>
## ModInfo.Logger Field
The [Logger](ModInfo#TinyLife_Mods_ModInfo_Logger 'TinyLife.Mods.ModInfo.Logger') that this mod can use to log information about itself.  
By default, this logger has the same sinks as the game's logger.  
```csharp
public readonly Logger Logger;
```
#### Field Value
[ExtremelySimpleLogger.Logger](https://docs.microsoft.com/en-us/dotnet/api/ExtremelySimpleLogger.Logger 'ExtremelySimpleLogger.Logger')
  
<a name='TinyLife_Mods_ModInfo_Mod'></a>
## ModInfo.Mod Field
The actual mod instance  
```csharp
public readonly Mod Mod;
```
#### Field Value
[Mod](Mod 'TinyLife.Mods.Mod')
  
### Methods
<a name='TinyLife_Mods_ModInfo_~ModInfo()'></a>
## ModInfo.~ModInfo() Method
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
```csharp
~ModInfo();
```
  
<a name='TinyLife_Mods_ModInfo_Dispose()'></a>
## ModInfo.Dispose() Method
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
```csharp
public void Dispose();
```

Implements [Dispose()](https://docs.microsoft.com/en-us/dotnet/api/System.IDisposable.Dispose 'System.IDisposable.Dispose')  
  

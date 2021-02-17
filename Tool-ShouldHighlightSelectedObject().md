#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Tools](./TinyLife-Tools.md 'TinyLife.Tools').[Tool](./Tool.md 'TinyLife.Tools.Tool')
## Tool.ShouldHighlightSelectedObject() Method
Whether or not the [SelectedObject](./Tool-SelectedObject.md 'TinyLife.Tools.Tool.SelectedObject') should currently have a white highlight around it.  
This method defaults to return true if [IsMouseOnUi()](./GameImpl-IsMouseOnUi().md 'TinyLife.GameImpl.IsMouseOnUi()') is false.  
```csharp
public virtual bool ShouldHighlightSelectedObject();
```
#### Returns
[System.Boolean](https://docs.microsoft.com/en-us/dotnet/api/System.Boolean 'System.Boolean')  
Whether or not the selected object should be highlighted  

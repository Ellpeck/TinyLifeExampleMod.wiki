#### [Tiny Life](Home 'Home')
### [TinyLife.Utilities](TinyLife-Utilities 'TinyLife.Utilities').[Extensions](Extensions 'TinyLife.Utilities.Extensions')
## Extensions.GetOpposite(TinyLife.GenealogyType) Method
Returns the opposite of the given [GenealogyType](GenealogyType 'TinyLife.GenealogyType').  
The "opposite" is the relationship that the other partner of this [GenealogyType](GenealogyType 'TinyLife.GenealogyType') will have.  
For example, the opposite of [Parent](GenealogyType#GenealogyType-Parent 'TinyLife.GenealogyType.Parent') is [Child](GenealogyType#GenealogyType-Child 'TinyLife.GenealogyType.Child') and vice versa.  
```csharp
public static TinyLife.GenealogyType GetOpposite(this TinyLife.GenealogyType type);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-GetOpposite(TinyLife-GenealogyType)-type'></a>
`type` [GenealogyType](GenealogyType 'TinyLife.GenealogyType')  
The genealogy type  
  
#### Returns
[GenealogyType](GenealogyType 'TinyLife.GenealogyType')  
The genealogy type's opposite  

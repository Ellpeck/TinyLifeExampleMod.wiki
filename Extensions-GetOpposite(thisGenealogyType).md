#### [Tiny Life](./Home.md 'Home')
### [TinyLife.Utilities](./TinyLife-Utilities.md 'TinyLife.Utilities').[Extensions](./Extensions.md 'TinyLife.Utilities.Extensions')
## Extensions.GetOpposite(TinyLife.GenealogyType) Method
Returns the opposite of the given [GenealogyType](./GenealogyType.md 'TinyLife.GenealogyType').  
The "opposite" is the relationship that the other partner of this [GenealogyType](./GenealogyType.md 'TinyLife.GenealogyType') will have.  
For example, the opposite of [Parent](./GenealogyType.md#GenealogyType-Parent 'TinyLife.GenealogyType.Parent') is [Child](./GenealogyType.md#GenealogyType-Child 'TinyLife.GenealogyType.Child') and vice versa.  
```csharp
public static TinyLife.GenealogyType GetOpposite(this TinyLife.GenealogyType type);
```
#### Parameters
<a name='TinyLife-Utilities-Extensions-GetOpposite(TinyLife-GenealogyType)-type'></a>
`type` [GenealogyType](./GenealogyType.md 'TinyLife.GenealogyType')  
The genealogy type  
  
#### Returns
[GenealogyType](./GenealogyType.md 'TinyLife.GenealogyType')  
The genealogy type's opposite  

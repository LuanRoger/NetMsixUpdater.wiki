# Welcome to the NetMsixUpdater wiki!
NetMsixUpdater is a library that allows complete and integrated updates for .msix installers with full control within the code.

### Use Example
```yaml
version: 0.6.9.0
url: https://github.com/LuanRoger/ProjectBook/releases/download/v0.6.9-beta/ProjectBook.Pakage_0.6.9.0_AnyCPU.msix
extension: .msix
changelog: https://github.com/LuanRoger/ProjectBook/releases/tag/v0.6.9-beta
mandatory: false
```
> Yaml info file
```csharp
MsixUpdater msixUpdater = new(Assembly.GetExecutingAssembly(), Consts.YAML_PATH);
msixUpdater.Build();

UpdateExtension.OnDownlaodComplete += (_) =>
{
    Debug.WriteLine("Done.");
};

msixUpdater.DownlaodUpdate(Consts.MSIX_OUTPUT);
```
> C# code to only download update

***

## Wiki sections
1. [Instalation](https://github.com/LuanRoger/NetMsixUpdater/wiki/2.-Instalation)
2. [Yaml Model](https://github.com/LuanRoger/NetMsixUpdater/wiki/3.-Yaml-Model)
3. [MsixUpdater](https://github.com/LuanRoger/NetMsixUpdater/wiki/4.-MsixUpdater)

### See also in [NuGet](https://www.nuget.org/packages/NetMsixUpdater)
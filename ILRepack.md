# What is ILRepack?

# Compile

* **Merge all assemblies from .\build\output directory into single executable**
```csharp
private ITask Merge()
{
    return ILRepack.Merge(parameters =>
    {
        parameters.Output = FileSystem.Files.Relative("build\\merge\\bob.exe");
        parameters.Primary = FileSystem.Files.Match("build\\output\\bob.exe");
        parameters.Assemblies = FileSystem.Files.Match("build\\output\\*.dll");
    });
}
```
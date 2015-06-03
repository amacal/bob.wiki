# What is NuGet?

# Install

* **Install NUnit.Runners package**
```csharp
private ITask Restore()
{
    return NuGet.Install(parameters =>
    {
        parameters.Package = NuGet.Repository.Get("NUnit.Runners");
    });
}
```

* **Install NUnit.Runners package into .\build\packages directory**
```csharp
private ITask Restore()
{
    return NuGet.Install(parameters =>
    {
        parameters.Package = NuGet.Repository.Get("NUnit.Runners");
        parameters.Output = FileSystem.Directories.Relative("build\\packages");
    });
}
```
# Restore

* **Restore all packages**
```csharp
private ITask Restore()
{
    return NuGet.Restore();
}
```

* **Restore all packages in the solution**
```csharp
private ITask Restore()
{
    return NuGet.Restore(parameters =>
    {
        parameters.Solution = FileSystem.Files.Match("*.sln");
    });
}
```

* **Restore all packages in the solution**
```csharp
private IEnumerable<ITask> Restore()
{
    foreach (var solution in FileSystem.Files.Match("*.sln"))
    {
        yield return NuGet.Restore(parameters =>
        {
            parameters.Solution = solution;
        });
    }
}
```

* **Restore all packages using downloaded version of the NuGet.exe**
```csharp
private ITask Restore()
{
    return NuGet.Restore(parameters =>
    {
        parameters.Path = NuGet.Path.Online();
    });
}
```

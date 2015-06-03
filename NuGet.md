# What is NuGet?

# Restore

* **Restore all packages**
```csharp
private ITask Restore()
{
    NuGet.Restore();
}
```

* **Restore all packages in the solution**
```csharp
private ITask Restore()
{
    NuGet.Restore(parameters =>
    {
        parameters.Solution = FileSystem.Files.Match("*.sln");
    });
}
```

* **Restore all packages in the solution**
```csharp
private ITask Restore()
{
    foreach (var solution in FileSystem.Files.Match("*.sln"))
    {
        NuGet.Restore(parameters =>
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
    NuGet.Restore(parameters =>
    {
        parameters.Path = NuGet.Path.Online();
    });
}
```

# What is NuGet?

# Install

* **Install NUnit.Runners package**
```csharp
private ITask Install()
{
    return NuGet.Install(parameters =>
    {
        parameters.Package = NuGet.Repository.Get("NUnit.Runners");
    });
}
```

* **Install NUnit.Runners package into .\build\packages directory**
```csharp
private ITask Install()
{
    return NuGet.Install(parameters =>
    {
        parameters.Package = NuGet.Repository.Get("NUnit.Runners");
        parameters.Output = FileSystem.Directories.Relative("build\\packages");
    });
}
```

# Pack

* **Create a package using existing .nuspec and put it into build directory**
```csharp
private ITask Pack()
{
    return NuGet.Package(parameters =>
    {
        parameters.Specification = NuGet.Specification.Template("*.nuspec");
        parameters.Output = FileSystem.Directories.Relative("build");
    });
}
```

* **Create a package from scratch using inline syntax**
```csharp
private ITask Pack()
{
    return NuGet.Package(parameters =>
    {
        parameters.Specification = NuGet.Specification.Inline(package =>
        {
            package.Id = "Bob";
            package.Version = "0.1.0-dev1";
            package.Authors = "Adrian Macal";
            package.Description = "C# based build automation system";
            package.Files["tools"] = FileSystem.Files.Match("build\\merge\\bob.exe");
        });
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

# What is MsBuild?

# Compile

* **Compile default solution**
```csharp
private ITask Compile()
{
    return MsBuild.Compile();
}
```

* **Compile default solution into .\build\output directory**
```csharp
private ITask Compile()
{
    return MsBuild.Compile(parameters =>
    {
        parameters.Output = FileSystem.Directories.Relative("build\\output");
    });
}
```

* **Compile all solutions**
```csharp
private IEnumerable<ITask> Compile()
{
    foreach (var solution in FileSystem.Files.Match("*.sln"))
    {
        yield return MsBuild.Compile(parameters =>
        {
            parameters.Solution = solution;
        });
    }
}
```
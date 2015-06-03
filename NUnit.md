# What is NUnit?

# Execute

* **Execute tests from all tests aassemblies in .\build\output directory**
```csharp
private ITask Compile()
{
    return NUnit.Execute(parameters =>
    {
        parameters.Assemblies = FileSystem.Files.Match("build\\output\\*.Tests.dll");
    });
}
```

* **Execute all tests and write xml report in .\build\nunit-console.xml file**
```csharp
private ITask Compile()
{
    return NUnit.Execute(parameters =>
    {
        parameters.Assemblies = FileSystem.Files.Match("**.Tests.dll");
        parameters.XmlResult = FileSystem.Files.Relative("build\\nunit-console.xml");
    });
}
```

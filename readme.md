# Test Utility

[![Build](https://github.com/messerli-informatik-ag/test-utility/workflows/Build/badge.svg)](https://github.com/messerli-informatik-ag/test-utility/actions?query=workflow%3ABuild)
[![NuGet](https://img.shields.io/nuget/v/Messerli.Test.Utility.svg)](https://www.nuget.org/packages/Messerli.Test.Utility/)

A small class library that removes boilerplate from test setups in projects using
[xUnit], [Autofac] and [Moq].

It helps with three recurring tasks:

- **Verifying your dependency injection setup**: xUnit data attributes that feed every type
  that should be resolvable from your Autofac container into a theory, so a forgotten
  registration fails a test instead of failing at runtime.
- **Registering mocks**: one-line `RegisterMock<T>()` extensions for Autofac's `ContainerBuilder`
  and the `ModuleBuilder` of [Messerli.CompositionRoot].
- **Tests that touch the file system**: a disposable temporary directory that is populated
  with your test files and cleaned up afterwards.

## Installation

```sh
dotnet add package Messerli.Test.Utility
```

The package targets .NET 8, .NET 9 and .NET Standard 2.0 / 2.1. The data attributes are built for xUnit v2.

## Usage

### Testing that everything can be resolved from the container

`[TypesThatNeedToBeImplementedInAssemblyData]` provides every type in an assembly that needs
an implementation as theory data. Resolving each of them from your container proves that nothing
was forgotten in the composition root:

```csharp
using System;
using Autofac;
using Messerli.CompositionRoot;
using Messerli.Test.Utility;
using Xunit;

public sealed class CompositionRootTest : IDisposable
{
    private readonly IContainer _container = CreateContainer();

    public static IContainer CreateContainer()
        => new CompositionRootBuilder()
            .RegisterModule<MyApplicationModule>()
            .Build();

    [Theory]
    [TypesThatNeedToBeImplementedInAssemblyData("MyApplication")]
    [ExcludedTypes(typeof(IImplementedByThePluginHost))]
    public void TypesThatNeedToBeImplementedCanBeResolved(Type type)
        => _container.Resolve(type);

    [Theory]
    [TypesRegisteredInContainerData(nameof(CreateContainer))]
    public void RegisteredTypesCanBeResolved(Type type)
        => _container.Resolve(type);

    public void Dispose() => _container.Dispose();
}
```

Each type shows up as its own test case, so the test explorer tells you exactly which type is missing.

| Attribute | Provides |
| --- | --- |
| `[TypesThatNeedToBeImplementedInAssemblyData("AssemblyName")]` | All delegates, abstract classes and non-empty interfaces of the given assembly. Generic types, static classes and marker interfaces are skipped. Only public types are included unless `IncludeInternal = true` is set. |
| `[TypesRegisteredInContainerData(nameof(CreateContainer))]` | All types registered in the container returned by the named method. The method must be `public static`, take no parameters and return an `IContainer`. Keyed and named registrations are ignored. |
| `[ExcludedTypes(typeof(IFoo), typeof(IBar))]` | Removes types from the data of either attribute above. Can be applied multiple times. |

If you need the list of registered types outside of a theory, use the extension method
`GetRegisteredTypes()` on Autofac's `IComponentContext`.

### Registering mocks

`RegisterMock` registers a Moq mock as the implementation of a service, either a default mock
or one you have set up yourself:

```csharp
var clock = new Mock<IClock>();
clock.Setup(c => c.Now).Returns(new DateTime(2020, 1, 1));

var builder = new ContainerBuilder();
builder.RegisterMock<ILogger>();   // registers Mock.Of<ILogger>()
builder.RegisterMock(clock);       // registers clock.Object as IClock
builder.RegisterType<Greeter>();

using var container = builder.Build();
var greeter = container.Resolve<Greeter>();
```

The same two overloads exist for the `ModuleBuilder` of [Messerli.CompositionRoot]:

```csharp
var module = new ModuleBuilder()
    .RegisterMock<ILogger>()
    .RegisterMock(clock)
    .Build();
```

### Test files in a temporary directory

`TestEnvironmentProvider` creates a unique temporary directory, copies the requested test files
into it and deletes the directory (including read-only files) when it is disposed.

Test files are looked up in a `Resources` directory next to the test assembly, so make sure they
are copied to the output directory:

```xml
<ItemGroup>
    <Content Include="Resources\**" CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

```csharp
[Fact]
public void ReadsSettingsFromFile()
{
    using var testEnvironment = new TestEnvironmentBuilder()
        .AddTestFile(TestFile.Create("settings.json"))
        .AddTestFile(TestFile.Create("data/customers.csv"))
        .Build();

    var settingsPath = Path.Combine(testEnvironment.RootDirectory, "settings.json");

    var settings = new SettingsReader().Read(settingsPath);

    Assert.Equal("expected", settings.Value);
}
```

- `TestFile.Create("data/customers.csv")` copies `Resources/data/customers.csv` to the same
  relative path in the temporary directory. Subdirectories are created as needed.
- `new TestFile(sourceFilePath, relativeFilePath)` lets the destination path differ from the source path.
- `TestFile.Create(assembly, relativeFilePath)` copies the file of an assembly into the test environment.
- `new TestEnvironmentProvider()` gives you an empty temporary directory.

## Changelog

See [changelog.md](changelog.md).

## License

Licensed under either the [MIT license](license_mit.txt) or the [Apache License 2.0](license_apache.txt), at your option.

[xUnit]: https://xunit.net/
[Autofac]: https://autofac.org/
[Moq]: https://github.com/devlooped/moq
[Messerli.CompositionRoot]: https://www.nuget.org/packages/Messerli.CompositionRoot/

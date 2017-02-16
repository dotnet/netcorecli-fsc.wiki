
Info about .NET Core Sdk, for project/library maintainers

# Packages

- use [FSharp.Core](https://www.nuget.org/packages/FSharp.Core) 4.1.0 package, who contains all profiles (netstandard,net40,pcls)
- dont use [Microsoft.FSharp.Core.netcore](https://www.nuget.org/packages/Microsoft.FSharp.Core.netcore) package

# Examples:

Some [example projects](https://github.com/dotnet/netcorecli-fsc/tree/master/examples/rc4)

Migration from project.json -> rc4 fsproj [[How-to-migrate-preview2-projects-to-rc4]]

# Add templates to `dotnet new`

Starting from .NET Core Sdk rc4, the template engine behind `dotnet new` is the .NET Core Template Engine

Info about that (how to use, add new templates, examples) can be found in

- https://github.com/dotnet/templating

# F\# and the .NET Core working together.

The .NET Core SDK it's language agnostic, so all tutorials should work with F# too.

There is also an useful [Getting started with F# tutorial](https://docs.microsoft.com/en-us/dotnet/articles/fsharp/tutorials/getting-started/getting-started-command-line)

Current working (stable) versions:

|               | Version                    | dotnet --version        | Notes                            |
|---------------|----------------------------|-------------------------|----------------------------------|
| .NET Core SDK | [preview2](https://www.microsoft.com/net/download/core#LTS) | `1.0.0-preview2-003156` | .NET Core 1.0, LTS, project.json |
| .NET Core SDK | [rc3](https://www.microsoft.com/net/download/core), the Visual Studio 2017 Tools (RC 3) links      | `1.0.0-rc3-004530`      | .NET Core 1.0/1.1, msbuild based |

For notes/more info:

- see [[.NET Core SDK rc3 page|.NET-Core-SDK-rc3]] for msbuild based
- see [[.NET Core SDK preview2 page|.NET-Core-SDK-preview2]] for project.json based

Supported OS: same as .NET Core SDK (win/osx/ubuntu/docker/etc), see [download page](https://www.microsoft.com/net/download#core)

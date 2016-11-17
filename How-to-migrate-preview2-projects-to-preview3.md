The `dotnet-migrate` is the sdk tool to convert `preview2` projects (`project.json`/`xproj`) to `preview3` (msbuild based)

It's invoked like `dotnet migrate` in the project directory

The `dotnet-migrate` doesnt support F# **yet**.

It's just not implemented yet, see [dotnet/netcorecli-fsc#38](https://github.com/dotnet/netcorecli-fsc/issues/38). It's `up-for-grab` (nice for new contributors) if someone want to fix that.

As workaround:

1. Normalize F# as C# (see [diff](https://github.com/enricosada/preview3-fsharp-dotnet-migrate/commit/2b4708a40c7ea159f00e709affbd754cfbd53c08?diff=unified))
    - In `project.json` remove `"compilerName": "fsc",`
    - Make sure the `dotnet-compile-fsc` version is `"dotnet-compile-fsc":"1.0.0-preview2-020000"` (NOTE not `-*` but `-020000`)
3. `dotnet migrate` it! 
    - same bugs/limitations of C#, so report these to [https://github.com/dotnet/cli/issues](https://github.com/dotnet/cli/issues)
3. Rename the created `{yourproject}.csproj` in `{yourproject}.fsproj`
4. Normalize C# `.csproj` as F# `.fsproj` (see [diff](https://github.com/enricosada/preview3-fsharp-dotnet-migrate/commit/6ecd7930c5e77d64a14ac30f1d8f96729dbfc66d?diff=unified))
    - Add `FSharp.NET.Sdk` package (the F# msbuild integration)

        ```xml
        <ItemGroup>
            <PackageReference Include="FSharp.NET.Sdk">
            <Version>1.0.0-alpha-*</Version>
            <PrivateAssets>All</PrivateAssets>
            </PackageReference>
        </ItemGroup>
        ``` 
    - Remove the wildcard include of `.cs` files

        ```xml
        <Compile Include="**\*.cs" Exclude="bin\**;obj\**;**\*.xproj;packages\**" />
        ```
    - Replace 

        ```xml
        <Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" />
        ```
        with

        ```xml
        <Import Project="$(MSBuildToolsPath)\Microsoft.Common.targets" />
        ```

That's it. As usual now:

- `dotnet restore`
- `dotnet build`
- `dotnet run`

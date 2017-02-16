Short term:

1. ~~sdk package~~
2. use fsharp.core package
3. use FscTask instead of dotnet-compile-fsc. fsc as netcoreapp

## ITERATION 1 - sdk package

**NOTE: skipped, because not mandatory, so less diff to merge**

Cleanup current integration with sdk, asked by dotnet/cli team.
Check that VS bundle that sdk too, not only .NET COre Sdk. Otherwise VS cannot open new fsproj at all

### replace FSharp.Sdk

Why? dotnet/cli team asked for it

**NOTE**: breaking change for fsproj
          HOW-TO-UPGRADE: rename `FSharp.NET.Sdk` -> `FSharp.Sdk` in Sdk attribute

- [x] new `Fsharp.Sdk` package
- [ ] update dotnet/cli build
- [ ] update templates in dotnet/templating
- [ ] update pinned version of templates in dotnet/cli
- [ ] add release note for MS blog: breaking change

### Artifacts

- [x] new `FSharp.Sdk` package
- [ ] wiki docs for next rc
- [ ] updated templates




## ITERATION 2 - use FSharp.Core

### replace MS.FSharp.Core.netcore with FSharp.Core

Why? madness otherwise.

- [x] todo add signed assemblies net40/netstandard in fsharp/fsharp [ref fsharp/fsharp#659](https://github.com/fsharp/fsharp/issues/659)
- [X] package `FSharp.Core` 4.1.0 [ref fsharp/fsharp#664](https://github.com/fsharp/fsharp/issues/664)
- [ ] lower netstandard version 1.6 requirement (or do that in fsharp.core rc2)
- [x] updated templates
- [ ] add release note for MS blog: use `FSharp.Core` nupkg for netcore, the old is deprecated

### Artifacts

- [x] release `FSharp.Core` 4.1.0
- [x] updated templates




## ITERATION 3 - use msbuild task for build

### new FscTask based fsproj

Why? remove `dotnet-compile-fsc` (has cons), use normal `FscTask`
package fsc as framework depended app in `FSharp.Compiler.Tools`

**NOTE**: No more `dotnet-compile-fsc.rsp` (used by IDEs to initialize FCS). 
          Need short and long term replacement.
          short term -> write dotnet-compile-fsc anyway

- [x] add signed asseblies of fsc net40/netcore in fsharp/fsharp [fsharp/fsharp#663](https://github.com/fsharp/fsharp/issues/663)
- [x] .props file and good package layout [fsharp/fsharp#663](https://github.com/fsharp/fsharp/issues/663)
- [x] package `FSharp.Compiler.Tools` 4.1.0-rc1 [fsharp/fsharp#664](https://github.com/fsharp/fsharp/issues/664)
- [x] rework https://github.com/dotnet/netcorecli-fsc/pull/61 using `FSharp.Compiler.Tools`
- [x] release as `FSharp.NET.Sdk` 1.0.0 package
- [x] updated templates


### Artifacts

- [x] release `FSharp.Compiler.Tools` 4.1.0
- [x] release `FSharp.NET.Sdk` 1.0.0 package
- [x] updated templates (remove dotnet-compile-fsc)

This is a toy project to get familiar with .NET and ClojureCLR.

## Notes for Clojure JVM folks
* A .NET assembly is usually akin to a skinny Jar file.
* A DLL, AKA an assembly, is in the spirit of JVM bytecode, in that
  it is usable by a system that has the .NET runtime.
* .NET aims to keep backwards compatability as new versions are rolled out.
  However, by default an assembly built with Framework 9 won't run with
  Framework 10. You can make it work if you `export DOTNET_ROLL_FORWARD=LatestMajor`
  in your shell.
* ClojureCLR files have a `.cljr` suffix
* In a `.cljc` file the CLR branch is specified via `:cljr`
* nuget.org is the maven.org equivalent
* nuget local cache is at `~/.nuget` similar to maven's `~/.m2`
* A `.csproj` file is like a maven file for Java projects.
  - `<PackageReference>` points to code hosted on nuget.org
* `dotnet restore` downloads and links NuGet libraries. If something goes haywire, this can be run to see if it fixes things
* Properties have backing methods so can do `(map AssemblyName/.get_Name)` to access the `Name` property

```clj
(->> (.GetAssemblies (AppDomain/CurrentDomain))
     (map Assembly/.GetName)
     (map AssemblyName/.get_Name))
```

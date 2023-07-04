# Introduction

One important component to making DrillSergeant easy to use is providing a consistent fluent API for chaining verb steps together when defining a behavior.  To make this possible, the library makes use of [extension methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods).  Since there are a large number of permutations for both sync/async verbs (26 total), DrillSergeant makes use of code generation to automatically generate them.

During the build process a generator located in the `DrillSergeant.Generators` library will be invoked and look for verb groups to add.  These verb groups are located in the [VerbDefinitions.txt](https://github.com/bitcobblers/DrillSergeant/blob/main/src/DrillSergeant/VerbDefinitions.txt) and follow the convention of: `group:verb1[,verb2,...]`

There are two verb groups defined by default, GWT and AAA:
```
GWT:Given,When,Then,And,But
AAA:Arrange,Act,Assert
```

To add additional built-in groups, simply update this file and rebuild the project.

## Caveats to Code Generation
Because code generation is run inline with the build process, anything generated will become part of the compiled binary.  However, because there's no source being generated ahead of time, the DrillSergeant library will _not_ be able to access anything generated.  Also, because Visual Studio uses multiple levels of caching for intellisense support, it's possible that changes to the code generation may not appear in intellisense unless Visual Studio is restarted.  Note that even though intellisense will report errors, the projects will still continue to build and run as they should.
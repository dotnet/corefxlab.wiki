# System.Text.Formatting

System.Text.Formatting APIs are similar to the existing StringBuilder and TextWriter APIs. They are designed to format values into text streams and to build complex strings. But these APIs are optimized for creating text for the Web. They do formatting with minimum GC heap allocations (1/6 of allocations in some scenarios) and can format directly to UTF8 streams. This can result in significant performance wins for software that does a lot of text 

This package is now available as a nugget package. See https://www.myget.org/feed/netcore-package-prototyping/package/nuget/System.Text.Formatting

See more at https://github.com/dotnet/corefxlab/wiki/System.Text.Formatting

# Writing Console Applications for the .NET Core
See more at https://github.com/dotnet/corefxlab/wiki/.NET-Core-Console

The primary interfaces is `IFileProvider`. Through `IFileProvider`, we can access a logical file system with help of IDirectoryContents and IFileInfo.

`IFileProvider` abstracts an underline storage into the logical *file system*. ASP.NET Core provides 3 implementations:
* [PhysicalFileProvider](PhysicalFileProvider)
* ManifestEmbbeddedFileProvider
* CompositeFileProvider. 

It traverse the file system with `GetDirectoryContents` and `GetFileInfo` methods, which return either `IDirectoryContents` or `IFileInfo` for accessing it contents.


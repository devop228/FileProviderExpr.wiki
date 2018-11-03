The primary interfaces is IFileProvider. Through IFileProvider, we can access the file system with help of IDirectoryContents and IFileInfo.

`IFileProvider` abstracts an underline storage into the logical *file system*. ASP.NET Core provides 3 implementations PhysicalFileProvider, ManifestEmbbeddedFileProvider and CompositeFileProvider. It traverse the file system with `GetDirectoryContents` and `GetFileInfo` methods. 

### PhysicalFileProvider

PhysicalFileProvider is constructed with a path to a directory in the underline file system (physical file system), this directory is the root of the scope of this PhysicalFileProvider object. Any attempt of accessing outside of the scope fails with singleton instances `NotFoundDirectoryContents` or `NotFoundFileInfo`. 

> 📝 The implementation uses `PathUtils.PathNavigatesAboveRoot`[<sup>src</sup>](https://github.com/aspnet/FileSystem/blob/da45fac2e6059b9cadf6b5b28313e22df9f51de1/src/FS.Physical/PhysicalFileProvider.cs#L196).

The root path must satisfy the following conditions:
* MUST NOT be null or empty
* Must be an absolute path
* Must exist in the physical file system



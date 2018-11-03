The primary interfaces is IFileProvider. Through IFileProvider, we can access the file system with help of IDirectoryContents and IFileInfo.

`IFileProvider` abstracts an underline storage into the logical *file system*. ASP.NET Core provides 3 implementations PhysicalFileProvider, ManifestEmbbeddedFileProvider and CompositeFileProvider. It traverse the file system with `GetDirectoryContents` and `GetFileInfo` methods. 

### PhysicalFileProvider

PhysicalFileProvider is constructed with a path to a directory in the underline file system (physical file system), this directory is the root of the scope of this PhysicalFileProvider object. Any attempt of accessing outside of the scope fails with singleton instances `NotFoundDirectoryContents` or `NotFoundFileInfo`. 

> The implementation uses `PathUtils.PathNavigatesAboveRoot`[<sup>src</sup>](https://github.com/aspnet/FileSystem/blob/da45fac2e6059b9cadf6b5b28313e22df9f51de1/src/FS.Physical/PhysicalFileProvider.cs#L196).

The root path must satisfy the following conditions:
* MUST NOT be null or empty
* Must be an absolute path
* Must exist in the physical file system

> Until release 2.1.1, passing a non-exist root path to the constructor throws an <br/> `ArugmentException` This is in contrast to the expected `DirectoryNotFoundException`. <br/>This is a bug that a PhysicalFileWatcher is created[<sup>src</sup>](https://github.com/aspnet/FileSystem/blob/7923b2c69fbf51e160f46d48f80f14e6742e0ab4/src/FS.Physical/PhysicalFileProvider.cs#L44) during the construction which throws<br/>a `ArgumentException` when a path doesn't exist. The bug is to be fixed in release v2.2.0.

Once a PhysicalFileProvider is created, we can use its methods `GetDirectoryContents` and `GetFileInfo` to retrieve information of a given directory or file. If the requested file or directory does not satisfy the conditions below, then an object of `NotFoundDirectoryContents` or `NotFoundFileInfo` is returned.
* MUST be not null and valid path
* MUST be relative to the root directory
* MUST be under the root directory

If it is a directory:
* MUST exist

If it is a file:
* MUST NOT be excluded during construction


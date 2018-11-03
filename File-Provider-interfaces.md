The primary interfaces is IFileProvider. Through IFileProvider, we can access the file system with help of IDirectoryContents and IFileInfo.

`IFileProvider` abstracts an underline storage into the logical *file system*. ASP.NET Core provides 3 implementations PhysicalFileProvider, ManifestEmbbeddedFileProvider and CompositeFileProvider. It traverse the file system with `GetDirectoryContents` and `GetFileInfo` methods. 

### PhysicalFileProvider

PhysicalFileProvider is constructed with a path to a directory in the underline file system (physical file system), this directory is the root of the scope of this PhysicalFileProvider object. Any attempt of accessing outside of the scope fails with singleton instances `NotFoundDirectoryContents` or `NotFoundFileInfo`. 

> The implementation uses `PathUtils.PathNavigatesAboveRoot`[<sup>src</sup>](https://github.com/aspnet/FileSystem/blob/da45fac2e6059b9cadf6b5b28313e22df9f51de1/src/FS.Physical/PhysicalFileProvider.cs#L196).

The root path must satisfy the following conditions:
* MUST NOT be null or empty
* Must be an absolute path
* Must exist in the physical file system

> Until release 2.1.1, passing a non-exist root path to the constructor throws an <br/> `ArugmentException` This is in contrast to the expected `DirectoryNotFoundException`. <br/>This is a bug that a PhysicalFileWatcher is created[<sup>src</sup>](https://github.com/aspnet/FileSystem/blob/7923b2c69fbf51e160f46d48f80f14e6742e0ab4/src/FS.Physical/PhysicalFileProvider.cs#L44) during the construction which throws<br/>a `ArgumentException` when a path doesn't exist. The bug is to be fixed in release v2.2.0[<sup>src</src>](https://github.com/aspnet/FileSystem/blob/da45fac2e6059b9cadf6b5b28313e22df9f51de1/src/FS.Physical/PhysicalFileProvider.cs#L52).

#### Accessing contents

Once a PhysicalFileProvider is created, we can use its methods `GetDirectoryContents` and `GetFileInfo` to accessa given directory or file. If the requested file or directory does not satisfy the conditions below, then an object of `NotFoundDirectoryContents` or `NotFoundFileInfo` is returned.
* MUST NOT be null or valid path
* MUST be a relative path
* MUST be under the root directory

If it is a directory:
* MUST exist

If it is a file:
* MUST NOT be excluded during construction

#### IDirectoryContents

Implemented by [PhysicalDirectoryContents](https://github.com/aspnet/FileSystem/blob/master/src/FS.Physical/Internal/PhysicalDirectoryContents.cs), it represents contents of a directory. Itself is of type `IEnumerable<IFileInfo>`, which can be enumerated through.

#### IFileInfo

Implemented by [PhysicalFileInfo](https://github.com/aspnet/FileSystem/blob/master/src/FS.Physical/PhysicalFileInfo.cs), it represents a directory or file under the scope of its `IFileProvider` instance. It is supposed to be read only(with only `CreateReadStream` method). 
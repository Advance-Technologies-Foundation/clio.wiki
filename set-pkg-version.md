### Short name
`pkgversion`

### Description
Set a specified package version into descriptor.json by specified package path.

### Synopsis
`clio set-pkg-version <PACKAGE PATH> -v <PACKAGE VERSION>`

### Options
| Option name           | Alias | Description                                     |
|-----------------------|-------|-------------------------------------------------|
| Package path (pos. 0) |       | Path of package folder                          |
| --PackageVersion      | -v    | Package version (Required)                      |

### Examples
Set a specified package version into descriptor.json by specified package path.

`clio set-pkg-version C:/Packages/Base/ -v 7.8.1`

### Short name
`compress`

### Description

`generate-pkg-zip` command compress package into *.gz archive for a directory that contains package folder

### Synopsis
`clio generate-pkg-zip <PACKAGE_NAME>`

### Options

| Option name           | Alias | Description                                     |
|-----------------------|-------|-------------------------------------------------|
| Package name (pos. 0) |       | Name/path of package folder                     |
| --DestinationPath     | -d    | Destination path for result .gz file (Optional) |
| --Packages            | -p    | List of packages                                |

### Examples
Compress package to .gz file if the command runs from the package directory.

`clio generate-pkg-zip`

Compress package to .gz file if the command runs from.

`clio generate-pkg-zip <PACKAGE_NAME>`

compress package to specified .gz file if the command runs from a directory that contains the package.

`clio generate-pkg-zip <PACKAGE_NAME> -d "C:\STORE\<PACKAGE>.gz"`

Compress package from specifying directory to specify .gz file

`clio generate-pkg-zip "C:\DEV\PKG\<PACKAG_NAME>" -d "C:\STORE\<PACKAGE>.gz"`

Compress more than one packages to a single .gz file if the command runs from a directory that contains the package.

`clio generate-pkg-zip -p <PACKAGE_NAME_1>,<PACKAGE_NAME_2>,<PACKAGE_NAME_3>`
        

### Short name
`install`

### Description

`push-pkg` command can be used in CI/CD pipeline or in development when you need to install a package to a web application (website).

### Synopsis
`clio push-pkg <PACKAGE_NAME>`

### Options

| Option name           | Alias | Description                                                      |
|-----------------------|-------|------------------------------------------------------------------|
| Package name (pos. 0) |       | Name/path of package folder or path for .zip or .gz package file |
| --Environment         | -e    | Environment name                                                 |
| --uri                 | -u    | Application URI                                                  |
| --Password            | -p    | User password                                                    |
| --Login               | -l    | User login (administrator permission required)                   |
| --Maintainer          | -m    | Maintainer name                                                  |

### Examples
Install package from a directory you can use the next command: for a non-compressed package in current folder.

`clio push-pkg <PACKAGE_NAME>`
        
Install a package from .gz packages you can use the command

`clio push-pkg package.gz`
        
Install a package from specific .gz packages you can use the command

`clio push-pkg C:\Packages\package.gz`
       
Installation log file specify report path parameter

`clio push-pkg <PACKAGE_NAME> -r log.txt`
        

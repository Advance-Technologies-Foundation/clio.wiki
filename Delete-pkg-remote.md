### Short name
`delete`

### Description

`delete-pkg-remote` command can be used in CI/CD pipeline or in development when you need to delete the package from a web application (website).

### Synopsis
`clio delete-pkg-remote <PACKAGE_NAME>`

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
Delete the package with <PACKAGE_NAME> from default application

`clio delete-pkg-remote <PACKAGE_NAME>`

Delete package with <PACKAGE_NAME> from specifying application with name dev

`clio delete-pkg-remote <PACKAGE_NAME> -e dev`
        
        

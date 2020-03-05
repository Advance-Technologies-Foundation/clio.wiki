### Short name
`reg`

### Description

Register a new web application settings or update existing.

### Synopsis
`clio reg-web-app <ENVIRONMENT_NAME> -u http://mysite.creatio.com -l administrator -p password`

### Options

| Option name         | Alias | Description                                    |
|---------------------|-------|------------------------------------------------|
| Name (pos. 0)       |       | Environment(web application) name              |
| --ActiveEnvironment | -a    | Set a web application by default               |
| --Safe              | -s    | Safe action in this environment                |
| --uri               | -u    | Application URI                                |
| --Password          | -p    | User password                                  |
| --Login             | -l    | User login (administrator permission required) |
| --Maintainer        | -m    | Maintainer name                                |

### Examples
Creates new environment, named <ENVIRONMENT_NAME> or updates existing environment settings

`clio reg-web-app <ENVIRONMENT_NAME> -u http://mysite.creatio.com -l administrator -p password`

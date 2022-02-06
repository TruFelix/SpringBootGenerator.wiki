This Cli-tool will help you to minimize the time lost on creating the same files over and over again for each entity, when setting up a new springboot project.

# Usage
its simple:
`sbg <entityName> <packageIdentifier> [<projectPath=.>]`

`entityName` The name of the entity, so for example `User`. Keep in mind that this is caseSensitive and it is highly recommended to use PascalCase, as this will be the entity name for all Classes and Interfaces generated.
`packageIdentifier` The full package identifier, for example `at.company.project`
`projectPath` the path of the project root. In the given folder a `src` folder should be present, but if not it will be generated, as well as all directories needed.

# Installation
To install simply extract to a directory of your choice and add the directory to your `path`, then `sbg` will be available from every cmd/powershell.
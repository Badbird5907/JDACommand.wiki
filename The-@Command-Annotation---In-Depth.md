# What is the @Command annotation

The @Command annotation defines a command that the bot will listen to and respond to.

## Command properties/settings

| Name        | Value Type | Required | Description                                     | Default Value |     Notes   |
|-------------|------------|----------|-------------------------------------------------|---------------|-------------
| Name        | String     | true     | Defines the name of the command being executed. | N/A           | N/A          |
| Description | String     | false    | A breif description of what the command does    | Nothing       | N/A          |
| Aliases     | String[]   | false    | Any aliases for the command                     | {}            | N/A          |
| Permission  | Permission[] | false  | The permission required to execute the command  | {}            | JDACommand only checks the first permission defined. because you can't use enums in tables |
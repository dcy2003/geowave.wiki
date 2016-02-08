We are thinking about migrating our commandline tools to JCommander and considering ways to make it more interactive and intuitive.

The first change will be towards saving a profile. We will create a temp directory with cached information that can be re-used across commandline runs.

The second change will be towards more interactions.  We will introduce the concept of multi-step wizards that can be re-used for various operations.

### Examples
Admittedly these examples are somewhat inspired by git.

`geowave index add <name>` will take the user through an index configuration wizard

`geowave store add <name>` will take the user through data store configuration

There will be other operations than 'add' such as 'list' and 'rm'


We are migrating our commandline tools to JCommander and considering ways to make it more interactive and intuitive.

We will create a temp directory with cached information that can be re-used across command line runs ('.geowave directory').

### `config` _Commands that effect local configuration only_
Subcommands:
* `addstore <name> <options>`

options include -t or --type <typename>, -d or --default flag to indicate to make this the default configuration (meaning default values for future stores that are configured will be this), -n or --namespace, and -<typename>.<option> where <typename> for example could be accumulo, and <option> includes each of those individual options such as zookeeper, user, and instance.  All options will be prompted with defaults provided if they are not given on the command line explicitly.  -f or --force will immediately error if required options aren't given and not prompt the user to fulfill any missing options.
 
* `rmstore <name>`

Will prompt the user with "are you sure" and then will delete all config associated with the name.
 -f or --force will immediately error if required options aren't given and not prompt the user for yes/no.

* `cpstore <name> <newname> <options>`

Copy the store info from <name> to <newname> any option provided will override the property of <name> when copied to <newname>.

* `addindex <name> <options>`

options include -t or --type <typename>, -d or --default flag to indicate to make this the default configuration (meaning default values for future indices that are configured will be this), -np or --numpartitions, -ps or --partitionstategy and -<typename>.<option> where <typename> for example could be accumulo, and <option> includes each of those individual options such as zookeeper, user, and instance.  All options will be prompted with defaults provided if they are not given on the command line explicitly.  -f or --force will immediately error if required options aren't given and not prompt the user to fulfill any missing options.

* `rmindex <name>`

Will prompt the user with "are you sure" and then will delete all config associated with the name
 -f or --force will immediately error if required options aren't given and not prompt the user for yes/no.

* `cpindex <name> <newname>`

Copy the index info from <name> to <newname> any option provided will override the property of <name> when copied to <newname>.

* `addindexgrp <grpname> <comma delimited index/group name list>`


* `set <propertyname=value>` 

Will set a valid property name within the cache.  This can be useful if you want to update a particular property of a index or store.

* `list` 

List all properties in local config.  -f or --filter will allow you to give a regex to filter the list by (useful regexes may be 'store' or 'index' to isolate properties for one or the other or a particular store/index name to further isolate the list).

### `ingest` _Commands that ingest data directly into GeoWave or stage data to be ingested into GeoWave_
* `localToGeoWave <file or directory> <storename> <comma delimited index list> <options>`

-f or --force can be used to assume default values. -q or --quiet can be used to output nothing.

* `localToKafka <file or dirctory>`
Will ask if you're sure.  -f will automatically do it.
* `ls`

### Examples
Admittedly these examples are somewhat inspired by git.

`geowave index add <name>` will take the user through an index configuration wizard

`geowave store add <name>` will take the user through data store configuration

There will be other operations than 'add' such as 'list' and 'rm'
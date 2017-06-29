Key-Value store which can load data from:

- nconf.argv(options) Loads process.argv using yargs. If options is supplied it is passed along to yargs.
- nconf.env(options) Loads process.env into the hierarchy.
- nconf.file(options) Loads the configuration data at options.file into the hierarchy.
- nconf.defaults(options) Loads the data in options.store into the hierarchy.
- nconf.overrides(options) Loads the data in options.store into the hierarchy.


nconf.get('key')  

Suggested priority:
Defaults > file > argv > env > overrides
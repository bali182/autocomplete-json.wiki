#proposals for your own json files
This package provides a very convenient way to add support for your own json completions, but
first you need to be familiar with Atoms [services API](http://blog.atom.io/2015/03/25/new-services-API.html)

###creating providers
1. If your schema would be useful for many, send it to the [SchemaStore](https://github.com/SchemaStore/schemastore) repo! This package will automatically use it on restart.
2. You can also create a [[schema based|SchemaProvider]] provider
3. Or a [[non-schema based (custom)|CustomProvider]] provider

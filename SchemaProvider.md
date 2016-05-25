##proposals for schemas ([v4](http://json-schema.org/documentation.html))
This is the easier of the two ways, you can provide completions. To get started, create an entry in your `package.json` file:
```json
{
  "main": "./main",
  "providedServices": {
    "jsonschema.provider": {
      "versions": {
        "1.0.0": "myProviderMethod"
      }
    }
  }
}
```
From now on your package provides the `jsonschema.provider` services, which `autocomplete-json` consumes, unless you deactivate your package.

The service itself needs to return a single instance or an array of the following type of objects:

```ts
interface IJsonSchemaProvider {
  getSchemaURI(): string;
  getFilePattern(): string;
}
```
####Methods:
* `getSchemaURI()` - should return an URI (currently `http://` and `file://` formats are supported)
* `getFilePattern()` - should return a glob pattern, which identifies the files for which the proposals will be active. Check out [minimatch](https://www.npmjs.com/package/minimatch) for more on the pattern.

####Examples:
In your `main.js` (or compiled `.ts`, or uncompiled `.coffe`) file:

```ts
import {join} from 'path';
const fileUrl = require('file-url');

export function myProviderMethod() /*: IJsonSchemaProvider*/ {
  return {
    getSchemaURI(): string {
      return fileUrl(join(__dirname, './my-json-schema.json'));
    }
    
    getFilePattern(): string {
      return 'my-json.json';
    }
  };
}
```

Or using ES5:

```js
var path = require('path');
var fileUrl = require('file-url');

function myProviderMethod() {
  return {
    getSchemaURI: function() {
      return fileUrl(path.join(__dirname, './my-json-schema.json'));
    },
    
    getFilePattern(): function() {
      return 'my-json.json';
    }
  };
}

module.exports = {
  myProviderMethod: myProviderMethod;
};
```

This will enable autocomplete in `my-json.json` files, and the completions will consider the given schema, when providing the completions.

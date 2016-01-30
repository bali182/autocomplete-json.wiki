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

And in your `main.js` (or compiled `.ts`, or uncompiled `.coffe`) file:

```ts
import {join} from 'path';

export function myProviderMethod() /*: IJsonSchemaProvider*/ {
  return {
    getSchemaURI(): string {
      return join(__dirname, './my-json-schema.json');
    }
    
    getFilePattern(): string {
      return 'my-json.json';
    }
  };
}
```

Or using regular ES5 js:

```js
var path = require('path');

function myProviderMethod() {
  return {
    getSchemaURI: function() {
      return path.join(__dirname, './my-json-schema.json');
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

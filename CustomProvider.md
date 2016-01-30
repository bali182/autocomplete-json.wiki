##custom proposals
When you need to provide custom completions, based on the contex (take a look at `lib/providers/package-dependencies`), you want to use the other, slightly more complex way.

As usual register your provider, but this time for the `jsonautocomplete.provider` consumer.

```json
{
  "main": "./main",
  "providedServices": {
    "jsonautocomplete.provider": {
      "versions": {
        "1.0.0": "myProviderMethod"
      }
    }
  }
}
```

At this point you need to consider the following interfaces:


### Request

This is the object, `autocomplete-json` provides you, when your package is activated. It gives you detailed information about the parsed json in the editor, the prefix of the edited text, etc.

```ts
export interface IRequest {
  /** The partially parsed json object in the edited file. Might be null */
  contents: Object,
  /** The prefix of the word, the user is typing. might be "" */
  prefix: string,
  /** The path where the user invoked your proposal eg.: ["a", 0, "b"] -> { "a": [ {"b": ˇ } ]} */
  segments: Array<string | number>,
  /** The edited token. might be the same as prefix. */
  token: string,
  /** True if the user edits an objects key position. */
  isKeyPosition: boolean,
  /** True if the user edits an objects value position. */
  isValuePosition: boolean,
  /** True, if the users cursor was between "" when the provider was invoked. */
  isBetweenQuotes: boolean,
  /** True, if the file was empty, when the provider was invoked */
  isFileEmpty: boolean,
  /** True, if editing in the middle of an object, and a comma should be added. */
  shouldAddComma: boolean,
  /** The Atom TextEditor instance. */
  editor: AtomCore.IEditor
}
```
### Proposal provider

This is the type of object You need to provide

```ts
/**
 * The interface for providing proposals. This is what you need to implement. 
 */
export interface IProposalProvider {
  /** Returns an array of IProposals, which are described in the autocomplete plus package. */
  getProposals(request: IRequest): Promise<Array<IProposal>>;
  /** Same file pattern as before. */
  getFilePattern(): string;
}
```

###Proposal
This is the type of objects your provide need to provide on every invocation. For more information, take a look at the [autocomplete-plus API](https://github.com/atom/autocomplete-plus/wiki/Provider-API#suggestions)

```ts
export interface IProposal {
  text?: string,
  snippet?: string,
  displayText?: string,
  replacementPrefix?: string,
  type?: string,
  leftLabel?: string,
  leftLabelHTML?: string,
  rightLabel?: string,
  className?: string,
  iconHTML?: string,
  description?: string,
  descriptionMoreURL?: string,
}
```

So your provider should look something like this:

```ts
import * as path from 'path';

export function myProviderMethod() /*: IProposalProvider */ {
  return {
    getProposals(request: /*: IRequest*/) /*: Promise<Array<IProposal>>*/  {
      const {segments, isKeyPosition, isValuePosition} = request;
      if (segments.length === 1 && isKeyPosition && segments[0] === 'test') {
        // You are in here { "test": { ˇ }}
        return Promise.resolve([{"text": '"my proposal for test key"'}])
      }
      return Promise.resolve([]);
    }
    
    getFilePattern() {
      return 'my-json.json';
    }
  }
}
```

The complexity of this can vary, so I encourage you to look at the `lib/providers/package-dependencies` in this package.

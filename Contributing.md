#contributing

###requirements:
1. You need [git](https://git-scm.com/), [node.js](https://nodejs.org/), [NPM](https://www.npmjs.com/) and [Atom](https://atom.io/) to be instaled.
2. `npm install -g typescript` - This package is written in [TypeScript](http://www.typescriptlang.org/)
3. `npm install -g gulp` - [gulp](http://gulpjs.com/) is used to (continously) build `.ts` files.
4. `npm install -g tsd` - [tsd](https://github.com/DefinitelyTyped/tsd) is used to pull in TypeScript definitions of commonly used js libraries (**Subject to change**)

###start development:

1. `git clone https://github.com/bali182/autocomplete-json.git` - Clone the repo
2. `cd autocomplete-json` - Go to the freshly cloned folder.
3. `npm install` - Installs NPM dependencies.
4. `tsd install` - Installs TypeScript definitions. (**Subject to change**)
5. `apm link .` - This will tell Atom, to include this package.
6. `gulp watch` - Watches for all `.ts` and `.json` file changes in `lib`.

###Preferably in another terminal/console

1. `cd folder-with-json-files` - Go to a folder, where your test json files are.
2. `atom -d .` - Start Atom in this folder in development mode.
3. `CTRL (CMD) + ALT + I` - Open developer console.

###before pull request:

1. `gulp build` - Cleans then populates the `dist` folder.
2. Preferably squash the commits you worked on.

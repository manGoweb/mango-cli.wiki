* [Common questions and troubles](#common-questions-and-troubles)
* [Errors](#errors)

# Common questions and troubles

## How to upgrade or reinstall the mango-cli

Because of native dependencies update often breaks and the best way is to install a fresh copy

```sh
npm uninstall -g mango-cli
npm install -g mango-cli
```

## Installation failed first time, then worked but mango build doesn't

You didn't complete the installation properly. Please reinstall.

## I did update Node.js and mango-cli doesn't work

Different Node versions aren't binary compatible (yet) so all native dependencies will break and need to be recompiled against used version. The quickest way is to reinstall mango-cli after every Node update.

Example error message (different Node.js version and OS type):
```
Message:
    Missing binding mango-cli/node_modules/node-sass/vendor/linux-x64-57/binding.node
Node Sass could not find a binding for your current environment: Linux 64-bit with Node.js 8.x

Found bindings for the following environments:
  - Windows 64-bit with Node.js 9.x
```

## Common problems during installation

```
Error: Can't find Python executable "python", you can set the PYTHON env variable.
```

Required system dependencies are missing, consult the [Requierements section](https://github.com/manGoweb/mango-cli#requirements) in the README.

## How to use multiple versions of mango-cli 

Just choose one of these:

- A. Use [npx](https://www.npmjs.com/package/npx) like: `npx mango-cli@v1.3.0 build` (npx is bundled with npm@5.2.0+)
- B. Use a Docker wrapper https://github.com/manGoweb/mango-cli-wrapper
- C. You can install any specific version of mango-cli as a project dependency `npm install --save mango-cli@v1.3.0`, then run it from [package.json scripts](https://docs.npmjs.com/misc/scripts).
- D. Or you can have multiple Node versions with different global modules and switch between them using https://github.com/creationix/nvm


# Errors

## JavaScript runtime

### Uncaught ReferenceError: require is not defined

You're probably mixing ES modules `import, export` with CommonJS `require()` together, which is not supported. Please use only one system. We prefer the [ES modules](https://rollupjs.org/#es-module-syntax) as it's a standard.

### Uncaught ReferenceError: regeneratorRuntime is not defined

Async functions and generators are great, but they still needs a polyfill to work. Include [babel-polyfill](http://babeljs.io/docs/usage/polyfill/) before your main application script on a [CDN](https://cdnjs.com/libraries/babel-polyfill) like so:
```html
<script defer src="https://cdnjs.cloudflare.com/ajax/libs/babel-polyfill/6.26.0/polyfill.min.js"></script>
<script defer src="/scripts/index.js"></script>
```


# Templates

## Detect a page in a layout template

You can pass a variable up to the layout from a page template. [Basic example...](https://gist.github.com/enzy/3323e1dcde6dbcbfbcb87b5bf3150e26)
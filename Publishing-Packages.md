Code published for jspm can fall into two main scenarios:

* [Writing a library for consumption in jspm and other environments](#writing-a-library-for-consumption-in-jspm-and-other-environments)
* [Writing a library or application for usage just with jspm](#writing-a-library-or-application-for-usage-just-with-jspm)

### Writing a library for consumption in jspm and other environments

This is the most common case if you're writing a piece of utility code that you want to be available to as many users as possible.

Whenever you are writing general code you want to be available for others, that does not need custom jspm feature support, this is the advised workflow to maximize code portability as publishing to npm will get your code far more user support than publishing only for jspm.

The suggestion here is to write your code directly for the primary environment (say as an npm Node package or as a global script), and then simply adapt the project for inclusion through jspm with [jspm package configuration](https://github.com/jspm/registry/wiki/Configuring-Packages-for-jspm).

### Writing a library or application for usage just with jspm

If this is the case, you're writing a library or application that is specifically taking advantage of jspm features such as:

* Using jspm plugins
* Supporting multi-format module loading
* Supporting dependencies from multiple endpoints
* Lazy-loading with `System.import`
* Building on top of jspm API features

For this workflow, it is advisable to publish your code to GitHub, and tagging semver versions for install:

```
  git tag v0.1.0
  git push origin v0.1.0
```

With the above, you can be publishing ES6 directly, or any other module format, and taking advantage of all jspm features.

That is all you need to do to make your package installable by anyone with `jspm install github:user/repo@0.1.0`.

> Note that the `v` prefix in the version tag is optional.

It is advisable to ensure the following package.json properties are set when publishing jspm packages to GitHub:

* `format`: The module format you've written your package in - `es6`, `amd`, `cjs` or `global`.
* `directories.lib`: A subdirectory to install your package from, all other directories and files are then ignored and paths are relative to this folder.
* `main`: The main entry point for your package. If using a `directories.lib` the main is relative to this folder.
* `registry`: Typically set this to `jspm` as the registry you have written your package for.

Further information about package.json configuration can be [read at the configuration guide](https://github.com/jspm/registry/wiki/Configuring-Packages-for-jspm).

#### Example Publishing Workflow

Say I want to create an ES6 package that uses the CSS and JSX plugins to export a React component:

```
jspm init -y
jspm install css jsx react@0.13.0-beta.1
```

By default the `lib` folder is the folder that is set as `directories.lib` and is what users will be requiring from.

So edit `lib/index.jsx`:

```javascript
import './style.css!';
import React from 'react';
export default class Component extends React.component {
  render() {
    return <div>Hello {this.props.name}</div>;
  }
}
```

We can test this package locally in the browser with `System.import('app/index.jsx!')`.

Then to publish set the package.json `main` to `index.jsx!`, and the package.json `format` to `es6`.

Because this package will only be available for jspm users, we can also write all the properties at the base-level and add a `registry: jspm` property instead. This gives us:

```json
{
  "directories": {
    "lib": "lib"
  },
  "main": "index.jsx!",
  "format": "es6",
  "registry": "jspm",
  "dependencies": {
    "css": "^0.1.0",
    "jsx": "^0.1.1",
    "react": "0.13.0-beta.1"
  }
}
```

Publishing this package under a `v0.1.0` version tag to GitHub then allows users to easily load this component with:

```
  jspm install github:my/react-component@0.1.0

ok   Installed react-component as github:my/react-component@0.1.0 (0.1.0)
```

```javascript
  import reactComponent from 'react-component';
```

Sub-requires can also be made from inside the package if we wanted other modules in the `lib` folder to be available to users:

```javascript
  import AnotherComponent from 'react-component/another-component.jsx!';
```

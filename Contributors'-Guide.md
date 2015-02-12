Help with the jspm project is incredibly welcome.

Do be mindful to post the right topic in the right place:

* Issue queues are for possible bugs, documentation issues or clarifications and project feature implementation details.
* Please post open questions and support requests to the [Google Group](https://groups.google.com/group/jspm-io) or [chat room](https://gitter.im/jspm/jspm).
* Help configuring libraries for jspm is provided at the [registry repo issue queue](https://github.com/jspm/registry/issues).

Assistance with the above channels, or sharing knowledge about the project in general is a massive contribution in itself.

Feel free to link any posts, articles, frameworks or utility libraries that you write in the [Community Projects page](https://github.com/jspm/jspm-cli/wiki/Community-Projects).

### Issues Seeking Contributions

The `contributions welcome` label is used on all issues not currently assigned to anyone in jspm and related projects.

Quick links to these issues are:
* [jspm](https://github.com/jspm/jspm-cli/issues?q=is%3Aopen+is%3Aissue+label%3A"contributions+welcome")
* [jspm-npm](https://github.com/jspm/npm/issues?q=is%3Aopen+is%3Aissue+label%3A"contributions+welcome")
* [jspm-github](https://github.com/jspm/github/issues?q=is%3Aopen+is%3Aissue+label%3A"contributions+welcome")
* [SystemJS Builder](https://github.com/systemjs/builder/issues?q=is%3Aopen+is%3Aissue+label%3A"contributions+welcome")
* [SystemJS](https://github.com/systemjs/systemjs/issues?q=is%3Aopen+is%3Aissue+label%3A"contributions+welcome")
* [ES6 Module Loader](https://github.com/ModuleLoader/es6-module-loader/issues?q=is%3Aopen+is%3Aissue+label%3A"contributions+welcome")

### Configuring jspm for Development

The easiest way to develop jspm is with npm link:

```
  git clone https://github.com/jspm/jspm-cli.git
  cd jspm-cli
```

Edit the package.json version of jspm-cli to reflect development, say `[x.y.z]-my-jspm-dev-branch`.

Next link jspm into a local project for testing:
```
  npm link
  cd ../test-project
  npm link jspm
```

To test that it is working use `jspm -v`:
```
  jspm -v
[x.y.z]-my-jspm-dev-branch
Running against local jspm install.
```

The same linking workflow can then be applied to link `systemjs-builder`, `jspm-npm` and `jspm-github` inside the cloned jspm's node_modules folder.

### Running the tests

* Run the unit tests with Mocha through `npm test`.
* There is a folder containing library tests in `testlibs`, which can be checked with `jspm install -f` and then opening `test.html` in the browser to see the test completions.

Help with the jspm project is incredibly welcome.

### Contributions

We run a Waffle board at https://waffle.io/jspm/jspm-cli, which has three columns for the main labels we use on GitHub:

* Documentation
* Features
* Bugs

**If you are interested in contributing to one of these, please post a comment on the relevant issue before starting work or sending a PR. It is important to ensure that effort isn't wasted and that the implementation details are clear first.**

We'll then mark the issue as in progress and that the task is assigned to you. If you then stop working on the issue, please let us know so we can unassign the issue.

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

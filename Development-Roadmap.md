# JSPM Development Roadmap

The primary development goals are currently refactoring towards API convergence and stability, and in the process improving test coverage and documentation. This includes continuing to track module loader specification work in SystemJS.

New features are not a priority currently - if you really need new features that are not being prioritised, contributions or feature sponsorship are welcome to fast-track this work.

The dates included below are complete guesses as to a rough idea of the timescales, and are by no means guaranteed.

### 0.17 Release (September / October 2015)
* Upgrade jspm to the new SystemJS [package configuration](https://github.com/systemjs/systemjs/blob/master/docs/config-api.md#packages) system and disable defaultJSExtensions.
* The jspm package.json configurations will then use this exact SystemJS package configuration for a much more powerful and flexible configuration system.
* Package configurations will be included in place of the main entry point files.
* npm and GitHub build layers will populate package configuration entirely instead of manipulating files. As a consequence linking workflows will be updated to no longer require continues relinks to update.
* jspm will build SystemJS itself, with a new extension to auto-fetch the package configuration file.
* CDN will be refactored to use this new package configuration system, and move to using jsDelivr for maximum performance.

### 0.18 Release (November / December 2015)
* Run transpilers as plugins, updating jspm workflows to handle this
* TBD
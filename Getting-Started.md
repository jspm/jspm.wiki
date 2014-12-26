1. Install jspm CLI:

  ```
    npm install jspm -g
  ```

2. Create a project:

  ```
  cd my-project
  jspm init

  Would you like jspm to prefix the jspm package.json properties under jspm? [yes]: 
  Enter a name for the project (optional): 
  Enter baseURL path [.]: 
  Enter project source folder [./lib]: 
  Enter project built folder (optional): 
  Enter packages folder [./jspm_packages]: 
  Enter config file path [./config.js]: 
  Configuration file config.js doesn't exist, create it? [yes]:

  ok   Verified package.json at package.json
       Verified config file at config.js
  ```
  
  Sets up the package.json and configuration file.

3. Create the local application folder:
  ```
  mkdir lib
  jspm setmode dev

  ok   Local package URL set to lib.
  ```

  This tells jspm that if we try to load `app`, or any custom name you set for your app, it will look in this folder.

  If you set a custom source folder or application name, these will be used instead.

4. Install any packages from the jspm Registry, GitHub or npm:

  ```
    jspm install npm:lodash-node
    jspm install github:components/jquery
    jspm install jquery
    jspm install myname=npm:underscore
  ```

  Multiple installs can also be combined into a single line separated by spaces.
  
  Any npm or Github package can be installed in this way.
  
  Most npm packages will install without any configuration necessary. Github packages may need to be configured for jspm first. [Read the guide here on configuring packages for jspm](https://github.com/jspm/registry/wiki/Configuring-Packages-for-jspm).
  
  All installs are saved into the package.json, so that the jspm_packages folder and configuration file can be entirely recreated with a single `jspm install` call with no arguments. This is ideal for version-controlled projects where third party packages aren't saved in the repo itself.
  
  The config.js file is updated with the version information and the version is locked down.

5. Write application code using the packages, in any module format you feel like (including ES6):
  
  lib/app.js
  ```javascript
    var _ = require('lodash-node/modern/objects/isEqual');
    var $ = require('jquery');
    var underscore = require('myname');
  
    module.exports = 'app';
  ```

6. In an HTML page include the downloaded SystemJS loader along with the automatically generated configuration file (`config.js`), then load the modules:

  ```html
  <!doctype html>
  <script src="jspm_packages/system.js"></script>
  <script src="config.js"></script>
  <script>
    System.import('lib/app')
    .then(console.log.bind(console));
  </script>
  ```

  The above should display `app` in the browser console

* Most npm modules should install without any additional configuration.
* Most Github modules that are not already in the [registry](https://github.com/jspm/registry), will need some package configuration in order to work correctly with `jspm install github:my/module`.

[Read about the production workflows to build a single bundle for production](#production-workflows)

[Read the guide on configuring packages for jspm here](https://github.com/jspm/registry/wiki/Configuring-Packages-for-jspm).

_If you are having any trouble configuring a package for jspm, please just post an issue and we'll help get it configured._
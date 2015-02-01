#### 1. Install jspm CLI:

  ```
    npm install jspm -g
  ```

#### 2. Create a project:

  ```
  cd my-project
  jspm init

Package.json file does not exist, create it? [yes]: 
Would you like jspm to prefix the jspm package.json properties under jspm? [yes]: 
Enter a name for the project (optional): 
Enter baseURL (public folder) path [.]: 
Enter project code folder [./lib]: 
Enter jspm packages folder [./jspm_packages]: 
Enter config file path [./config.js]: 
Configuration file config.js doesn't exist, create it? [yes]: 
Which ES6 transpiler would you like to use, Traceur or 6to5? [traceur]:
  ```

  Sets up the package.json and configuration file.
  Note `jspm init` happens automatically if you try installing into an empty project too.

If you ever need to reset any of these properties, you can modify the package.json, which will update the configuration when you next run `jspm install` or `jspm init` to refresh.

It is possible to run through the above prompts again at any time with `jspm init -p`.

For a project that has a public folder, this should be set as the `baseURL` above.

> You can choose between Traceur or 6to5 for ES6 transpiling. Change this option at any time with `jspm init -p` or `jspm dl-loader --6to5`. Custom transpilation options can be set through `to5Options` or `traceurOptions` in the configuration file.

#### 3. Install any packages from the jspm Registry, GitHub or npm:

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
  
  The config.js file is updated with the version information and the version is locked down, this configuration file itself forming the lock, which should be added to version control.

#### 4. Write application code in `lib` (or whatever code folder you set on init) including the packages, in any module format you feel like (including ES6):
  
  lib/bootstrap.js
  ```javascript
    import _ from 'lodash-node/modern/objects/isEqual';
    import $ from 'jquery';
    import underscore from 'myname';
  
    export function bootstrap() {
      // bootstrap code here
    }
  ```

  lib/main.js
  ```javascript
    import {bootstrap} from './bootstrap';
    bootstrap();
  ```

#### 5. In an HTML page include the downloaded SystemJS loader along with the automatically generated configuration file (`config.js`), then load the modules:

  ```html
  <!doctype html>
  <script src="jspm_packages/system.js"></script>
  <script src="config.js"></script>
  <script>
    System.baseURL = '/';
    // `app` is our project name, corresponding to the local `lib` folder
    // these two properties are set in the `jspm init -p` prompts
    System.import('app/main');
  </script>
  ```

* Most npm modules should install without any additional configuration.
* Most Github modules that are not already in the [registry](https://github.com/jspm/registry), will need some package configuration in order to work correctly with `jspm install github:my/module`.

[Read about the production workflows to build a single bundle for production](https://github.com/jspm/jspm-cli/wiki/Production-Workflows)

[Read the guide on configuring packages for jspm here](https://github.com/jspm/registry/wiki/Configuring-Packages-for-jspm).

_If you are having any trouble configuring a package for jspm, please just post an issue and we'll help get it configured._
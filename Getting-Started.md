### 1. Install jspm CLI:

  ```
    npm install jspm -g
  ```

### 2. Create a project:

  ```
  cd my-project
  jspm init

Package.json file does not exist, create it? [yes]: 
Would you like jspm to prefix the jspm package.json properties under jspm? [yes]: 
Enter the package name for the project: 
Enter server baseURL (public folder path) [.]: 
Enter project code folder [./]: lib
Enter jspm packages folder [./jspm_packages]: 
Enter config file path [./config.js]: 
Configuration file config.js doesn't exist, create it? [yes]: 
ok   The app/* path has been set to lib/*.js.
     To alter this path, set the directories.lib in the package.json or run jspm init -p to set the code folder.


Enter client baseURL (public folder URL) [/]: 
Which ES6 transpiler would you like to use, Traceur or 6to5? [traceur]:
```

Note we set the **project code folder** to _lib_ above.

  Sets up the package.json and configuration file.
  Note `jspm init` happens automatically if you try installing into an empty project too.

* **Project package name**: When loading your own code, this will be the name we load from - `System.import('myapp/main')`. _Defaults to app - `System.import('app/main')`_.
* **baseURL**: This should be set to the public folder where your server will serve from, relative to the package.json file. _Defaults to the package.json folder itself._
* **Project code folder**: The folder where you will write your code. It should be within the baseURL. Defaults to the baseURL itself.
* **jspm packages folder**: The folder where jspm will install external dependencies.
* **Config file path**: The jspm config file for your application. Should be within the baseURL and checked in to version control.
* **Client baseURL**: The URL from the browser where the public folder is hosted.
* **Transpiler**: Change this option at any time with `jspm dl-loader --6to5`. Custom transpilation options can also be set through `to5Options` or `traceurOptions` in the jspm config file.

If you ever need to reset any of these properties, you can modify the package.json, which will update the configuration when you next run `jspm install` or `jspm init` to refresh.

It is possible to run through the above prompts again at any time with `jspm init -p`.

> Note that while jspm aims to be as backwards-compatible as possible, there are still breaking changes which need to be pushed out from time to time. As a result there is a small chance an old project may not work as expected with newer releases of jspm. To be certain you will always get the expected behaviour, you can locally install jspm into your project as a NodeJS dependency - `npm install jspm`. When running the jspm CLI, it will then use this locally installed version. You can check which version is being used with `jspm -v`, which should note `Running against local install` if it's installed locally.

### 3. Install any packages from the jspm Registry, GitHub or npm:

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

### 4. Write application code

We can now write into our `lib` folder code that loads our dependencies, in any module format (including ES6):
  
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

### 5. Run the code

In an HTML page include the automatically downloaded SystemJS loader along with the config file, then import our application main entry point:

  ```html
  <!doctype html>
  <script src="jspm_packages/system.js"></script>
  <script src="config.js"></script>
  <script>
    System.import('app/main');
  </script>
  ```

Run a local server and view the page, or run the browser with the [file access from files flag](https://github.com/systemjs/systemjs/wiki/Basic-Use#file-access-from-files) and open the HTML page directly.

> Note if using the file access from files flag, you will need to set the `config.js` baseURL to `.` so that packages are loaded relative to the HTML page itself.

### 6. Bundle for production

```
  jspm bundle app/main --inject
```

Refresh the browser, and see the entire app loaded from a single bundle file.

Alternatively, use `jspm bundle-sfx app/main` to create a bundle script that can be used on its own with a `<script>` tag independent of `config.js` and `system.js`.

> Note we bundle `app/main` instead of `lib/main` so that the bundle is named correctly for jspm.

### Next Steps

[Read more about the production workflows](https://github.com/jspm/jspm-cli/wiki/Production-Workflows)

[Read the guide on configuring packages for jspm here](https://github.com/jspm/registry/wiki/Configuring-Packages-for-jspm).

_If you are having any trouble configuring a package for jspm, please just [post an issue to the registry](https://github.com/jspm/registry/) and we'll help get it configured._
This guide covers the package.json properties to use in your local application that represents the project you are working.

If you are looking to configure packages for installation through jspm, read the [Configuring Packages for jspm guide](https://github.com/jspm/registry/wiki/Configuring-Packages-for-jspm).

### Application Package Configuration

When using `jspm init`, it will bootstrap certain properties in the package.json.

At any time, you can run the prompts to set these properties with `jspm init -p`.

These properties can also be altered in the package.json directly. Running `jspm init` or any jspm function will refresh those configuration changes into `config.js`.

#### directories.baseURL

Set `directories.baseURL` to be the root folder for `System.import`, relative to the package.json itself. By default this is the same folder as the package.json file itself. 

For example, if at the root of your project is package.json along with a `public` folder, and jspm is being run at the root of the project, then set `directories.baseURL` to `public` so that jspm will install packages to `public/jspm_packages` and write config.js to `public/config.js`:

```js
{
  "jspm": {
    "directories": {
      "baseURL": "public"
    }
  }
}
```

Then you can, for example, `npm install -g live-server; live-server public` to serve everything from the `public` folder.

#### directories.packages

Set `directories.packages` to the path where you want jspm to install packages relative to the package.json. The default is `baseURL/jspm_packages`.

#### configFile

Use `configFile` property to set the file that jspm will save the SystemJS loader config file to relative to the package.json file. The default is `[baseURL]/config.js`.

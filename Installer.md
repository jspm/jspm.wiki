### Installing from the jspm Registry

```
  jspm install jquery
```

Automatically downloads and sets the configuration map for the loader.

This is equivalent to writing:

```
  jspm install github:components/jquery
```

The [jspm registry](https://github.com/jspm/registry) just provides a mapping from a name into an endpoint package name.

### Switching to CDN package sources

The npm and Github endpoints are both served by CDN, which is automatically configured in jspm.

We can switch the CDN version with a single command:

```
  jspm setmode remote
```

This updates the configuration to now load all the packages from the CDN directly instead of the `jspm_packages` folder. The app will still behave identically, but we retain the version-lock configuration.

Revert back to the local files with:

```
  jspm setmode local
```

### jspm inject

If using the CDN version, use `jspm inject` instead of `jspm install`. This will inject the configuration into `config.js` without
downloading the repo to `jspm_packages`, making it a quicker install.

```
  jspm inject jquery

     Updating registry cache...
     Looking up github:components/jquery
ok   Injected jquery as github:components/jquery@^2.1.1 (2.1.1)

ok   Install complete
```

Inject locks down exact versions allowing for a stable development environment.

### Update Installed Packages

```
  jspm update
```

All packages will be checked, and versions upgraded where necessary.

### Command Options

Use `-y` or `--yes` with any command to use the defaults for all prompts.

Use `-f` or `--force` with the install command to overwrite and redownload all dependencies.

Use `-o` or `--override` to force-set the package override for a package that needs extra configuration. See https://github.com/jspm/registry#testing-package-overrides.

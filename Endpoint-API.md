jspm delegates all specific repository operations including lookups, downloads and build operations to endpoint modules.

For example, the [Registry endpoint](https://github.com/jspm/registry-endpoint), [GitHub endpoint](https://github.com/jspm/github/), or [npm endpoint](https://github.com/jspm/npm).

Custom endpoints can be easily created based on the [Endpoint API](#Endpoint-API).

Please do ask questions or create suggestions to help make this documentation better.

# Endpoint Configuration

### Examples

#### Create a new endpoint:

```
jspm endpoint create jspm-myspecial-endpoint endpointname
```

`jspm-myspecial-endpoint` is the Node module name of the endpoint. 

Many different endpoints can be created from the same endpoint class with different configurations.

#### Configure an existing endpoint:

```
jspm endpoint config github
```

This runs the `configure` hook of the endpoint which can create prompts for various settings.

#### Manually edit config:

```
jspm config endpoints.github.remote https://custom-remote
```

Configuration for an endpoint is provided as the options data into the endpoint constructor.

This is stored at `~/.jspm/config` under the `endpoints.endpointName` object, which can be set through the configuration function as above.

# Endpoint API Version 1.3

### Constructor

```
  new Endpoint(options, ui)
 
  options.timeout
  options.tmpDir
  options.apiVersion
  options.versionString
```

* `apiVersion` is the current endpoint API version string of the form `MAJOR`.`MINOR` (patch versions are not applicable to an API since all changes are public API changes).
* `versionString` represents the minor and major version of the endpoint, which is used in the caching hash of packages. This can be altered and written to the instance allowing for custom endpoint cache invalidation - `this.versionString = options.versionString + '.53'`.
* Any other options are as set from the endpoint-specific config.

### Methods

#### parse(name)
```
  -> { package, path }
```

* Parses a module name into package name and path:
  `github:components/jquery@1.2.3/some/path` -> `{ package: 'github:components/jquery@1.2.3', path: 'some/path' }`

* Can throw an error to indicate an invalid package name.

#### locate(packageName), optional

```
  -> Promise { notfound: true } / { redirect: 'new:package' } / undefined
```

#### lookup (packageName)
```
  -> Promise { notfound: true }
   / { versions: { 
         '1.2.3': { hash: 'asdf' }, 
         'branch-name': { hash: '8j3mjw8fwef7a', stable: false, meta: { custom: 'lookup data' } } 
     } }
```
* Version map object has hash as only required property.
* Stable set to false allows versions to opt-out of semver matching, and need exact matches only.
* meta can contain other lookup data that will be returned to the download function.
* Only versions that are valid semvers will be selected when doing version install ranges.

#### download (packageName, version, hash, meta, dir)
```
  -> Promise pjson
```

* Downloads into `dir`
* Only needs to return the package.json object if no `getPackageConfig` hook is provided.

#### getPackageConfig (packageName, version, hash, meta), optional
```
  -> Promise pjson, always takes preference over download pjson
```
* Allows for downloads not to block dependency tree discovery

#### processPackageConfig (pjson), optional
```
  -> Promise pjson
```

* Used to apply modification operations to the package.json file prior to build operations.
* This function, as well as the build, are separated from the transport implementations to enable linking workflows.
* Package.json provided already has overrides added, and the `jspm` property applied as an override. The `jspm` property containing the override that was applied is still provided.

#### build (pjson, dir), optional
```
  -> optional array of build warnings to be saved under `.jspm.error` in the package
```
* Build can modify the pjson object, which is then finally saved to `.jspm.json`
* Additional dependencies can be added to the package.json, in which case they will be downloaded after build.
* Dependencies cannot be modified or removed though.

#### getOverride(endpoint, packageName, versionRange, override)

```
  -> override
```

* **For the registry endpoint only.**
* The registry endpoint can also provide overrides for all packages for all other endpoints, as well as the locate hook which allows the registry locating.
* It is configured through `jspm config registry registryEndpointName`.

#### static configure (config, ui), optional
```
  -> Promise for config
```

#### static remote, optional
```
  -> remote URL used for jspm setmode remote and injection
```
* Static property
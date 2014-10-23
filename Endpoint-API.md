jspm delegates all specific repository operations including lookups, downloads and build operations to endpoint modules.

For example, the [Registry endpoint](https://github.com/jspm/registry-endpoint), [GitHub endpoint](https://github.com/jspm/github/), or [npm endpoint](https://github.com/jspm/npm).

Custom endpoints can be easily created based on the following API.

Please do ask questions or create suggestions to help make this documentation better.

```
CONSTRUCTOR
  new Endpoint(options, ui)
 
  options.timeout
  options.tmpDir

Any other options as set by config

METHODS
  parse (name)
  -> { package, path }
 
  locate (packageName), optional
  -> { notfound: true } / { redirect: 'new:package' } / undefined

  lookup (packageName)
  -> { notfound: true } / { versions: {...} }

  download (packageName, version, hash, dir)
  -> Promise pjson
 
  getPackageConfig (packageName, version, hash), optional
  -> Promise pjson, takes preference over download pjson

  build (pjson, dir), optional
  -> allowed to modify pjson at this point

  dispose()
  sync function to clean up any tmp files / store save caches etc

REGISTRY-SPECIFIC METHOD
  getOverride(endpoint, packageName, versionRange, override)
  -> override

STATICS
  configure (config, ui), optional
  -> Promise for config, expects "name"

PROPERTIES
  remote, optional
  -> remote URL used for jspm setmode remote and injection
```

### User-Configuration of Endpoints

Examples - 

```
jspm endpoint create jspm-myspecial-endpoint [name]
jspm endpoint configure github
jspm config endpoints.github.remote https://custom-remote
```
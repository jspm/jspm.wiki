Plugins are listed at the top of the jspm registry https://github.com/jspm/registry/blob/master/registry.json#L2.

Another list of plugins is maintained at the [SystemJS project page](https://github.com/systemjs/systemjs#plugins).

Plugins can be installed by name:

```
  jspm install css
```

> Plugins should always be declared as dependencies of the package they are used in - they are contextual modules just like any other dependency.

To use a plugin, add a `!` to the end of a require:

```javascript
import './some/style.css!';
```

Internally, SystemJS will look for the plugin at `System.import('css', __moduleName)`, worked out from the extension name.

You can also add any plugin name after the `!` to load with a different plugin than the extension name:

```
  jspm install text
```

```javascript
import styleAsText from '/some/style.css!text';
```

Note that plugins are supported for all module formats, and dynamic imports as well:

```javascript
require('./local/config.json!');
exports.lazyLoadComponent = function() {
  return System.import('component.jsx!').then(function(component) {
    return component;
  });
}
```
Local linking allows linking local folders to be installed instead of using the remote versions of packages.

Linked packages still need to be linked into a full endpoint, package and version.

```
  cd my-local-package
  jspm link npm:pkg@1.2.3
ok   Package linked.

  cd ../my-jspm-app
  jspm install --link npm:pkg@1.2.3
```

`my-jspm-app` gets a symlink to a globally linked version of `my-local-package`. But changes to `my-local-package` do require
running `jspm link npm:pkg@1.2.3` again to update the link cache, as jspm runs build operations on the package when adding npm compatibility.

To reinstall from origin a linked package, use `jspm install --unlink`.


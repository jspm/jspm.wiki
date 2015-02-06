* [Customizing Endpoints](#customizing-endpoints)
* [Creating new Endpoints](#creating-new-endpoints)
* [Creating a Private Registry](#creating-a-private-registry)
* [Creating a Custom Endpoint](#creating-a-custom-endpoint)

### Customizing Endpoints

All endpoints have configuration options for setting their server URIs, auth credentials and settings.

#### Private GitHub

To support private GitHub, simply authenticate with your private GitHub account:

```
  jspm endpoint config github
```

```
Would you like to set up your GitHub credentials? [yes]: 
     If using two-factor authentication or to avoid using your password you can generate an access token at https://github.com/settings/applications.

Enter your GitHub username: username
Enter your GitHub password or access token: 
Would you like to test these credentials? [yes]: 
```

This will enable private repo installs.

#### Private npm

Similarly for npm, we can authenticate and set a custom registry path through the configuration:

```
  jspm endpoint config npm
```

When available, the npm endpoint will automatically pull registry and authentication details from the local `.npmrc` file.

```
npmrc found, would you like to use these settings? [yes]: 
npm registry [https://registry.npmjs.org]: 
Would you like to test these credentials? [yes]:
```

To skip all prompts run `jspm endpoint config npm -y` to automate the confirmation responses (this applies to all jspm operations).

### Creating New Endpoints

You may wish to create your own custom endpoints, such as a custom private `npm` or `github` enterprise setup.

> Note that it is not advisable to create an endpoint with a different name to `npm` or `github` if it is a mirror, as the goal is for endpoint names to be canonical and universal. **Only use this option when your custom endpoint doesn't duplicate public packages on npm or GitHub.**

#### Separate private npm

This can be setup with:

```
  jspm endpoint create myendpoint jspm-npm
```

We now have an `npm` endpoint based on a custom registry and authentication which can be used as expected:

```
  jspm install myendpoint:package
```

#### GitHub enterprise support

> This is specifically for GitHub enterprise. Private GitHub can be managed by simply configuring the 

It is possible to create a GitHub enterprise support with:

```
  jspm endpoint create mycompany jspm-github
Are you setting up a GitHub Enterprise endpoint? [yes]: 
Enter the hostname of your GitHub Enterprise server: mycompany.com
Would you like to set up your GitHub credentials? [yes]: 
...

### Creating a Private Registry

You may wish to run your own registry instead of using the publicly maintained default. Running your own registry is particularly useful if you want to create short names to private packages.

```
  git clone git@github.com:jspm/registry jspm-registry
  jspm endpoint config jspm
  Enter the registry repo path [git@github.com:jspm/registry]: path/to/jspm-registry/.git
```

Now when you install or update a module your private registry will be used instead of the public registry.

You can also host the private registry as a shared internal git repo allowing for a company-wide registry.

It is advisable to periodically maintain upstream updates from the jspm registry into this fork.
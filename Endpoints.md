* [Customizing Endpoints](#customizing-endpoints)
* [Creating new Endpoints](#creating-new-endpoints)
* [Auto-configuring Endpoints](#auto-configuring-endpoints)
* [Creating a private registry](#creating-a-private-registry)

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

It is possible to create a GitHub enterprise support with:

```
  jspm endpoint create mycompany jspm-github
Are you setting up a GitHub Enterprise endpoint? [yes]: 
Enter the hostname of your GitHub Enterprise server: mycompany.com
Would you like to set up your GitHub credentials? [yes]: 
```

Note that GitHub enterprise support has not been comprehensively tested, as we've had to rely on feedback and PRs from GitHub enterprise users. If there are any issues at all please post an issue and we'll work to fix these.

#### Custom Endpoints

Third-party endpoints are listed at https://github.com/jspm/jspm-cli/wiki/Community-Projects#endpoints.

If you wish to create a custom endpoint for another type of package registry, this can be done by implementing the [Endpoint API](https://github.com/jspm/jspm-cli/wiki/Endpoint-API).

The custom endpoint can be installed through npm:

```
  npm install custom-endpoint
  jspm endpoint create myendpoint custom-endpoint
```

> If using locally-scoped jspm, then the above install is local. If using global jspm, then the above install is global.

If your endpoint is general enough that it would be of value to other users please do share it for inclusion in the third-party endpoints list.

### Auto-configuring Endpoints

When running on automated testing servers or for setting up other developers quickly with an endpoint environment, it is useful to have a single script that can be run to automate endpoint configuration.

The `jspm endpoint export` command will export the list of commands needed to recreate exactly that endpoint through configuration calls to jspm:

```
  jspm endpoint export github
jspm config endpoints.github.remote https://github.jspm.io
jspm config endpoints.github.auth JSPM_GITHUB_AUTH_TOKEN
jspm config endpoints.github.maxRepoSize 100
jspm config endpoints.github.handler jspm-github
```
> The JSPM_GITHUB_AUTH_TOKEN above is an unencrypted Base64 encoding of the GitHub username and *password* or *access token*. The access token does not need any special scopes.

These commands can then be run to easily regenerate the endpoint configuration.

For npm, you may wish to automate the loading of config from npmrc. This can be done with a `-y` flag script:

```
  jspm endpoint config npm -y
```

Which will just respond with defaults to all questions asked during endpoint install.

#### Travis CI

To configure endpoints through TravisCI, use the [Travis CLI tool](https://github.com/travis-ci/travis.rb#installation) to encrypt the **[JSPM_GITHUB_AUTH_TOKEN](#auto-configuring-endpoints)** from the `jspm endpoint export`.

```
travis encrypt 'JSPM_GITHUB_TOKEN=[JSPM_GITHUB_AUTH_TOKEN]'
```

Then include it in Travis.yml:

```yml
env:
  global:
  - secure: [ENCRYPTED_STRING]

before_install:
- npm install -g jspm
- jspm config endpoints.github.auth $JSPM_GITHUB_AUTH_TOKEN
```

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
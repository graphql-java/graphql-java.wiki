* The maintainers agree to make a release and determine the next version.

* Update the version in the documentation .rst files.  Currently there are 2 places with version numbers.

* Create a new release on GitHub: https://github.com/graphql-java/graphql-java/releases

* Go to Travis and select `More Options / Trigger Build`

* Add the following version number to the "Custom Config" screen

```
env:
  - RELEASE_VERSION="n.0-rc1"
```

* The above should cause the release to be synched to maven central automatically


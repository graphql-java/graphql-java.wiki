* The maintainers agree to make a release and determine the next version.

* Update the version in the documentation .rst files.  Currently there are 2 places with version numbers.

* Create a new release on GitHub: https://github.com/graphql-java/graphql-java/releases

* Go to Travis and select `More Options / Trigger Build` on master or the stable branch you wanna release

* Add the following version number to the "Custom Config" screen

```
env:
  - RELEASE_VERSION="n.0-rc1"
```

* When you are happy, run it with the `-rc1` bit and do it for real

* The above should cause the release to be synched to maven central automatically
(can be checked here: https://repo1.maven.org/maven2/com/graphql-java/graphql-java/)

* Create a branch of master called `vN` which will be used for documentation and hot fixes

# Releasing from a branch

If it is the first time the bugfix branch is released make sure the travis build script (`./travis-build.sh`) allows is.
The condition in the build script must be changed to  
```sh
[ "${TRAVIS_BRANCH}" = "???BRANCH_NAME???" ];
``` 

to publish it to bintray.


### Changes required for the public website (graphql-java.com)
* Copy [documentation/master](https://github.com/graphql-java/graphql-java-page/tree/master/content/documentation/master) into a new directory containing the new version name (example: **documentation/v11**)

* Update **latestVersions** and **latestDocs** global variables in the [graphql-java-page](https://github.com/graphql-java/graphql-java-page/blob/master/config.toml#L8-L9) repo.



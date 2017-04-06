1. The maintainers agree to make a release and determine the next version.

2. Create a new release in github: https://github.com/graphql-java/graphql-java/releases

3. checkout locally the correct version (probably just the latest master)

4. Build and deploy to bintray wit the correct version `./gradlew clean build bintrayUpload -DRELEASE_VERSION=<VERSION>`

5. Sync to maven central with via bintray (This may take several hours) (https://repo1.maven.org/maven2/com/graphql-java/graphql-java/)

6. Update README to mention the latest release (make sure to change everything the current version is mentioned, not just the beginning.)




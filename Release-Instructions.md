Steps to release AndroidSnooper's new version!

1.) take the `-SNAPSHOT` keyword from version and write release notes.
2.) update the `gradle.properties` with signing info. `signing.keyId`, `signing.password` and `signing.secretKeyRingFile` are the properties we need to update. **Don't commit this change**.
3.) run `./gradlew uploadArchives` to generate and push the artifacts to maven staging repo.
4.) Navigate to Nexus Repository Manager and promote your build.

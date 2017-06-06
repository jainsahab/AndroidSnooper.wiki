## Steps to release AndroidSnooper's new version!

* remove the `-SNAPSHOT` keyword from version and write release notes.
* update the `gradle.properties` with signing info. `signing.keyId`, `signing.password` and `signing.secretKeyRingFile` are the properties we need to update. **Don't commit this change**.
* run `./gradlew uploadArchives` to generate and push the artifacts to maven staging repo.
* Navigate to Nexus Repository Manager and promote your build.

Reference: [http://www.sonatype.org/nexus/2015/04/28/how-to-publish-your-open-source-library-to-maven-central/](http://www.sonatype.org/nexus/2015/04/28/how-to-publish-your-open-source-library-to-maven-central/)

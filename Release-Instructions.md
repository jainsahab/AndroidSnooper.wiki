## Steps to Release a New Version of AndroidSnooper

AndroidSnooper publishes 4 library artifacts under `com.github.jainsahab` to **Maven Central Portal** (`central.sonatype.com`) via GitHub Actions (`.github/workflows/release.yml`) and the `com.vanniktech.maven.publish` plugin:
* `Snooper`
* `Snooper-Okhttp`
* `Snooper-No-Op`
* `Snooper-Okhttp-No-Op`

---

### 1. Prepare the Release PR
1. Create a release branch from `master` (e.g., `release/v2.0.1`).
2. Update `VERSION_NAME` in `gradle.properties` to the target version (e.g., `2.0.1`).
3. Add the new version section to `RELEASE_NOTES.md` (and update version snippets in `README.md` if needed).
4. Optional local dry-run (requires no credentials or GPG key):
   ```bash
   ./gradlew publishToMavenLocal
   ```
   Verify `.aar`, `-sources.jar`, `-javadoc.jar`, and `.pom` under `~/.m2/repository/com/github/jainsahab/`.
5. Open a PR to `master`, wait for CI (`Build & Unit Tests`, `Run Lint`, `Run Instrumentation Tests`) to pass, and merge.

---

### 2. Trigger the Release Workflow

#### Option A: Automated Trigger (Recommended)
1. Go to **GitHub -> Releases -> Draft a new release** (or run `gh release create vX.Y.Z --target master`).
2. Create a tag matching `vX.Y.Z` (for example, `v2.0.1`) targeting `master`.
3. Add release notes and click **Publish release**.
4. Publishing the release automatically triggers `.github/workflows/release.yml` (`on: release: types: [published]`). The workflow strips the leading `v` from the tag and runs:
   ```bash
   ./gradlew publishAndReleaseToMavenCentral -PVERSION_NAME=X.Y.Z --no-configuration-cache
   ```

#### Option B: Manual Trigger (Fallback / Re-run)
If a publish run needs to be re-triggered (for example, after rotating a token or transient network failure):
1. Go to **GitHub -> Actions -> Release to Maven Central -> Run workflow**.
2. In **Use workflow from**, switch to **Tags** and select the release tag (e.g., `v2.0.1`).
3. Enter the version without the leading `v` (e.g., `2.0.1`) in **Version to publish**, then click **Run workflow**.

Or via GitHub CLI:
```bash
gh workflow run release.yml --ref v2.0.1 -f version=2.0.1
```

---

### 3. Verify Publication
1. Monitor the GitHub Actions run under **Actions -> Release to Maven Central**.
2. Check deployment validation and publishing status at [central.sonatype.com/publishing/deployments](https://central.sonatype.com/publishing/deployments).
3. Once status moves from `Publishing` to `Published` (typically 5-15 minutes), verify availability on Maven Central:
   `https://repo1.maven.org/maven2/com/github/jainsahab/Snooper/<VERSION>/`

---

### Prerequisites & Secret Rotation (One-Time Setup)
The release workflow expects 4 **Repository Secrets** under **Settings -> Secrets and variables -> Actions**:
* `MAVEN_CENTRAL_USERNAME`: Generated User Token username from `central.sonatype.com` (*Avatar -> View Account -> Generate User Token*).
* `MAVEN_CENTRAL_PASSWORD`: Generated User Token password from `central.sonatype.com`.
* `SIGNING_IN_MEMORY_KEY`: ASCII-armored GPG private key (`gpg --armor --export-secret-keys <KEY_ID>`).
* `SIGNING_IN_MEMORY_KEY_PASSWORD`: Passphrase for the GPG private key.

If you ever rotate the GPG key, make sure to publish the new public key to public keyservers so Maven Central can verify `.asc` signatures:
```bash
gpg --keyserver keyserver.ubuntu.com --send-keys <KEY_ID>
gpg --keyserver keys.openpgp.org --send-keys <KEY_ID>
```

Reference: [Maven Central Portal Publishing Documentation](https://central.sonatype.org/publish/publish-portal-guide/)

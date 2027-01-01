# Releasing

1. Set the release version in `pom.xml` (remove `-SNAPSHOT`)
2. Commit, push, and merge via PR; wait for CI to pass on the release commit
3. Publish a non-prerelease GitHub Release tagged `v<version>` and targeting that commit
4. The release workflow validates the tag, reruns CI at the tag, signs the artifacts,
   and publishes them to Maven Central

Maven Central publication is automatic; no separate portal approval is required.

CI and releases use the Maven Wrapper (`./mvnw`), which pins Maven 3.9.16. Do
not switch them to the runner's `mvn`: under Maven 3.10 the central-publishing
plugin (0.11.0) stages resolver files such as `_remote.repositories` and
`maven-metadata-local.xml` into the bundle, and Central rejects it with
"Bundle has content that does NOT have a .pom file".

To inspect the signed bundle CI would upload, run the Release workflow manually
(optionally with a throwaway `version`). It builds against an unreachable
Central URL with placeholder credentials and attaches `central-bundle.zip` as a
workflow artifact; nothing is published.

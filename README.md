# GitHub Action to build and release CIB seven Community projects

This action lets the maintainers of a [CIB seven Community Hub](https://github.com/cibseven-community-hub) project publish it themselves from GitHub Actions:

- **SNAPSHOT** versions go to [artifacts.cibseven.org](https://artifacts.cibseven.org/repository/community-snapshots).
- **Releases** go to [artifacts.cibseven.org](https://artifacts.cibseven.org/repository/community) and are
  uploaded to [Maven Central](https://central.sonatype.com). CIB reviews the upload in the Central Portal and
  publishes it there.

It runs the same Maven commands as the CIB seven Jenkins pipelines, so a project is published the same way whichever of the two is used.

## How it decides what to deploy

The version in the POM decides. The action never changes versions, never commits and never pushes.

| POM version      | `release-version` input | Result                                                                       |
| ---------------- | ----------------------- | ---------------------------------------------------------------------------- |
| `x.y.z-SNAPSHOT` | empty                   | Build, test, deploy the SNAPSHOT to artifacts.cibseven.org                   |
| `x.y.z-SNAPSHOT` | set                     | Fails: the release version is not in the POM                                 |
| `x.y.z`          | `x.y.z` or `vx.y.z`     | Build, test, scan, deploy to artifacts.cibseven.org, upload to Maven Central |
| `x.y.z`          | a different version     | Fails: the tag does not match the POM                                        |
| `x.y.z`          | empty                   | Build and test only (e.g. the push that merges a release PR)                 |

## Prerequisites

1. The project is in the [cibseven-community-hub](https://github.com/cibseven-community-hub) organization, so that it can read the organization secrets:
   `NEXUS_USR`, `NEXUS_PSW`, `COMMUNITY_HUB_MAVEN_CENTRAL_CP_USR`, `COMMUNITY_HUB_MAVEN_CENTRAL_CP_PSW`,
   `MAVEN_CENTRAL_GPG_SIGNING_KEY_SEC`, `MAVEN_CENTRAL_GPG_SIGNING_KEY_PASSPHRASE`.
2. The groupId is `org.cibseven.community` or below it (e.g. `org.cibseven.community.rest-client`).
3. The POM uses the community release parent, version 1.2.0 or later:

   ```xml
   <parent>
       <groupId>org.cibseven.community</groupId>
       <artifactId>release-parent</artifactId>
       <version><!-- Use the newest version available! --></version>
   </parent>
   ```

   It defines the repositories, the `sonatype-oss-release` profile (sources, javadoc, signing, Central Portal) and the `skip.cibseven.release` property that this action relies on.

## Add the workflow

Copy [example-workflows/deploy.yml](example-workflows/deploy.yml) to `.github/workflows/deploy.yml` in your
project and adapt the Java version and branch name.

```yaml
name: Deploy

on:
  push:
    branches: [main]
  release:
    # "released" fires for a normal release and when a pre-release is turned into a release,
    # never for a pre-release: a test release must not reach the release repositories.
    types: [released]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write # upload the Trivy results to code scanning
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: actions/setup-java@v6
        with:
          java-version: 17
          distribution: temurin
          cache: maven
      - uses: cibseven-community-hub/community-action-maven-release@v1
        with:
          release-version: ${{ github.event.release.tag_name }}
          nexus-usr: ${{ secrets.NEXUS_USR }}
          nexus-psw: ${{ secrets.NEXUS_PSW }}
          sonatype-central-portal-usr: ${{ secrets.COMMUNITY_HUB_MAVEN_CENTRAL_CP_USR }}
          sonatype-central-portal-psw: ${{ secrets.COMMUNITY_HUB_MAVEN_CENTRAL_CP_PSW }}
          gpg-private-key: ${{ secrets.MAVEN_CENTRAL_GPG_SIGNING_KEY_SEC }}
          maven-gpg-passphrase: ${{ secrets.MAVEN_CENTRAL_GPG_SIGNING_KEY_PASSPHRASE }}
```

The action never writes to the repository, so `contents: read` is enough. `security-events: write` is only needed to show the Trivy results under
**Security → Code scanning**; without it the upload is skipped with a warning.

## Release a new version

1. Open a pull request that sets the release version, e.g. `2.3.0-SNAPSHOT` → `2.3.0` (`mvn versions:set -DnewVersion=2.3.0 -DgenerateBackupPoms=false`), and merge it.
2. [Create a GitHub release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository) on that commit with the tag `2.3.0` (or `v2.3.0`). Publishing the release starts the deployment.
3. Check the run summary. The release is on artifacts.cibseven.org right away. On Maven Central it is validated and waits in the Central Portal until CIB publishes it: ask CIB in your release issue.
4. Open a pull request that sets the next development version, e.g. `2.4.0-SNAPSHOT`, and merge it.

Pre-releases are not deployed: the example workflow listens to `release` events of type `released`, which GitHub fires for a
normal release and when a pre-release is turned into a release, but never for a pre-release. Keep this type when you copy the
workflow; with `published`, a pre-release would deploy its version to the release repositories.

A release on Maven Central cannot be deleted or replaced once CIB has published it. Until then, CIB can drop the deployment in the Central Portal, for example when the run was started by mistake.

## Inputs

| Input                                                        | Default         | Meaning                                                                                       |
| ------------------------------------------------------------ | --------------- | --------------------------------------------------------------------------------------------- |
| `release-version`                                            |                 | Version to release, usually `${{ github.event.release.tag_name }}`. Empty deploys a SNAPSHOT. |
| `deploy-to-artifacts`                                        | `true`          | Deploy to artifacts.cibseven.org.                                                             |
| `deploy-to-maven-central`                                    | `true`          | Upload releases to Maven Central. SNAPSHOTs never go there.                                   |
| `run-tests`                                                  | `true`          | Run the tests before deploying.                                                               |
| `maven-additional-options`                                   |                 | Extra arguments for every Maven call, separated by spaces.                                    |
| `maven-build-options`                                        |                 | Extra arguments for the build only.                                                           |
| `maven-release-options`                                      |                 | Extra arguments for the deployments, e.g. `-DskipExamples`.                                   |
| `working-directory`                                          | `.`             | Directory with the root `pom.xml`.                                                            |
| `nexus-usr`, `nexus-psw`                                     |                 | artifacts.cibseven.org credentials.                                                           |
| `sonatype-central-portal-usr`, `sonatype-central-portal-psw` |                 | Central Portal user token.                                                                    |
| `maven-gpg-passphrase`                                       |                 | Passphrase of the signing key.                                                                |
| `gpg-private-key`                                            |                 | ASCII-armored signing key. Leave empty if `actions/setup-java` already imports it.            |
| `vulnerability-scan`                                         | `true`          | Scan the dependencies with Trivy before deploying.                                            |
| `vulnerability-severity`                                     | `HIGH,CRITICAL` | Severities that count as findings.                                                            |
| `vulnerability-fail-on`                                      | `release`       | When findings stop the deployment: `release`, `always` or `never`.                            |
| `vulnerability-ignore-unfixed`                               | `true`          | Ignore vulnerabilities without a fixed version.                                               |
| `upload-sarif`                                               | `true`          | Upload the Trivy results to GitHub code scanning.                                             |

### Additional Maven options

| Input                      | Added to                                       | Example                                        |
| -------------------------- | ---------------------------------------------- | ---------------------------------------------- |
| `maven-additional-options` | every Maven call (read version, build, deploy) | `-Pmy-profile` (a profile of the project)      |
| `maven-build-options`      | the build only (`clean install`)               | `license:check-file-header -Pregression-test`  |
| `maven-release-options`    | the deployments only (SNAPSHOT and release)    | `-DskipExamples` (do not publish the examples) |

Options are split at spaces and cannot contain quoted values with spaces. The deployments already run with
`-DskipTests` (the tests ran in the build). Options that set `autoPublish` are refused. The Maven wrapper
(`./mvnw`) is used when the project has one.

## Outputs

| Output                      | Meaning                                                        |
| --------------------------- | -------------------------------------------------------------- |
| `version`                   | Project version read from the POM.                             |
| `snapshot`                  | `true` if the version is a SNAPSHOT.                           |
| `deployed-to-artifacts`     | `true` if deployed to artifacts.cibseven.org.                  |
| `deployed-to-maven-central` | `true` if uploaded to Maven Central.                           |
| `vulnerabilities-found`     | `true` if Trivy found vulnerabilities of the given severities. |
| `sarif-file`                | Path of the Trivy SARIF report.                                |

## Vulnerability scan

After the build, [Trivy](https://trivy.dev) scans the Maven dependencies (`trivy fs --scanners vuln`, `target` folders skipped).

- All findings are uploaded to **Security → Code scanning** (category `trivy`).
- Findings of `vulnerability-severity` stop a release by default. For SNAPSHOTs they only produce a warning, so a new CVE does not stop the snapshot builds, but it must be dealt with before the next release.
- To accept a finding, add its ID to a `.trivyignore` file in the project root, with a comment that says why.

Trivy is downloaded from its GitHub release in a fixed version and checked against a SHA-256 checksum stored in `action.yml`. The action does not use `aquasecurity/trivy-action` or `aquasecurity/setup-trivy`, whose tags were hijacked in March 2026 (see the [Trivy security advisories](https://github.com/aquasecurity/trivy/security/advisories)).

## Migrating from v0.0.1 or from camunda-community-hub/community-action-maven-release

1. Change `uses:` to `cibseven-community-hub/community-action-maven-release@v1`.
2. Make sure the POM version is the release version when you create a GitHub release (see [Release a new version](#release-a-new-version)): the action no longer sets it from the tag.
3. Remove steps that commit or push the next development version: the action no longer does it either.
4. Remove the step that attaches a zip file to the GitHub release: the action no longer creates one. The GitHub release only has the source archives that GitHub adds; the binaries are on Maven Central and artifacts.cibseven.org.
5. Trigger releases with `release: types: [released]` instead of `published`, so that pre-releases are not deployed.
6. Remove the inputs that no longer exist (GitHub only warns about them, the run does not fail):

   | Removed input                                                        | Why                                                                                            |
   | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
   | `artifacts-pattern`, output `artifacts_archive_path`                 | No zip file is created for the GitHub release.                                                 |
   | `release-profile`, `central-release-profile`                         | The `sonatype-oss-release` profile of release-parent is always used.                           |
   | `maven-auto-release-after-close`                                     | Releases are never published automatically: CIB publishes them in the Central Portal.          |
   | `github-token`                                                       | Not needed: the action does not write to the repository.                                       |
   | `branch`                                                             | Not needed: the action does not commit the next development version.                           |
   | `maven-usr`, `maven-psw`, `maven-url` (camunda-community-hub action) | The legacy OSS Sonatype repository is shut down; use `sonatype-central-portal-usr` and `-psw`. |

The other inputs keep their names. Changed defaults: `deploy-to-artifacts` and `deploy-to-maven-central` are now `true` (as in the Jenkins pipelines), `release-version` is empty instead of `latest`, and `vulnerability-scan` is `true`, so HIGH or CRITICAL findings stop a release.

## Security

- Every input reaches the scripts through environment variables, so input values cannot inject shell code.
- Credentials are only available to the deploy steps, and the action leaves no credentials or keys on the runner after the run.
- Recommended: pin the actions to a commit SHA (Renovate can keep the pins up to date).

## Code owners of a community project

Each project should have a `.github/CODEOWNERS` file, and the default branch should require a review from code owners
(branch protection or ruleset: "Require a pull request before merging" and "Require review from Code Owners"). Without that
option, code owners are only asked for a review; they do not block the merge.

```
# The maintainers of the project review everything ...
*            @cibseven-community-hub/<project>-maintainers

# ... but workflows and the root POM need CIB.
/.github/    @cibseven-community-hub/cib-seven
/pom.xml     @cibseven-community-hub/cib-seven
```

The last matching line wins, so general rules go first. A pull request that touches files of several owners needs a review
from each of them. Code owners need write access to the repository.

## Releasing a new version of this action

1. Create a release with a new tag, e.g. `v1.0.1`.
2. Move the major tag to it: `git tag -f v1 v1.0.1 && git push -f origin v1`.

## Troubleshooting

Open an [issue](https://github.com/cibseven-community-hub/community-action-maven-release/issues) with a link
to the failed run.

# Jenkins to GitHub Actions migration

This migration was prepared for issue #3. The original Jenkins definitions are
retained below this directory for audit purposes and removed from their original
locations.

## Pipeline mappings

| Original | Archived copy | GitHub Actions workflow | Mapping |
| --- | --- | --- | --- |
| `/Jenkinsfile` | `.github/ci-archive/Jenkinsfile` | `.github/workflows/jenkins-root.yml` | Initializes Maven/Git environment values; preserves the explicitly disabled build and JAR archive/stash behavior. |
| `/matrixbuilds/Jenkinsfile` | `.github/ci-archive/matrixbuilds/Jenkinsfile` | `.github/workflows/jenkins-matrix-builds.yml` | Runs the Linux, Windows, and macOS/JDK matrix (excluding macOS/JDK 8), then artifact collection and the master-only Docker builds. |
| `/postnotifications/Jenkinsfile` | `.github/ci-archive/postnotifications/Jenkinsfile` | `.github/workflows/jenkins-post-notifications.yml` | Preserves build/deploy ordering, forced failure, stage/pipeline result messages, and cleanup. |

No Jenkins shared-library imports or calls were present, so no shared-library
logic required expansion.

## Triggers

The Jenkinsfiles did not declare triggers. Each replacement supports `push`,
`pull_request`, and manual `workflow_dispatch` execution so it can replace
typical Jenkins multibranch discovery while remaining manually runnable. The
Docker job retains the Jenkins `master` branch condition.

## Permissions and action pinning

Every workflow denies token permissions by default with `permissions: {}`.
Only jobs that check out repository content receive `contents: read`; all other
jobs retain no token permissions. No workflow writes repository or GitHub
resources. All third-party workflow steps are GitHub-maintained actions and are
pinned to full commit SHAs:

- `actions/checkout` v4.2.2
- `actions/setup-java` v4.7.1
- `actions/upload-artifact` v4.6.2
- `actions/download-artifact` v4.3.0

## Secrets, variables, and credentials

**Required secrets: none.**

**Required variables: none.**

The post-notification workflow optionally reads the repository variable
`FORCE_FAILURE`. Setting it to `true` forces its deploy step to fail. A manual
run can instead use the `force_failure` input.

The source Jenkins mail steps did not identify SMTP credentials or configuration.
Consequently, no secret mapping can be defined.

## Assumptions and limitations

- The repository currently contains no Maven project, Maven wrapper, Dockerfile,
  or application sources. The root initialization and matrix/Docker commands
  intentionally retain their Jenkins behavior and will fail until those inputs
  are supplied.
- Jenkins selected a configured Maven 3.8.1 installation. The replacements use
  the Maven installation on each GitHub-hosted runner because no project wrapper
  exists. Add a Maven wrapper to the application if exact Maven version
  reproducibility is required.
- Jenkins labels `linux`, `windows`, `macos`, and `docker` map to
  `ubuntu-latest`, `windows-latest`, `macos-latest`, and `ubuntu-latest`.
- Jenkins `archiveArtifacts`, `stash`, and test-result publication map to
  immutable GitHub Actions artifacts. Test XML is retained as an artifact but
  is not rendered as a GitHub check annotation.
- GitHub-hosted workspaces are ephemeral. The notification workflow nevertheless
  performs explicit cleanup to mirror `cleanWs`.
- Jenkins email delivery depends on controller-level SMTP/plugin configuration,
  which has no repository-defined equivalent. The replacement records the
  intended recipient and result URL in the job log; repository or organization
  notification policy must provide actual email delivery.
- Jenkins's `unstable` result has no direct GitHub Actions job conclusion and no
  source step can produce it, so no separate unstable notification is emitted.
- Artifact fingerprints/classifiers have no exact GitHub Actions equivalent;
  matrix coordinates are retained in artifact names.

## Validation

- YAML and workflow semantics: `actionlint` v1.7.7 passed with no findings.
- Action pinning: every `uses:` reference is a 40-character commit SHA, and
  each SHA was matched to the documented release tag with `git ls-remote`.
- CodeQL analysis for GitHub Actions: passed with zero alerts.
- Existing repository validation: none was present; the repository contained
  only a README and the three Jenkins definitions.
- Secret scan: passed with no secrets detected in any created or moved file.
- Dependency advisory lookup was unavailable because the environment did not
  provide the GitHub token required by that service.
- Runtime execution was not attempted because the application inputs described
  above are absent.

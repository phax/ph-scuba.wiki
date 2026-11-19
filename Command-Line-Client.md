# Command Line Client

The module `ph-scuba-cli` provides the executable JAR `ph-scuba-cli-<version>-shaded.jar` and the Docker image `phelger/scuba`.
It wraps `ScubaUploader` and `PhiveUploader`, so an upload from the command line runs through the same content checks as an upload via the API.

```bash
java -jar ph-scuba-cli-<version>-shaded.jar <command> [options]
```

## Selecting the Repository

Every command that works on a repository needs exactly one of:

| Option | Meaning |
|--------|---------|
| `--basedir DIR` | A local file system repository (type `localfs`). The directory must already exist - a typo never creates a new, empty repository. |
| `--toptoc TYPE` | Only with `--basedir`: the top-level ToC type, `none` (default) or `diver-xml`. |
| `--config FILE --repo ID` | The repository with the given ID from a ph-diver repository configuration file (namespace `urn:fdc:com:helger:diver:repoconfig:v1.0`). Only this repository is created. Commands that write require `writable="true"` in the configuration. |

The configuration supports the repository types `localfs`, `http` and `aws-s3` (ph-diver 4.4.0+):

```xml
<repositories xmlns="urn:fdc:com:helger:diver:repoconfig:v1.0">
  <repository id="central" type="http" writable="true">
    <property name="url">https://repo.example.org/diver/</property>
    <property name="username">uploader</property>
    <property name="password-key">diver.repo.password</property>
  </repository>
  <repository id="s3" type="aws-s3" writable="true" toptoc="diver-xml">
    <property name="bucket">my-bucket</property>
    <property name="prefix">diver/</property>
    <property name="region">eu-central-1</property>
  </repository>
</repositories>
```

| Type | Properties |
|------|------------|
| `localfs` | `basedir` (required) |
| `http` | `url` (required), `username` + `password-key` (Basic authentication), `bearertoken-key` (Bearer authentication), `allow-insecure` |
| `aws-s3` | `bucket` (required), `prefix`, `region`, `endpoint`, `path-style`, `profile`, `allow-insecure` |

Secrets are never part of the configuration:
* For `http`, `password-key` and `bearertoken-key` contain a [ph-config](https://github.com/phax/ph-commons/tree/master/ph-config) *key*. The client resolves it with `ConfigFactory.getDefaultConfig ()`, so the key `diver.repo.password` is taken from the system property `diver.repo.password`, the environment variable `DIVER_REPO_PASSWORD` (e.g. `docker run -e DIVER_REPO_PASSWORD=... phelger/scuba ...`) or an `application.properties` / `private-application.properties` file on the classpath.
* For `aws-s3`, the credentials come from the default credentials provider chain of the AWS SDK (environment variables, profile files, container and instance credentials) or from the profile named in `profile`.

Network URLs (`url`, `endpoint`) must use `https://`; `http://` is refused unless `allow-insecure` is `true`. The authentication header is also sent with the HTTP HEAD request of the existence check, so the overwrite protection works on authenticated servers.

See the [ph-diver README](https://github.com/phax/ph-diver#repository-configuration) for all details of the configuration format.

Hash values are always verified when the repository is read.

## Commands

| Command | Purpose |
|---------|---------|
| `upload COORDINATE FILE` | Check a file based on its file extension and upload it to `groupID:artifactID:version[:classifier]`. |
| `validate FILE...` | Check files like an upload does, without uploading them. The repository is optional and only needed to resolve references (VES, ZIP). |
| `exists COORDINATE EXTENSION` | Check if an artefact exists. |
| `ves add FILE` | Check a VES file and upload it. The coordinate is taken from the file. |
| `ves add-status FILE` | Check a VES status file and upload it. The coordinate is taken from the file. To change an existing status use `ves deprecate` or `ves validity`. |
| `ves deprecate VESID --author NAME [--reason TEXT] [--replacement VESID]` | Mark an existing VES as deprecated. The replacement must exist in the repository. |
| `ves validity VESID --author NAME [--from DATETIME] [--to DATETIME]` | Set the validity dates of an existing VES. |
| `ves latest GROUP:ARTIFACT` | Print the VESID of the latest version (including snapshots). |
| `ves latest-release GROUP:ARTIFACT` | Print the VESID of the latest release version (excluding snapshots). |
| `ves latest-active GROUP:ARTIFACT [--at DATETIME]` | Print the VESID of the latest version that is active according to its status at the given time (default: now). |

All commands support `-v`, `-q` (only warnings and errors) and `-h`.

With `-v` (`--verbose`) the client also prints the info messages of the libraries on the error output - e.g. which content check runs, which items are written to the repository and when the ToC is updated - as well as the stack trace of a technical error. Without it, only warnings and errors of the libraries are shown. An explicit `-Dorg.slf4j.simpleLogger.defaultLogLevel=...` (e.g. `debug`) on the `java` command line takes precedence.

The `ves latest*` commands print only the resolved VESID on the standard output, so that it can be used in scripts.
They use `VESLoaderPseudoVersionResolver` from phive, which needs the per-artefact ToC of the repository.
"Active" means "within the validity period of the status"; a deprecated VES is currently still considered active (see [phive#36](https://github.com/phax/phive/issues/36)).

Date and time values use the ISO 8601 format with offset, e.g. `2026-01-01T00:00:00Z`.

## Trust Measures

| Measure | How |
|---------|-----|
| Content check before writing | Every upload is checked by the content validator for its file extension. Files with an extension without a check are refused unless `--allow-unknown-extension` is used (`upload` only). |
| No silent overwrite | An existing artefact is only replaced with `--overwrite`. |
| Pinned input | `--expected-sha256 HEX` (all upload commands) refuses the upload if the SHA-256 hash value of the file differs. Without it, the hash value is printed for the record. |
| Integrity in the repository | ph-diver writes a `.sha256` file next to every artefact and verifies it on read. |
| Traceable status changes | `ves deprecate` and `ves validity` require `--author`, which is recorded in the status history. |
| Checked status changes | The modified status is checked like an uploaded `.status` file before it is written. |
| No accidental repository | `--basedir` must exist; configured repositories must be explicitly writable. |
| Secure transport | Remote repositories require `https://` unless `allow-insecure` is set; secrets come from ph-config (system properties, environment variables, properties files) or the AWS credential chain, never from the repository configuration file. |

A status whose hash value does not match its content is reported as a warning when it is modified.
`PhiveUploader.setFailOnStatusHashMismatch (true)` turns this into an error; the command line client does not enable it yet.

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success. Also for `ves deprecate` / `ves validity` when the status already had the requested values. |
| 1 | An expectation was not met: invalid content, hash value mismatch of the input, artefact or VES not found, no version matches. |
| 2 | Invalid command line (missing or contradicting options, invalid coordinate, missing file or directory). |
| 3 | Technical error: I/O, invalid repository configuration, failed write. |
| 4 | The artefact already exists and `--overwrite` was not used. |

## Docker

The image `phelger/scuba` contains the shaded JAR and uses `/data` as working directory:

```bash
docker run --rm -v "$PWD:/data" phelger/scuba upload --basedir repo com.example:schema:1.0.0 schema.xsd
```

The container runs as `root` by default, so files written to the mounted volume are owned by `root`; use `--user "$(id -u):$(id -g)"` to keep the ownership of the host user.

### Shell alias `scuba`

To call the Docker image like a locally installed command, add an alias to your `~/.zshrc`:

```zsh
# ph-scuba command line client via Docker (replace 1.2.0 with the version you want)
alias scuba='docker run --rm -v "$PWD:/data" --user "$(id -u):$(id -g)" phelger/scuba:1.2.0'
```

You may consider adding `export DOCKER_CLI_HINTS=false` to disable hints on the commandline after the commands.

Load it into the current shell with `source ~/.zshrc` (new shells pick it up automatically) and use it like the JAR:

```zsh
scuba --version
scuba upload --basedir repo com.example:schema:1.0.0 schema.xsd
scuba ves latest-release --config repoconfig.xml --repo central com.example:my-ves
```

Notes:
* Use single quotes in the alias definition. Then `$PWD`, `$(id -u)` and `$(id -g)` are evaluated each time the alias is used, not once when `~/.zshrc` is read - so the current directory is mounted, wherever you are.
* Only the current directory is visible in the container (as `/data`). All paths on the command line, including `--basedir`, `--config` and the `basedir` values inside the repository configuration, must be relative paths below the current directory. Absolute host paths do not exist in the container.
* Pin the image version (`phelger/scuba:1.2.0`) instead of using `latest`, so that an upload always runs with the client version you checked. Update the alias deliberately when a new version is released.
* Secrets for remote repositories are not available in the container by default. Pass the environment variables through with `-e NAME` (without a value, Docker takes the value from your shell), e.g. for an HTTP repository with `password-key` set to `diver.repo.password`:

  ```zsh
  alias scuba='docker run --rm -v "$PWD:/data" --user "$(id -u):$(id -g)" -e DIVER_REPO_PASSWORD phelger/scuba:1.2.0'
  ```

  For `aws-s3` repositories pass the AWS variables the same way, e.g. `-e AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY -e AWS_SESSION_TOKEN -e AWS_REGION`. Avoid `-e NAME=value` in the alias, because that writes the secret into `~/.zshrc`.

The image is built and pushed for `linux/amd64` and `linux/arm64` with `docker/build-all.sh` after `mvn clean install` of the released version.

To test a SNAPSHOT version, run `docker/build-all.sh --snapshot` after `mvn clean install`. It builds the image for the local platform only and loads it into the local Docker with the tag of the SNAPSHOT version, e.g. `phelger/scuba:1.2.0-SNAPSHOT`. Nothing is pushed and the `latest` tag is not touched. Use that tag in the alias to test it.

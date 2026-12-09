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
| `upload COORDINATE FILE` | Check a file based on its file extension and upload it to `groupID:artifactID:version[:classifier]`. The file must have a file extension. |
| `validate FILE...` | Check files like an upload does, without uploading them. The repository is optional and only needed to resolve references (VES, ZIP). |
| `exists COORDINATE EXTENSION` | Check if an artefact exists. |
| `versions GROUP:ARTIFACT` | Print the coordinates of all versions of an artefact from the ToC of the repository, one per line in ascending order. Works for any artefact, not only VES. |
| `ves add FILE` | Check a VES file and upload it. The coordinate is taken from the file. |
| `ves add-status FILE` | Check a VES status file and upload it. The coordinate is taken from the file, and the VES must exist. To change an existing status use `ves deprecate`, `ves undeprecate` or `ves validity`. With `--overwrite`, an existing status is only replaced if it passes the hash check and the new history starts with the unchanged existing history - history items may only be added (since 2.0.0). |
| `ves deprecate VESID --author NAME [--reason TEXT] [--replacement VESID] [--ignore-status-hash]` | Mark an existing VES as deprecated. The VES and the replacement must exist in the repository. |
| `ves undeprecate VESID --author NAME [--ignore-status-hash]` | Revert the deprecation of an existing VES. The deprecation reason and the replacement are removed. |
| `ves validity VESID --author NAME [--from DATETIME] [--to DATETIME] [--ignore-status-hash]` | Set the validity dates of an existing VES. If only one date is given, the other one is taken from the existing status, and the resulting "from" must not be after the resulting "to". |
| `generate-completion` | Print a bash/zsh completion script, e.g. `source <(java -jar ph-scuba-cli.jar generate-completion)`. |
| `ves latest GROUP:ARTIFACT` | Print the VESID of the latest version (including snapshots). |
| `ves latest-release GROUP:ARTIFACT` | Print the VESID of the latest release version (excluding snapshots). |
| `ves latest-active GROUP:ARTIFACT [--at DATETIME]` | Print the VESID of the latest version that is active according to its status at the given time (default: now). |

All commands support `-v`, `-q` (only warnings and errors) and `-h`. Put them after the command name, e.g. `ves latest -q ...` - the root command and `ves` itself only know `-h` and `-V`.

`upload` and `validate` support these options for the content check:

| Option | Default | Purpose |
|--------|---------|---------|
| `--zip-max-entries COUNT` | 100,000 | Maximum number of entries of a ZIP archive, including the entries of nested archives |
| `--zip-max-size BYTES` | 104,857,600 (100 MiB) | Maximum total uncompressed size of a ZIP archive, including nested archives |
| `--zip-max-depth DEPTH` | 10 | Maximum nesting depth of ZIP archives in a ZIP archive (0 = no nested archives) |
| `--compile-xsd` | off | Also compile XSD files. Includes and imports are only resolved against the other files of the same ZIP archive; any other reference is an error |
| `--max-content-size BYTES` | 20,971,520 (20 MiB) | Maximum size of a single file or ZIP archive entry that is checked (e.g. an XSD); ZIP archives as a whole are limited by `--zip-max-size` (since 2.0.0) |

The folder `__MACOSX/` that macOS adds to ZIP archives is always skipped.

`upload`, `ves add` and `ves add-status` support `--dry-run`: all checks are performed - the hash value, the content check, the conflict check against the repository and for `ves add-status` the history check - but nothing is written. The exit code is the same as for a real upload.

Each command first prints a headline with the product name and version (e.g. `ph-scuba 1.2.0`) like an info message, i.e. not with `-q`. The `ves latest*` commands print it on the error output. The help output (`--help`, `help <command>`) also starts with this headline.

With `-v` (`--verbose`) the client also prints the info messages of the libraries on the error output - e.g. which content check runs, which items are written to the repository and when the ToC is updated - as well as the stack trace of a technical error. Without it, only warnings and errors of the libraries are shown. An explicit `-Dorg.slf4j.simpleLogger.defaultLogLevel=...` (e.g. `debug`) on the `java` command line takes precedence.
The HTTP headers and wire data of Apache HttpClient are never logged, not even with `debug`, because they contain the credentials of HTTP repositories (the `Authorization` header). Do not lower the level of the loggers `org.apache.hc.client5.http.headers` and `org.apache.hc.client5.http.wire` in a CI pipeline, because the log would then contain the password.

The `ves latest*` and `versions` commands print only the resolved VESID or the coordinates on the standard output, so that it can be used in scripts.
They use `VESLoaderPseudoVersionResolver` from phive, which needs the per-artefact ToC of the repository.
"Active" means "within the validity period of the status"; a deprecated VES is currently still considered active (see [phive#36](https://github.com/phax/phive/issues/36)).

Date and time values use the ISO 8601 format with offset, e.g. `2026-01-01T00:00:00Z`.

## Example with a Configuration File

This example keeps a local repository and a remote HTTP repository in one configuration file and runs all commands from the directory that contains it:

```
work/
├── repoconfig.xml
├── repo/              (the local repository - must exist)
├── schema.xsd
└── my-ves-1.0.0.ves   (a VES that uses com.example:schema:1.0.0)
```

`repoconfig.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<repositories xmlns="urn:fdc:com:helger:diver:repoconfig:v1.0">
  <!-- Local repository; the base directory is relative to this file -->
  <repository id="local" type="localfs" writable="true" toptoc="diver-xml">
    <property name="basedir">repo</property>
  </repository>

  <!-- Remote repository; the password is resolved via the key "diver.repo.password",
       e.g. from the environment variable DIVER_REPO_PASSWORD -->
  <repository id="central" type="http" writable="true">
    <property name="url">https://repo.example.org/diver/</property>
    <property name="username">uploader</property>
    <property name="password-key">diver.repo.password</property>
  </repository>
</repositories>
```

The commands below use the [Docker alias](#shell-alias-scuba) `scuba`; with the JAR, replace `scuba` by `java -jar ph-scuba-cli-<version>-shaded.jar`.

Check the schema, then upload it with the hash value that was reviewed:

```zsh
$ scuba validate --config repoconfig.xml --repo local schema.xsd
ph-scuba 1.2.0
The file 'schema.xsd' is valid

$ scuba upload --config repoconfig.xml --repo local \
    --expected-sha256 ba8fd1ad1197482064cd42ce3fa27bb44974edfc7e47aa0fb226245b3b5220d2 \
    com.example:schema:1.0.0 schema.xsd
ph-scuba 1.2.0
The SHA-256 hash value of 'schema.xsd' matches the expected value ba8fd1ad1197482064cd42ce3fa27bb44974edfc7e47aa0fb226245b3b5220d2
Uploaded 'schema.xsd' as 'com.example:schema:1' with file extension '.xsd' to repository 'local'
```

ph-diver normalises versions, so `1.0.0` is shown and stored as `1`. Both forms refer to the same artefact.

Upload the VES that uses the schema - the coordinate is taken from the file - and query its latest release:

```zsh
$ scuba ves add --config repoconfig.xml --repo local my-ves-1.0.0.ves
ph-scuba 1.2.0
The SHA-256 hash value of 'my-ves-1.0.0.ves' is 58db90eafae4555b10cb53d283a94806a18f8cfc2c69edcbd0e145e67e4211ce
Uploaded 'my-ves-1.0.0.ves' as VES 'com.example:my-ves:1' to repository 'local'

$ scuba ves latest-release --config repoconfig.xml --repo local com.example:my-ves
ph-scuba 1.2.0
com.example:my-ves:1
```

Make the VES valid only from 2027 on, and check which version is active now and in 2027:

```zsh
$ scuba ves validity --config repoconfig.xml --repo local --author "Jane Doe" \
    --from 2027-01-01T00:00:00Z com.example:my-ves:1.0.0
ph-scuba 1.2.0
The VES 'com.example:my-ves:1' was updated with the provided validity dates

$ scuba ves latest-active --config repoconfig.xml --repo local com.example:my-ves
ph-scuba 1.2.0
[error] No version of 'com.example:my-ves' matches 'latest-active'

$ scuba ves latest-active --config repoconfig.xml --repo local --at 2027-06-01T00:00:00Z com.example:my-ves
ph-scuba 1.2.0
com.example:my-ves:1
```

A second upload of the same coordinate is refused with exit code 4:

```zsh
$ scuba upload --config repoconfig.xml --repo local com.example:schema:1.0.0 schema.xsd
ph-scuba 1.2.0
The SHA-256 hash value of 'schema.xsd' is ba8fd1ad1197482064cd42ce3fa27bb44974edfc7e47aa0fb226245b3b5220d2
[error] The artefact 'com.example:schema:1' with file extension '.xsd' already exists in the repository - use --overwrite to replace it
```

The local repository then contains:

```
repo/
├── toptoc-diver.xml (+ .sha256)
└── com/example/
    ├── schema/
    │   ├── toc-diver.xml (+ .sha256)
    │   └── 1/schema-1.xsd (+ .sha256)
    └── my-ves/
        ├── toc-diver.xml (+ .sha256)
        └── 1/
            ├── my-ves-1.ves (+ .sha256)
            └── my-ves-1.status (+ .sha256)
```

To use the remote repository, provide the password and select `central` - the commands are the same:

```zsh
$ export DIVER_REPO_PASSWORD='...'
$ scuba upload --config repoconfig.xml --repo central com.example:schema:1.0.0 schema.xsd
```

With the Docker alias, the variable must also be passed into the container (`-e DIVER_REPO_PASSWORD`, see below). Without a value, the repository is not created:

```zsh
$ scuba exists --config repoconfig.xml --repo central com.example:schema:1.0.0 xsd
ph-scuba 1.2.0
[error] in [central] The configuration key 'diver.repo.password' referenced by the property 'password-key' of repository 'central' has no value
[error] IllegalStateException: Failed to create the repository 'central' - see the messages above
```

## Trust Measures

| Measure | How |
|---------|-----|
| Content check before writing | Every upload is checked by the content validator for its file extension. Files with an extension without a check are refused unless `--allow-unknown-extension` is used (`upload` only). |
| No silent overwrite | An existing artefact is only replaced with `--overwrite`. |
| Pinned input | `--expected-sha256 HEX` (all upload commands) refuses the upload if the SHA-256 hash value of the file differs. Without it, the hash value is printed for the record. |
| Integrity in the repository | ph-diver writes a `.sha256` file next to every artefact and verifies it on read. |
| Traceable status changes | `ves deprecate`, `ves undeprecate` and `ves validity` require `--author`, which is recorded in the status history. |
| Checked status changes | The modified status is checked like an uploaded `.status` file before it is written. |
| No accidental repository | `--basedir` must exist; configured repositories must be explicitly writable. |
| Secure transport | Remote repositories require `https://` unless `allow-insecure` is set; secrets come from ph-config (system properties, environment variables, properties files) or the AWS credential chain, never from the repository configuration file. |

Since 2.0.0, a status whose hash value does not match its content, or cannot be verified (e.g. because the `.sha256` file is missing), is refused when it is modified, as it may have been tampered with (exit code 1).
`ves deprecate`, `ves undeprecate` and `ves validity` accept `--ignore-status-hash` to change such a status anyway - only use it for a repository you know to be correct. In the API, `PhiveUploader.setFailOnStatusHashMismatch (false)` does the same.

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success. Also for `ves deprecate` / `ves undeprecate` / `ves validity` when the status already had the requested values. |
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
With `--user` there is no home directory in the container, so the AWS SDK cannot find `~/.aws`. To use an AWS `profile`, mount the files and point the SDK to them, e.g. `-v "$HOME/.aws:/aws:ro" -e AWS_CONFIG_FILE=/aws/config -e AWS_SHARED_CREDENTIALS_FILE=/aws/credentials`.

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
* Optionally, mount the current directory under its own path instead of `/data`. Then absolute host paths below the current directory work as well (e.g. a path pasted from the file manager), and relative paths still work:

  ```zsh
  alias scuba='docker run --rm -v "$PWD:$PWD" -w "$PWD" --user "$(id -u):$(id -g)" phelger/scuba:1.2.0'
  ```

  Paths outside the current directory are still not visible. A call with such a path fails with "The file '...' does not exist" (exit code 2).
* Pin the image version (`phelger/scuba:1.2.0`) instead of using `latest`, so that an upload always runs with the client version you checked. Update the alias deliberately when a new version is released.
* Secrets for remote repositories are not available in the container by default. Pass the environment variables through with `-e NAME` (without a value, Docker takes the value from your shell), e.g. for an HTTP repository with `password-key` set to `diver.repo.password`:

  ```zsh
  alias scuba='docker run --rm -v "$PWD:/data" --user "$(id -u):$(id -g)" -e DIVER_REPO_PASSWORD phelger/scuba:1.2.0'
  ```

  For `aws-s3` repositories pass the AWS variables the same way, e.g. `-e AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY -e AWS_SESSION_TOKEN -e AWS_REGION`. Avoid `-e NAME=value` in the alias, because that writes the secret into `~/.zshrc`.

The image is built and pushed for `linux/amd64` and `linux/arm64` with `docker/build-all.sh [version]` (without the parameter, the version set in the script is used).
The `Dockerfile` always downloads the shaded JAR of the build argument `VERSION` (required) from the GitHub release - a local build is never used, so that no local files end up in the image.
The image contains an AOT cache of JDK 25 (classes loaded and linked ahead of time), created when the image is built by a training run (the content check of an XML Schema of the release) - every run starts considerably faster.

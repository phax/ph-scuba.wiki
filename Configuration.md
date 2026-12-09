# Configuration

## Storage Backend Selection

ph-scuba delegates actual storage to ph-diver's `IRepoStorage` implementations.
The consumer configures which backend(s) to use when creating the uploader.

### Local Filesystem

The simplest option, writing artifacts to a directory on disk.

```java
IRepoStorageWithToc storage = new RepoStorageLocalFileSystem (
    new File ("/path/to/repository"),
    ERepoWritable.WITH_WRITE,
    ERepoDeletable.WITH_DELETE
);
```

### HTTP Server

Uploads artifacts to a remote diver repository via HTTP PUT.

```java
IRepoStorageWithToc storage = new RepoStorageHttp (
    "https://repo.example.com/repository"
);
```

### AWS S3

Uploads artifacts to an S3 bucket.

```java
IRepoStorageWithToc storage = new RepoStorageS3 (
    s3Client,
    "my-bucket-name",
    "optional/key/prefix/"
);
```

### Storage Chain

Multiple backends can be combined.
Reads fall through in order; writes go to all writable storages.

## Uploader Configuration

`ScubaUploaderSettings` controls the upload behavior via chainable setters:

| Setting | Default | Description |
|---------|---------|-------------|
| `allowUploadWithUnknownExtension` | `false` | If `false`, uploads with a file extension that has no registered `IUploadContentValidatorSPI` are rejected. If `true`, they are allowed without content validation. |
| `allowOverwriteExisting` | `false` | If `false`, uploading to a key that already exists throws `RepoKeyAlreadyInUseException`. If `true`, the existing artifact is silently overwritten. |
| `zipWalkerSettings` | `null` | The limits for checking ZIP archives (`ZipWalkerSettings`: nesting depth, number of entries, total uncompressed size) of this uploader only. `null` uses the global limits of `ZipContentValidator.setSettings` (default: the defaults of `ZipWalkerSettings`, except for the total uncompressed size of 100 MiB instead of 1 GiB). Since 2.0.0. |
| `skipZipMacOsFolder` | `true` | If `true`, the entries of the folder `__MACOSX/` in the root of a ZIP archive (and of nested archives) are not checked. macOS adds metadata files with the names of the real files there (e.g. `__MACOSX/schema/._main.xsd`), which are no valid XML. Since 2.0.0. |
| `compileXsd` | `false` | If `true`, XSDs are also compiled, so that e.g. unknown types and broken includes are detected. Includes and imports are only resolved against the other files of the same ZIP archive; any other reference (a single uploaded XSD with an include, an `http(s)` or `file` location, another repository artefact) is an error. Since 2.0.0. |
| `maxContentBytes` | 20 MiB | The maximum size of a single content that is checked, e.g. an XSD or an entry of a ZIP archive. Larger content is refused before it is parsed. ZIP archives as a whole are limited by `zipWalkerSettings`. Since 2.0.0. |

`ScubaUploaderSettings` is part of `ph-scuba-api` (package `com.helger.scuba.api`, since 2.0.0; before in `com.helger.scuba.upload` of `ph-scuba-core`).
The settings are passed to the validator instances of the uploader (`UploadContentValidator (IRepoStorageWithToc, ScubaUploaderSettings)`) in the `IUploadContentValidatorInitContext`, so different uploaders in the same JVM can use different limits, and custom validators can read them as well.

Content validators are discovered automatically via Java `ServiceLoader` from all `IUploadContentValidatorSPI` implementations on the classpath. SHA-256 hashing, ToC management, and newline normalization are handled by the underlying ph-diver storage layer.


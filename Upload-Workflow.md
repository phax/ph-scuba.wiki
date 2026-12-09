# Upload Workflow

This page describes how artifacts flow through the ph-scuba upload pipeline.

## Overview

```
   Resource              Validate             Store
  ┌────────┐           ┌─────────┐          ┌───────────┐
  │ Input  │──resolve──│  SPI     │──write──▶│  Repo     │
  │ File   │           │  Check   │          │  Storage  │
  └────────┘           └─────────┘          └───────────┘
       │                    │                     │
       ▼                    ▼                     ▼
  DVRCoordinate       ServiceLoader          SHA-256 hash
  + file extension    dispatches by ext      + ToC update
```

## Step-by-Step

### 1. Identify the Artifact

The caller provides:
- A `DVRCoordinate` (group ID, artifact ID, version, optional classifier)
- The content to upload (as `IReadableResource` or byte array)
- The file extension is extracted from the resource path (e.g., `.xsd`, `.ves`, `.sch`); a resource without a file extension is refused
- File extensions are matched case-insensitively (`Schema.XSD` is checked like `schema.xsd`)
- The payload is read once, so that the checked content is exactly the uploaded content

### 2. Validate Content (Pre-Upload)

The core module (`ph-scuba-core`) loads all `IUploadContentValidatorSPI` implementations via `ServiceLoader` and finds the validator that handles the artifact's file extension.

**Validator dispatch** (replaces the `switch` in `CentralUploader._isContentValid()`):

| Extension | Validator | Module | What it checks |
|-----------|-----------|--------|----------------|
| `.xsd` | `XsdContentValidator` | ph-scuba-core | XML well-formedness, root element `schema` in W3C XSD namespace; a DOCTYPE with an internal subset is allowed like in phive, nothing external is loaded. Optionally (`compileXsd`) the XSD is compiled, with includes and imports resolved against the other files of the same ZIP archive only |
| `.sch` | `SchContentValidator` | ph-scuba-core | XML well-formedness, valid Schematron structure (e.g. patterns present, `test` attribute of asserts). `sch:include` is not resolved: the included files are not checked (warning) and the patterns may all come from them |
| `.xslt`, `.xsl` | `XsltContentValidator` | ph-scuba-core | XML well-formedness, root element `stylesheet` or `transform` in XSL Transform namespace |
| `.zip` | `ZipContentValidator` | ph-scuba-core | ZIP header, ZIP entry integrity + recursive content validation of entries, limits for nesting depth (10), entry count (100,000) and total uncompressed size (100 MiB since 2.0.0, before 1 GiB), changeable per uploader (`ScubaUploaderSettings.setZipWalkerSettings`) or globally (`ZipContentValidator.setSettings`); the folder `__MACOSX/` in the root of an archive is skipped by default |
| `.ves` | `VesContentValidator` | ph-scuba-phive | JAXB unmarshalling, SPDX license validation, requirement resolution, XSD catalog checks |
| `.status` | `VesStatusContentValidator` | ph-scuba-phive | JAXB unmarshalling, deprecation consistency, replacement VESID existence |

If no validator is registered for a file extension, the upload is rejected with an error.

**Recursive validation and context paths:**

Validation is handled by `UploadContentValidator` (implements `IUploadContentValidatorRegistry`), which is a standalone, reusable component separate from `ScubaUploader`. It supports nested context paths for hierarchical error reporting:

- Top-level: errors appear as-is (e.g., `"The root element name for XSD must be 'schema'"`)
- Inside a ZIP: errors are prefixed with the entry path (e.g., `"zip:schemas/my-schema.xsd: The root element name for XSD must be 'schema'"`)
- A ZIP inside a ZIP is walked as well, with the paths separated by `/` (e.g., `"zip:inner.zip/schemas/my-schema.xsd: ..."`), up to the configured nesting depth

Validators that need recursive dispatch (like `ZipContentValidator`) take the `IUploadContentValidatorRegistry` from the `IUploadContentValidatorInitContext` passed to the SPI method `init` and use it to validate nested entries.

The paths of all entries must be unique (since 2.0.0): a duplicate entry, or an entry whose path collides with an entry of a nested archive (e.g. `a.zip/b.xsd` next to a nested `a.zip` that contains `b.xsd`), is refused, as every reference to an entry must be unambiguous.

Each ZIP entry is validated with an `IUploadContainerContext` (since 2.0.0), which gives the validator the path of the entry and access to the other entries of the same (nested) archive.
The compiling XSD validator uses it to resolve relative `schemaLocation` values; a reference never leaves the archive of the entry.
The other entries are only read when a validator requests one (a second walk over the archive with the same limits).

### 3. Check for Duplicates

After content validation passes, the core checks whether a resource with the same `RepoStorageKeyOfArtefact` already exists in the repository. If so, the upload is rejected with a `RepoKeyAlreadyInUseException` (a checked `ScubaException`).

### 4. Write to Repository

1. The content is wrapped in an `IRepoStorageContent`
2. A `RepoStorageKeyOfArtefact` is derived from the coordinate and file extension
3. `IRepoStorage.write(key, content)` persists the artifact
4. A `.sha256` hash file is written alongside the artifact
5. The repository ToC is updated (via `RepoTopTocAuditor`)

## VES-Specific Workflows (ph-scuba-phive)

### Upload VES

1. Create `VesType` JAXB object with groupId, artifactId, version, name
2. Add licenses (validated against SPDX database)
3. Add requirements (referenced artifacts that must exist in repository)
4. Add schematrons/XSDs (validation rules)
5. Marshal to XML using `VES1Marshaller` with UNIX newline normalization
6. Upload via generic pipeline (extension `.ves`, content validated by `VesContentValidator` SPI)

### Upload VESStatus

1. Create `VesStatusType` JAXB object
2. Set deprecation info, validity dates, history items
3. Marshal to XML using `VESStatus1Marshaller` with UNIX newline normalization
4. Upload via generic pipeline (extension `.status`, content validated by `VesStatusContentValidator` SPI)

### Deprecate a VES

1. Read existing VESStatus from repository (or create new)
2. Set deprecated flag, reason, and optional replacement VESID
3. Record history item with timestamp and author
4. Write updated VESStatus back

### Revert a deprecation

1. Read the existing VESStatus from the repository; without a status or if not deprecated, nothing is changed
2. Clear the deprecated flag, the reason and the replacement VESID
3. Record history item with timestamp and author
4. Write updated VESStatus back

## Newline Normalization

XML content is normalized to UNIX newlines (`\n`) before upload.
This ensures consistent SHA-256 hashes across platforms, since the hash is computed on the stored bytes.

## Error Handling

Upload methods (`addResource`, `uploadResource`) declare both `IOException` and `ScubaException`. `ScubaException` is a checked exception; `RepoKeyAlreadyInUseException` extends it.
The methods of `PhiveUploader` (`addVES`, `addVESStatus` and the status changes) return an `EPhiveUploadResult` instead (since 2.0.0), e.g. `INVALID_CONTENT` or `ALREADY_EXISTS`, and only throw `IOException`.

Uploads can fail at multiple stages:

| Stage | Error | Exception |
|-------|-------|-----------|
| Resolve | Resource not found or without file extension | `IllegalArgumentException` |
| Resolve | Resource cannot be read | `IOException` |
| Validate | No SPI validator for extension | `ScubaException` (or allowed via settings) |
| Validate | Content invalid for extension | `ScubaException`, errors logged |
| Write | Duplicate key | `RepoKeyAlreadyInUseException` (`ScubaException`) |
| Write | Storage failure | `IOException` |

`deleteResource` throws an `IOException` if deleting fails. Note that ph-diver removes the version from the ToC of the group and artifact on every delete, even if other files of the same version (with a different file extension) remain.

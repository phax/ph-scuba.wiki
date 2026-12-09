# Module Structure

ph-scuba follows the established ph-* Maven multi-module pattern.

## Modules

```
ph-scuba-parent-pom (parent POM)
├── ph-scuba-bom           Bill of Materials for all ph-scuba artifacts
├── ph-scuba-api           Generic upload and content validation API (incl. SPI)
├── ph-scuba-core          Main business logic (upload pipeline)
├── ph-scuba-phive         Phive-specific content validators and VES upload logic
└── ph-scuba-cli           Command line client (executable JAR and Docker image)
```

---

### ph-scuba-bom

The BOM module lists all ph-scuba artifacts with their version in `<dependencyManagement>`. Consumers import it to manage the versions of all ph-scuba artifacts in one place:

```xml
<dependency>
  <groupId>com.helger.scuba</groupId>
  <artifactId>ph-scuba-bom</artifactId>
  <version>x.y.z</version>
  <type>pom</type>
  <scope>import</scope>
</dependency>
```

When a new module is added, it must also be added to the BOM.

---

### ph-scuba-api

The API module defines interfaces and value types with **no implementation dependencies**.

**Key responsibilities:**
- Generic upload interface (`IScubaUploader`) - abstract contract for uploading artifacts
- **Content validation SPI** - a Java `ServiceLoader` interface (`IUploadContentValidatorSPI`) that allows modules to register content validators for specific file extensions
- **Content validator registry** (`IUploadContentValidatorRegistry`) - dispatch interface for validating content with context path support, enabling recursive/nested validation (e.g., ZIP entries)
- **Container context** (`IUploadContainerContext`, since 2.0.0) - gives a validator access to the other entries of the container (ZIP archive) of the validated content, e.g. to resolve XSD includes

**Content Validation SPI:**

The SPI mirrors the dispatch logic currently in `CentralUploader._isContentValid()`. Instead of a hard-coded `switch` on file extension, validators are discovered at runtime via `ServiceLoader`:

```java
// Defined in ph-scuba-api
public interface IUploadContentValidatorSPI
{
  // Which file extensions does this validator handle?
  // e.g. ".xsd", ".sch", ".xslt", ".zip", ".ves", ".status"
  ICommonsSet <String> getSupportedFileExtensions ();

  // Validate the content of a file with the given extension
  // Returns true if the content is valid for this file type
  boolean isValidContent (String sFileExt, InputStream aIS, ErrorList aErrorList) throws IOException;

  // Same, for content inside a container (e.g. a ZIP entry). The default ignores the container.
  default boolean isValidContent (String sFileExt, InputStream aIS, IUploadContainerContext aContainer, ErrorList aErrorList) throws IOException;
}
```

The SPI creates a **reverse dependency** - `ph-scuba-api` defines the contract, implementations register via `META-INF/services` without any compile-time coupling from API to implementation:

```
ph-scuba-api                            ph-scuba-core
┌────────────────────────────┐          ┌─────────────────────────────────┐
│ IUploadContentValidatorSPI │◄── SPI ──│ XsdContentValidator             │
│                            │          │ SchContentValidator             │
│                            │          │ XsltContentValidator            │
│                            │          │ ZipContentValidator             │
└────────────────────────────┘          └─────────────────────────────────┘
                                          META-INF/services/
                                            com.helger.scuba.api.spi
                                              .IUploadContentValidatorSPI

                                        ph-scuba-phive
                                        ┌─────────────────────────────────┐
                                  SPI ──│ VesContentValidator             │
                                        │ VesStatusContentValidator       │
                                        └─────────────────────────────────┘
                                          META-INF/services/
                                            com.helger.scuba.api.spi
                                              .IUploadContentValidatorSPI
```

**Dependencies:**
- `ph-diver-api` - for `DVRCoordinate`, `DVRVersion`
- `ph-commons` - for base utilities (`IReadableResource`, `ICommonsSet`, etc.)

---

### ph-scuba-core

The core module provides the **main business logic** and default implementation of the upload pipeline.

**Key responsibilities:**
- Concrete uploader implementation (`ScubaUploader`) backed by `IRepoStorage`
- **`UploadContentValidator`** - a reusable, standalone class that loads all `IUploadContentValidatorSPI` implementations via `ServiceLoader` and dispatches validation by file extension. Supports nested context paths for hierarchical error reporting (e.g., validating files inside ZIP archives).
- Duplicate detection (reject if key already exists, throws `ScubaException`)

**Built-in content validators** (registered via SPI from this module):
- `.xsd` - XML Schema: XML well-formedness + root element `schema` in `http://www.w3.org/2001/XMLSchema` namespace; like phive, a DOCTYPE with an internal subset is allowed (e.g. the xmldsig XSD of UBL 2.1), but external DTDs and external entities are never loaded; optionally (`ScubaUploaderSettings.setCompileXsd`) the XSD is compiled, resolving includes and imports against the other files of the same ZIP archive only
- `.sch` - Schematron: XML well-formedness and Schematron structure check; `sch:include` is not resolved, so included files are not checked
- `.xslt`, `.xsl` - XSLT: XML well-formedness + root element `stylesheet` or `transform` in `http://www.w3.org/1999/XSL/Transform` namespace
- `.zip` - ZIP: ZIP header check, entry integrity verification + **recursive content validation** of entries via `IUploadContentValidatorRegistry`; the archive is walked with `ZipWalker` from ph-commons (`com.helger.io.zip`), which handles nested ZIP archives itself and applies the limits of `ZipWalkerSettings` for the nesting depth, the number of entries and the total uncompressed size (changeable per uploader with `ScubaUploaderSettings.setZipWalkerSettings` or globally with `ZipContentValidator.setSettings`); the folder `__MACOSX/` in the root of an archive is skipped by default (`setSkipZipMacOsFolder`)

These are the generic validators from `CentralUploadValidator` that have **no phive dependency**.

**Dependencies:**
- `ph-scuba-api`
- `ph-diver-repo` - for `IRepoStorage`, `RepoStorageKeyOfArtefact`, ToC support
- `ph-xml` - for `DOMReader`, `XMLHelper` (XML well-formedness checks)

---

### ph-scuba-phive

Implements `IUploadContentValidatorSPI` for **phive-specific file types** and provides VES/VESStatus upload convenience logic.

This module exists as a separate submodule because the VES and VESStatus validation requires phive dependencies (`phive-ves-model`, `phive-ves-engine`) which should not be pulled into the generic core.

**Content validators** (registered via SPI):
- `.ves` - VES definition validation:
  - JAXB unmarshalling via `VES1Marshaller`
  - SPDX license ID validation (uniqueness + valid IDs); `SPDXHelper.getAllSpdxEntries ()` lists all licenses of the contained SPDX list (ID and name, sorted by ID), e.g. for a selection in a UI
  - License name cross-check
  - Eager requirement loading via `VESLoader` (all required artifacts must exist)
  - Optional `IVESRequirementResolver` (`setRequirementResolver`, default none) for requirements that are not in the repository, e.g. rule sets built into the executing application. The repository has precedence
  - XSD catalog entry resolution
- `.status` - VES status validation:
  - JAXB unmarshalling via `VESStatus1Marshaller`
  - Deprecation consistency (reason only if deprecated flag is set)
  - Replacement VESID existence check

**VES upload convenience** (ported from `CentralUploader`):
- `addVES(VesType)` - marshal and upload VES XML
- `addVESStatus(VesStatusType)` - marshal and upload VESStatus XML
- `setVESDeprecated(DVRCoordinate, reason, replacement)` - read/update/write status
- `setVESNotDeprecated(DVRCoordinate)` - revert a deprecation; clears the deprecation reason and the replacement, `UNCHANGED` if the VES is not deprecated
- `setVESValidityDate(DVRCoordinate, validFrom, validTo)` - read/update/write status
- The modified status of `setVESDeprecated` / `setVESNotDeprecated` / `setVESValidityDate` is checked by the `.status` content validator before it is written; failures throw an `IllegalStateException`
- `setVESDeprecated` / `setVESNotDeprecated` / `setVESValidityDate` require the VES to exist in the repository, so that no status (and no ToC entry) is written for a missing VES
- `setRequirementResolver(IVESRequirementResolver)` - sets the requirement resolver on the `.ves` content validator of the underlying `ScubaUploader`
- `setAuthor(String)` - the author recorded in the status history (default `ph-scuba-phive`)
- `setFailOnStatusHashMismatch(boolean)` - refuse to modify a status whose hash value does not match or cannot be verified (default: only warn on a mismatch)
- UNIX newline normalization via `_getUnifiedMarshaller()` pattern

**Dependencies:**
- `ph-scuba-api` (SPI interface)
- `ph-scuba-core` (core upload logic)
- `phive-ves-model` - for `VES1Marshaller`, `VESStatus1Marshaller`, JAXB types (`VesType`, `VesStatusType`)
- `phive-ves-engine` - for `VESLoader`, `DefaultVESLoaderXSD`, `DefaultVESLoaderSchematron`
- `phive-api` - for `IValidationExecutorSetStatus`, `ValidationExecutorSetStatus`

---

### ph-scuba-cli

The command line client, based on picocli. It is built as an executable shaded JAR and as the Docker image `phelger/scuba`. See [[Command Line Client]] for the commands.

It is an application, not a library, so it is not part of `ph-scuba-bom`.

**Dependencies:**
- `ph-scuba-core` and `ph-scuba-phive`
- `ph-diver-repo-config` - for selecting the repository via `--config` / `--basedir`
- `ph-diver-repo-http` and `ph-diver-repo-s3` - for the repository types `http` and `aws-s3` (`RepoStorageFactoryHttp`, `RepoStorageFactoryS3`)
- `phive-ves-engine` - for `VESLoaderPseudoVersionResolver` (`ves latest*`)
- `picocli`

---

## Dependency Graph

```
ph-diver-api ◄──── ph-scuba-api (defines IUploadContentValidatorSPI)
                        ▲
                        │
ph-diver-repo ◄─── ph-scuba-core (core: loads SPI, built-in .xsd/.sch/.xslt/.xsl/.zip validators)
ph-xml ◄───────┘        ▲
                        │
                  ph-scuba-phive ◄──── ph-scuba-cli ───► ph-diver-repo-config
                  (SPI: .ves/.status)      (picocli)
                        │
                        ▼
              phive-ves-model
              phive-ves-engine
              phive-api
```

## Maven Parent POM

The parent POM:
- Inherits from `com.helger:parent-pom:3.2.0`
- GroupId: `com.helger.scuba`
- Imports the ph-commons, ph-web, ph-diver, phive, ph-schematron and JAXB BOMs via `<dependencyManagement>`
- Manages the `junit` version, which is not part of the imported BOMs
- Shared plugin configuration (compiler, surefire, etc.) is inherited from parent-pom

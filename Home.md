# Welcome to the OctoPublisher Wiki

**OctoPublisher** (`octopublish`) is a high-performance, resilient multi-store publishing CLI and deployment automation engine built with modern **.NET 10**.

Designed specifically for cross-platform applications and continuous integration workflows (GitHub Actions, GitLab CI, Azure DevOps), OctoPublisher streamlines and automates the release lifecycle to Microsoft Store and Google Play without fragile shell scripts or complex manual tooling.

---

### Key Capabilities

- **Zero-Dependency Single Binaries**: Ready-to-run self-contained binaries available for Windows x64, Linux x64, and macOS Apple Silicon (ARM64).
- **Official .NET Tool**: Installable globally via NuGet with `dotnet tool install -g OctoPublisher`.
- **Microsoft Store Ingestion Engine**:
  - Full automated lifecycle: draft creation, SAS blob upload, localized release notes, certification submission.
  - Automatic MSIX-to-ZIP container encapsulation required by Microsoft Partner Center.
  - Resilient Azure Blob chunked uploads with signature sanitization (`+` to `%2B`).
  - Safe skip detection: prevents destructive 409 Conflict overwrites when a submission is already undergoing certification or publishing.
  - Stale draft pruning (`delete-draft`) to unblock locked application pipelines.
- **Google Play Publishing Module**: Direct deployment of Android App Bundles (.aab) and APKs to specified tracks (internal, alpha, beta, production).
- **Engineering-Grade Terminal UI**: Built-in Fluent terminal aesthetics with real-time transfer speeds, progress bars, zero distracting emojis, and strict exit code contracts for CI/CD scripting.

---

### Quick Start

#### 1. Install Global Tool

```bash
dotnet tool install -g OctoPublisher
```

Verify installation:

```bash
octopublish --version
```

#### 2. Publish to Microsoft Store in CI/CD

```bash
octopublish mstore publish \
  --package "./bin/Release/MyApp.msix" \
  --app-id "9NZXP5WR803J" \
  --tenant-id "$STORE_TENANT_ID" \
  --client-id "$STORE_CLIENT_ID" \
  --client-secret "$STORE_CLIENT_SECRET" \
  --notes-dir "./packaging/whatsnew"
```

---

### Wiki Navigation

- [Installation Guide](Installation): Package managers, standalone binaries, and shell setup.
- [Microsoft Store Module](Microsoft-Store): Partner Center credentials, publishing options, localized listings, and draft management.
- [Google Play Module](Google-Play): Service account configuration and Android tracks.
- [Configuration](Configuration): Local `.octopublish.json`, global `~/.octo/mstore.json`, and environment variable precedence.
- [CI/CD Integration](CI-CD-Integration): Copy-paste workflow recipes for GitHub Actions.
- [Troubleshooting & FAQ](Troubleshooting): Solutions for HTTP 409, authentication failures, and SAS upload nuances.
- [Architecture & Design](Architecture): Modular architecture, test coverage, and engineering principles.

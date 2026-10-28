# Architecture & Design

OctoPublisher is structured as a modular .NET 10 solution, emphasizing high reliability, zero runtime external dependencies, and strict separation of concerns.

---

### Solution Layout

```text
OctoPublisher/
|-- src/
|   |-- Octo.Common/
|   |   |-- Terminal aesthetics (AnsiTerminal)
|   |   |-- Result contracts (PublisherResult)
|   |   |-- Zero comments, strictly typed models
|   |-- Octo.MStore/
|   |   |-- Dev Center Ingestion API client (MStoreClient)
|   |   |-- Azure AD OAuth2 Token Service (MStoreTokenService)
|   |   |-- Resilient Azure Blob Uploader (AzureBlobUploader)
|   |   |-- Listing & Release Notes Manager (MStoreListingManager)
|   |-- Octo.PlayStore/
|   |   |-- Google Play Developer API v3 Integration
|   |-- OctoPublisher.Cli/
|   |   |-- Entrypoint (Program.cs)
|   |   |-- Command dispatchers & option parsers
|-- tests/
|   |-- OctoPublisher.Tests/
|   |   |-- 46 automated unit and end-to-end integration tests
```

---

### Key Design Principles

1. **Zero External Runtime Heavyweights**:
   - Uses native `System.Net.Http.HttpClient` and `System.Text.Json`.
   - No heavyweight third-party CLI or blob storage SDK dependencies to keep binary size compact and startup times under 50ms.

2. **Automated Error Resilience**:
   - Azure AD OAuth2 tokens are cached in memory until 5 minutes before expiration (`expires_in`).
   - Exponential backoff with retry policy for transient Azure Blob storage network interruptions.

3. **Strict Zero-Comments Standard**:
   - The entire codebase adheres to self-documenting code without commented-out code or inline noise, keeping the codebase pristine and maintainable.

4. **100% Test Verification**:
   - Comprehensive test suite covering argument parsing, SAS encoding, token caching, credential precedence, listing management, and simulated end-to-end publishing lifecycles.

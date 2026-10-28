# Troubleshooting & FAQ

Common scenarios, edge cases, and error resolutions when publishing with OctoPublisher.

---

### 1. HTTP 409 Conflict: Submission already in progress

#### Symptom:
Partner Center returns:
```text
409 Conflict: An active submission already exists and cannot be modified.
```

#### Explanation:
Microsoft Partner Center only allows one submission per application at a time. If an existing submission is currently in `Certification` or `Publishing`, the API will not allow creating a new draft until the previous one finishes certification or is cancelled by Microsoft Support.

#### How OctoPublisher handles this:
When `octopublish mstore publish` detects that the latest submission is already in `Release` or `Certification` state, it will log:
```text
[*] Active submission <id> is currently in Release/Certification. Safe skip.
```
and exit cleanly with exit code `0`. This prevents failing CI/CD builds when an update is already being processed by Microsoft.

If you have an uncommitted draft in `PendingCommit` that was left behind by a failed manual test, you can delete it with:
```bash
octopublish mstore delete-draft --app-id "<your-app-id>"
```

---

### 2. HTTP 403 / 401: Azure AD Authentication Failure

#### Symptom:
```text
[x] Azure AD OAuth authentication failed: invalid_client / unauthorized_client
```

#### Checklist:
1. Verify that your Azure AD Client Secret has not expired in the Azure Portal.
2. Ensure the Azure AD application is linked to Partner Center under:
   `Partner Center -> Account settings -> User management -> Azure AD applications`.
3. Confirm that the Azure AD application has the **Manager** or **Developer** role assigned in Partner Center.

---

### 3. Azure Blob SAS Upload Error: Signature Mismatch

#### Symptom:
When uploading package chunks to the SAS URL:
```text
403 Server failed to authenticate the request. Signature did not match.
```

#### Technical Detail:
Partner Center SAS tokens frequently contain `+` characters in the `sig=` parameter. If an HTTP client sends raw `+`, Azure storage decodes `+` into a space (` `) and rejects the upload with a signature mismatch.

#### Resolution:
OctoPublisher automatically handles URL-encoding by sanitizing all SAS upload URLs (`uploadUrl.Replace("+", "%2B")`) before dispatching PUT requests.

---

### 4. MSIX File Upload Rejected by Partner Center

#### Technical Detail:
Partner Center Ingestion API does not accept raw `.msix` files directly on blob upload; it expects a `.zip` archive containing the `.msix` matching the filename specified in the submission payload.

#### Resolution:
OctoPublisher's `AzureBlobUploader` automatically detects raw `.msix` files, wraps them into an in-memory or temporary `.zip` container, and uploads the archive transparently. No manual zipping is required.

---

### 5. Exit Codes Reference

| Exit Code | Meaning |
| :--- | :--- |
| `0` | Success or safe skip (nothing broke, CI/CD proceeds) |
| `1` | Fatal error (missing arguments, network crash, API rejection) |
| `2` | Bad argument / validation error |

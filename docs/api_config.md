# API Configuration

Use this page as the single source of truth for API sender configuration, regardless of whether running PowerShell or Python implementations.

> **Version Compatibility**
>
> This guidance reflects the behaviour and configuration options available in `api_payload_sender.ps1 v0.5.2` and later. Earlier pilot releases may differ in areas such as staging table names, authentication options, proxy support, and delta payload handling. 【1-964913】

As the project remains in pilot/alpha stages, documentation may occasionally lag behind active development. Colleague feedback and improvements are welcomed.

---

# Required Values (DfE / Environment)

Obtain the following values from the DfE API Portal.

## TEST Environment

Use when validating configuration and connectivity:

- https://pp-find-and-use-an-api.education.gov.uk/api/children-in-social-care-data-receiver-test-1

## Production/Live Environment

Use only after successful testing and local sign-off:

- https://beta-find-and-use-an-api.education.gov.uk/find-an-api

## Required DfE Values

These obtained via the DfE API portal and your subscriptions there. Guidance available from the DfE project team if unable to access. 

```text
API_ENDPOINT
SUPPLIER_KEY
TOKEN_ENDPOINT
CLIENT_ID
CLIENT_SECRET
SCOPE
```

You will also require access to the SSD reporting database hosting the API staging table. 【2-08e799】【1-964913】

---

# Python Runtime Configuration

The Python implementation can either:

- Read settings directly from code variables; or
- Read settings from a `.env` file.

Example:

```ini
DB_CONNECTION_STRING=Driver={ODBC Driver 17 for SQL Server};Server=SERVER\INSTANCE;Database=HDM_Local;Trusted_Connection=yes;

API_ENDPOINT=https://...
SUPPLIER_KEY=...
TOKEN_ENDPOINT=...
CLIENT_ID=...
CLIENT_SECRET=...
SCOPE=...
```

Keep `.env` files and database credentials restricted to authorised users and service accounts only. Use operating system permissions where appropriate. 【2-08e799】

---

# PowerShell Runtime Configuration

## DfE API Settings

Populate the API configuration block using values provided by the DfE portal:

```powershell
# Test endpoint
$api_endpoint = "https://pp-api.education.gov.uk/children-in-social-care-data-receiver-test/1"

# Production endpoint
# $api_endpoint = "https://pp-api.education.gov.uk/children-in-social-care-data-receiver/1"

$supplier_key  = "SUBSCRIPTION_PRIMARY_KEY_CODE"

$token_endpoint = "OAUTH_TOKEN_ENDPOINT"
$client_id      = "OAUTH_CLIENT_ID_CODE"
$client_secret  = "NATIVE_OAUTH_PRIMARY_KEY_CODE"
$scope          = "OAUTH_SCOPE_LINK"
```

The script validates that placeholder values have been replaced before attempting authentication. 【1-964913】

---

## Local Authority Configuration

Configure the following values:

```powershell
$la_code = "000"

$server = "ESLLREPORTS04V"
$database = "HDM_Local"

$api_data_staging_table = "ssd_api_data_staging_test"
```

| Setting | Description |
|----------|-------------|
| `la_code` | Three-digit Local Authority code |
| `server` | SQL Server instance hosting SSD reporting data |
| `database` | SSD reporting database |
| `api_data_staging_table` | API staging table used by sender |

【1-964913】

---

# Runtime Modes

## Internal Test Mode

Internal test mode performs all local processing while skipping API submission.

```powershell
-InternalTest
```

When enabled:

- SQL reads still occur
- Payload generation still occurs
- Validation still occurs
- No external API calls are made

Recommended during initial installation and troubleshooting. 【1-964913】

---

## Hard-Coded Test Record Mode

The script includes a built-in synthetic child record for connectivity testing.

```powershell
-UseTestRecord
```

When enabled:

- SQL Server records are not read
- A single synthetic payload is generated
- API connectivity can be tested safely

The current script defaults to enabling this mode unless explicitly disabled. 【1-964913】

To submit records from SQL Server:

```powershell
-UseTestRecord:$false
```

---

## Full Payload Mode

Uses the staging table column:

```text
json_payload
```

Run with:

```powershell
-Phase full
```

All pending payload data is submitted. 【1-964913】

---

## Delta Payload Mode

Uses:

```text
partial_json_payload
```

Run with:

```powershell
-Phase deltas
```

The script:

1. Compares `json_payload` against `previous_json_payload`
2. Generates minimal change payloads
3. Populates `partial_json_payload`
4. Sends only changed content

This reduces payload size and supports incremental updates. 【1-964913】

---

# Database Authentication

The PowerShell sender supports both Windows Authentication and SQL Authentication.

## Windows Authentication (Default)

```powershell
-UseIntegratedSecurityDbConnection
```

Uses the current Windows user or scheduled task service account.

No SQL credentials are required. 【1-964913】

---

## SQL Authentication

```powershell
-UseIntegratedSecurityDbConnection:$false
-DbUser username
-DbPassword password
```

Credential lookup order is:

1. Explicit command-line parameters
2. Local script overrides
3. Environment variables

Environment variable examples:

```powershell
$env:DB_USER
$env:DB_PASSWORD
```

【1-964913】

---

# Proxy Configuration

Some Local Authorities require API traffic to pass through an authenticated web proxy.

## Local Authority Default Proxy

Configure within the script:

```powershell
$la_proxy = "http://proxy.myla.local:8080"
```

【1-964913】

---

## Explicit Proxy

```powershell
-Proxy "http://proxy.myla.local:8080"
```

---

## Windows Credential Authentication

```powershell
-ProxyUseDefaultCredentials
```

Uses the currently logged-on Windows account for proxy authentication. 【1-964913】

---

## Explicit Proxy Credentials

```powershell
$pcred = Get-Credential

-ProxyCredential $pcred
```

【1-964913】

---

# Table and Schema Expectations

The sender expects an SSD API staging table containing at least the following fields:

```text
person_id
json_payload
previous_json_payload
partial_json_payload
current_hash
previous_hash
row_state
submission_status
api_response
submission_timestamp
```

These are populated and maintained by the wider API staging process and are subsequently updated by the sender during successful or failed submissions. 【2-08e799】【1-964913】

---

# Supported Staging Tables

## Test / Development

```text
ssd_api_data_staging_test
```

Current default non-live table. 【1-964913】

## Production

```text
ssd_api_data_staging
```

Production operational table. 【2-08e799】【1-964913】

## Legacy Naming

Previous documentation may refer to:

```text
ssd_api_data_staging_anon
```

Current releases use:

```text
ssd_api_data_staging_test
```

instead. 【1-964913】

---

# Submission Status Values

The sender processes records whose status is:

```text
pending
error
```

After successful submission:

```text
submission_status = sent
```

The sender also updates:

```text
api_response
submission_timestamp
previous_hash
previous_json_payload
row_state
```

to reflect successful processing. 【1-964913】

---

# PowerShell Requirements

Minimum requirements:

- Windows PowerShell 5.1 or later
- TLS 1.2 support
- Network connectivity to SQL Server
- Network connectivity to DfE API endpoints
- FullLanguage PowerShell mode

The sender validates language mode at startup and will terminate when running under constrained language policies. 【1-964913】

Some environments may require:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

prior to execution. 【1-964913】

---

# Batch Processing Defaults

Current defaults:

```powershell
-Phase full
-BatchSize 100
-ApiTimeout 20
```

Parameter limits:

| Parameter | Range |
|------------|---------|
| BatchSize | 1-100 |
| ApiTimeout | 5-60 seconds |

The sender additionally implements:

- Exponential backoff retry logic
- Retry-After header support
- API throttling protection
- Batch submission pacing
- Automatic OAuth token acquisition

【1-964913】

---

# Recommended Initial Testing Sequence

1. Configure DfE API credentials.
2. Configure SQL connectivity.
3. Configure proxy settings if required.
4. Run in Internal Test mode:

```powershell
.\api_payload_sender.ps1 `
    -UseTestRecord `
    -InternalTest `
    -Phase full
```

5. Validate connectivity using the built-in test record:

```powershell
.\api_payload_sender.ps1 `
    -UseTestRecord `
    -Phase full
```

6. Disable `UseTestRecord` and validate staging table processing.

```powershell
.\api_payload_sender.ps1 `
    -Phase full `
    -UseTestRecord:$false
```

7. Validate submissions against the DfE test endpoint.
8. Move to the live endpoint and production staging table only after successful local testing and sign-off.

---

# Secrets Handling Recommendations

- Store credentials securely.
- Restrict access to configuration files and scripts.
- Prefer environment variables or managed credential stores where practical.
- Rotate API credentials according to local security policy.
- Request DfE credential refreshes when required.

The script transmits data using HTTPS/TLS. Local Authorities remain responsible for credential governance, access control, and protection of staging data prior to transmission.
# CSC API Sender Script User Guide

_Script: api_payload_sender.ps1 (v0.5.2)_

This guide explains what the API sender does, how to configure it safely, and how to run it in both testing and live operational scenarios.

---

## Overview

The API sender:

- Reads pre-generated JSON payloads from a SQL Server staging table
- Authenticates against the DfE OAuth service
- Sends batches of records to the Children’s Social Care API
- Supports both full and delta payload submission modes
- Supports Windows Authentication and SQL Authentication
- Supports authenticated Local Authority HTTP proxies
- Records API responses back into the staging table
- Provides safe testing and dry-run modes
- Produces diagnostic and performance output

---

## Key Safety Features

Several safeguards are enabled by default:

### Hard-Coded Test Record

The script defaults to using a synthetic child record rather than reading from SQL Server.

This prevents accidental submission of real data during initial testing.

```powershell
-UseTestRecord
```

To process actual records from the staging table:

```powershell
-UseTestRecord:$false
```

### Internal Test Mode

Internal test mode performs all local processing but skips outbound API calls.

```powershell
-InternalTest
```

This is useful when validating:

- SQL connectivity
- Payload generation
- Delta calculation
- Proxy configuration
- General configuration

without sending any data externally.

### Placeholder Validation

The script validates that OAuth and API configuration values have been replaced before attempting authentication.

### FullLanguage Validation

The script checks that PowerShell is running in FullLanguage mode and stops if constrained by:

- AppLocker
- WDAC
- Device Guard
- Endpoint restrictions

---

## Prerequisites

Minimum requirements:

- PowerShell 5.1 or later
- SQL Server network connectivity
- DfE API credentials
- TLS 1.2 support
- FullLanguage PowerShell mode

For SQL Authentication:

- DB_USER environment variable
- DB_PASSWORD environment variable

or explicit script parameters.

---

## Runtime Modes

### Full Mode

Uses:

```text
json_payload
```

column contents.

Command:

```powershell
-Phase full
```

This submits complete payloads.

---

### Delta Mode

Uses:

```text
partial_json_payload
```

column contents.

Command:

```powershell
-Phase deltas
```

Before sending, the script:

1. Compares current and previous payloads.
2. Generates minimal delta payloads.
3. Stores generated deltas in partial_json_payload.
4. Sends only changed information.

---

## Database Authentication

### Windows Authentication (Default)

```powershell
-UseIntegratedSecurityDbConnection
```

Uses the current Windows account.

No SQL username or password is required.

---

### SQL Authentication

```powershell
-UseIntegratedSecurityDbConnection:$false
-DbUser my_user
-DbPassword my_password
```

Credential lookup order:

1. Explicit command-line parameters
2. Local script overrides
3. Environment variables

Example:

```powershell
$env:DB_USER = "svc_csc"
$env:DB_PASSWORD = "password"
```

---

## Proxy Support

Many Local Authorities require outbound internet traffic through an authenticated proxy.

### Use Existing Proxy

```powershell
-Proxy "http://proxy.myla.gov.uk:8080"
```

---

### Use Windows Credentials

```powershell
-Proxy "http://proxy.myla.gov.uk:8080"
-ProxyUseDefaultCredentials
```

---

### Use Explicit Credentials

```powershell
$cred = Get-Credential

.\api_payload_sender.ps1 `
    -Proxy "http://proxy.myla.gov.uk:8080" `
    -ProxyCredential $cred
```

If a proxy is supplied but no authentication method is specified, the script automatically defaults to using Windows credentials.

---

## Staging Tables

### Test Table

```text
ssd_api_data_staging_test
```

Default non-live staging table.

Only test or synthetic data should be stored here.

---

### Live Table

```text
ssd_api_data_staging
```

Production operational table.

Only switch to this table after successful testing and local sign-off.

---

### Legacy Table Name

Some earlier documentation references:

```text
ssd_api_data_staging_anon
```

Current releases use:

```text
ssd_api_data_staging_test
```

instead.

---

## Expected Staging Table Columns

Required fields include:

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

---

## Submission Statuses

The script processes records with:

```text
pending
error
```

After successful submission:

```text
submission_status = sent
```

The script also updates:

```text
api_response
submission_timestamp
previous_hash
previous_json_payload
row_state
```

---

## Batch Processing

Default settings:

```powershell
-BatchSize 100
-ApiTimeout 20
```

Valid ranges:

| Setting | Range |
|----------|----------|
| BatchSize | 1-100 |
| ApiTimeout | 5-60 seconds |

The sender implements:

- exponential backoff
- retry handling
- Retry-After support
- submission pacing
- batch processing

---

## Typical Usage Examples

### Validate configuration only

```powershell
.\api_payload_sender.ps1 `
    -UseTestRecord `
    -InternalTest
```

---

### Test API connectivity

```powershell
.\api_payload_sender.ps1 `
    -UseTestRecord `
    -Phase full
```

---

### Send full payloads from SQL

```powershell
.\api_payload_sender.ps1 `
    -Phase full `
    -UseTestRecord:$false `
    -UseIntegratedSecurityDbConnection
```

---

### Send delta payloads

```powershell
.\api_payload_sender.ps1 `
    -Phase deltas `
    -UseTestRecord:$false
```

---

### SQL Authentication

```powershell
.\api_payload_sender.ps1 `
    -Phase full `
    -UseTestRecord:$false `
    -UseIntegratedSecurityDbConnection:$false `
    -DbUser my_user `
    -DbPassword my_password
```

---

## Common Errors

### oauth fail

Check:

- client_id
- client_secret
- scope
- token_endpoint

---

### PowerShell Language Mode Error

The script requires:

```text
FullLanguage
```

PowerShell mode.

If restricted, contact your IT/security team.

---

### 401 Errors

Usually indicate:

- invalid token
- expired credentials
- incorrect OAuth configuration

---

### 403 Errors

Usually indicate:

- endpoint mismatch
- permission issues
- proxy or gateway restrictions

---

### 407 Proxy Authentication Required

Specify:

```powershell
-ProxyUseDefaultCredentials
```

or

```powershell
-ProxyCredential
```

---

### SQL Authentication Failures

Check:

- DB_USER
- DB_PASSWORD
- SQL login permissions
- firewall connectivity

---

## Performance Output

The script displays:

- Start timestamp
- End timestamp
- Batch progress
- Record count
- API response diagnostics
- Partial payload generation time
- Database write time
- Total execution time

---

## Support Requests

When raising issues include:

- Script version
- Command used
- Authentication method
- Proxy method
- Error messages
- Relevant diagnostic output

This significantly reduces investigation time.
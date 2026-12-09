# API PowerShell Deployment

This guide describes how to deploy, operate, schedule and support the PowerShell implementation of the Children’s Social Care API sender.

Configuration guidance is covered separately in:

- API Configuration

This document focuses on operational deployment within Local Authority environments.

---

# PowerShell Deployment Status

The PowerShell sender remains a fully supported implementation and can operate in both:

- Full payload mode
- Delta payload mode

Current functionality includes:

- OAuth authentication
- Windows Authentication to SQL Server
- SQL Authentication to SQL Server
- Authenticated proxy support
- Delta payload generation
- Retry and backoff handling
- Batch processing
- Internal testing modes

Implementation details may continue to evolve during the pilot programme.

---

# Support and Feedback

## Log Deployment Issues

Deployment issues, defects and enhancement requests should be logged via:

https://github.com/data-to-insight/dfe-csc-api-data-flows/issues

A free GitHub account may be required.

## General Feedback

Deployment feedback and local infrastructure requirements can be submitted via:

https://forms.gle/rHTs5qJn8t6h6tQF8

---

# Prerequisites

Minimum requirements:

- Windows PowerShell 5.1 or later
- Access to SSD reporting database
- Network access to DfE OAuth endpoint
- Network access to DfE API endpoint
- FullLanguage PowerShell mode
- DfE API credentials

Some environments may also require:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

before running the script.

---

# Obtain the Script

Download the latest release bundle from the project repository or approved release location.

The primary sender script is:

```text
api_payload_sender.ps1
```

Check the script version banner at startup:

```text
CSC API staging build: v0.5.2
```

Support requests should include the version being used.

---

# Recommended Deployment Process

## Stage 1 – Configuration Validation

Configure:

- DfE API credentials
- Local Authority code
- SQL Server connectivity
- Proxy settings (if required)

Run:

```powershell
.\api_payload_sender.ps1 `
    -UseTestRecord `
    -InternalTest
```

This validates configuration without sending data externally.

---

## Stage 2 – Connectivity Validation

Run:

```powershell
.\api_payload_sender.ps1 `
    -UseTestRecord
```

This submits a synthetic record and validates:

- OAuth authentication
- API connectivity
- Proxy behaviour
- Endpoint configuration

No SSD data is used.

---

## Stage 3 – SSD Data Validation

Disable test record mode:

```powershell
.\api_payload_sender.ps1 `
    -UseTestRecord:$false `
    -Phase full
```

Validate:

- Records are loaded from staging
- Statuses update correctly
- Responses are recorded

Use the DfE test endpoint during this stage.

---

## Stage 4 – Delta Validation

Test delta generation:

```powershell
.\api_payload_sender.ps1 `
    -UseTestRecord:$false `
    -Phase deltas
```

Validate:

- partial_json_payload generation
- previous_json_payload comparisons
- successful delta submissions

---

## Stage 5 – Production Operation

Move to:

- Production API endpoint
- Production staging table

Only after local testing and sign-off are complete.

---

# Running the Script

Typical examples:

## Internal Validation

```powershell
.\api_payload_sender.ps1 `
    -UseTestRecord `
    -InternalTest
```

## Full Payload Submission

```powershell
.\api_payload_sender.ps1 `
    -Phase full `
    -UseTestRecord:$false
```

## Delta Submission

```powershell
.\api_payload_sender.ps1 `
    -Phase deltas `
    -UseTestRecord:$false
```

## SQL Authentication

```powershell
.\api_payload_sender.ps1 `
    -Phase full `
    -UseIntegratedSecurityDbConnection:$false `
    -DbUser my_user `
    -DbPassword my_password
```

---

# Scheduling

The sender can be scheduled once SSD refresh processes and staging table population processes have been agreed locally.

The API sender should normally execute after:

1. SSD refresh process completes.
2. API staging generation completes.
3. Payload validation checks complete.

---

## Option A – SQL Server Agent

Suitable when the sender is hosted on a SQL Server environment.

Recommended configuration:

- PowerShell job step
- Service account execution
- Failure notifications enabled
- Output logging enabled

Example:

```powershell
powershell.exe -ExecutionPolicy Bypass -File C:\Scripts\api_payload_sender.ps1
```

---

## Option B – Windows Task Scheduler

Recommended configuration:

### Program

```text
powershell.exe
```

### Arguments

```text
-NoProfile -ExecutionPolicy Bypass -File "C:\Scripts\api_payload_sender.ps1"
```

### Run As

Dedicated service account with:

- Database access
- Network access
- API access

### Suggested Settings

| Setting | Recommendation |
|----------|----------|
| Retry Count | 3 |
| Retry Interval | 10 minutes |
| Maximum Runtime | 2 hours |
| Trigger | Overnight refresh window |

---

# Logging

The sender writes diagnostic information directly to the console.

For operational deployments, logging should be retained.

## Transcript Logging

```powershell
Start-Transcript `
    -Path "C:\logs\csc_api\$(Get-Date -Format yyyy-MM-dd_HHmm).log"

.\api_payload_sender.ps1

Stop-Transcript
```

## Output Redirection

```powershell
.\api_payload_sender.ps1 *>> `
"C:\logs\csc*api\$(Get-Date -Format yyyy-MM-dd*.log"
```

---

# Troubles*ooting

| Symptom | Likely Cause |*Resolution |
|----------*----------|----------|
| OAuth*failure | Invalid OAuth*configuration | Verify client_id,*client_secret, scope and token end*oint*|
| HTTP 401 | Invalid or expired *oken | Verify OAuth credentials |
* HTTP 403 | Access denied or proxy*restrictions | Check endpoint perm*ssions and proxy configuration |
|*HTTP 407 | Proxy authentication fa*lure | Use ProxyUseDefaultCredenti*ls or ProxyCredential |
| No recor*s processed | No pending records a*ailable*| Check submission_status values |*| Database*login failure | Authentication or *ermissions issue | Verify SQL acce*s and connection settings*|
| Language mode error | PowerShe*l constrained | Contact local secu*ity team |
| Script blocked | Exec*tion policy restriction | Use Exec*tionPolicy Bypass |

---

# Perfor*ance Monitoring

The sender report*:

- Total records processed
- Bat*h progress
- Partial payload*generation time
- Database write t*me
- Total execution time

These*values can be useful when*investigating:

- Proxy latency
- *PI*throttling
- SQL performance issue*
- Batch sizing*decisions

---

# Operational Supp*rt Information

When raising suppo*t requests include:

- Script vers*on
- Runtime parameters used
- Aut*entication method
- Proxy configur*tion method
- Error messages
- Rel*vant log output
- Whether full or *elta mode was being used

This sig*ificantly reduces investigation an* support time.
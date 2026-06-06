Welcome to the VCF9-Automated-APICall-StretchedCluster wiki!

# VCF 9 Stretched Cluster Automation v2.0.6 Wiki

Welcome to the VCF9-Automated-APICall-StretchedCluster wiki.

## Purpose

This wiki page documents the production **v2.0.6** release of the VCF 9 Stretched Cluster Automation tool.

The production script name is:

```text
VCF9-StretchCluster-Automation-v2.0.6.ps1
```

The tool is a WPF-based PowerShell 7 utility for generating, validating, and executing the JSON payload required to stretch a VCF 9 management cluster across AZ1 and AZ2.

---

## Architecture Summary

The tool coordinates three control planes:

- **SDDC Manager**: source of truth for clusters, hosts, validation, and execution.
- **vCenter**: fallback discovery source for vDS names and vmnic mappings, and the inventory source for Witness host verification.
- **NSX Manager**: pre-validation source for TEP pool overlaps and uplink profile consistency.

The tool writes all generated JSON, validation responses, execute responses, raw detection output, and logs to a timestamped run folder.

---

## Production v2.0.6 Highlights

### UI and operator experience

- Uses the common muted dark/black UI theme aligned to the disconnected software depot tool.
- Removes the duplicate large title inside the window body because the title is already displayed in the window title bar.
- Adds a workflow status indicator showing `Ready`, `Running`, or `Failed`.
- Adds heartbeat-style status updates while active tasks are running.
- Simplifies popups for Generate, Validate, and Execute.
- Keeps long file paths in the log instead of showing them in success popups.

### Background task handling

- Prerequisite module installation runs in background jobs:
  - ImportExcel,
  - VMware.PowerCLI,
  - VCF.PowerCLI.
- Validate and Execute SDDC API submissions run in background jobs.
- Buttons are disabled while a task is active to prevent double-clicking or overlapping tasks.
- The prerequisite status is automatically rechecked after a module install completes.
- NuGet provider handling is included for module installation.

### Safer validation

- IPv4 validation.
- CIDR validation.
- Gateway-in-CIDR validation.
- TEP range validation.
- VLAN validation.
- NSX IP pool overlap validation.
- Suggested next available TEP range.
- NSX uplink profile validation.
- Host ID resolution before payload generation.
- Witness FQDN DNS resolution check.
- Witness vCenter inventory check.

### Cleaner workflow

- SDDC Manager, vCenter, and NSX connection sections.
- Detect Network button uses vCenter fallback when SDDC Manager network query is unavailable.
- Generated network-profile names are hidden from the main workflow.
- Advanced section is available for uplink override only when needed.
- Cluster detection summary is grouped cleanly beside Detect Network.
- AZ1, AZ2, AZ2 TEP CIDR, and Witness CIDR include examples or default values.

### Reduced operator error

- Invalid IPs are blocked before validation.
- Overlapping NSX pools are blocked before validation.
- Uplink-name mismatches can be blocked before SDDC Manager validation or execution.
- Witness typos can be caught before workflow submission.
- Missing Witness vCenter inventory entries can be caught before workflow submission.
- OSA/ESA selection was removed because storage architecture is inferred by VCF and is not part of the generated stretch payload.

---

## Workflow Diagram

```mermaid
sequenceDiagram
  autonumber
  participant Runner as Automation Host<br/>(PowerShell 7 / WPF)
  participant SDDC as SDDC Manager<br/>(VCF API)
  participant VC as vCenter<br/>(PowerCLI)
  participant NSX as NSX Manager<br/>(Policy / Manager API)
  participant Disk as Run Folder<br/>(JSON + Logs)

  Runner->>Runner: Recheck prerequisites<br/>or install modules in background
  Runner->>SDDC: POST /v1/tokens<br/>SDDC credentials
  SDDC-->>Runner: Bearer token
  Runner->>SDDC: GET /v1/clusters<br/>GET /v1/hosts
  SDDC-->>Runner: Cluster and host inventory
  Runner->>VC: Connect-VIServer
  VC-->>Runner: Verified vCenter session
  Runner->>SDDC: Attempt cluster network query
  SDDC-->>Runner: Endpoint unavailable / unsupported
  Runner->>VC: Query host proxy switches
  VC-->>Runner: vDS names and vmnic layout
  Runner->>NSX: Connect NSX Manager
  NSX-->>Runner: NSX API reachable
  Runner->>Runner: Operator enters AZ2 TEP pool,<br/>AZ2 hosts, witness values
  Runner->>Runner: Local input validation
  Runner->>Runner: Resolve Witness FQDN in DNS
  Runner->>VC: Verify Witness host in inventory
  VC-->>Runner: Witness host found or blocked
  Runner->>NSX: Query existing IP pools
  NSX-->>Runner: Existing IP ranges
  Runner->>Runner: Block overlap or continue
  Runner->>NSX: Query uplink profiles
  NSX-->>Runner: Uplink names, VLANs, policies
  Runner->>Runner: Validate requested uplinks
  Runner->>Disk: Write clusterStretchSpec JSON
  Runner->>Disk: Write validation wrapper JSON
  Runner->>SDDC: POST /v1/clusters/{clusterId}/validations<br/>background job
  SDDC-->>Runner: Validation response
  Runner->>Disk: Save ValidationResponse JSON
  alt Operator executes after successful validation
      Runner->>SDDC: PATCH /v1/clusters/{clusterId}<br/>background job
      SDDC-->>Runner: Execution response
      Runner->>Disk: Save ExecuteResponse JSON
  else Validation or pre-check fails
      Runner->>Runner: Correct inputs and re-run validation
  end
```

---

## Standard Operating Procedure

1. Start PowerShell 7.
2. Run `VCF9-StretchCluster-Automation-v2.0.6.ps1`.
3. Recheck prerequisites.
4. If modules are missing, use the install buttons and wait for status to return to `Ready`.
5. Connect to SDDC Manager.
6. Select the target cluster.
7. Verify vCenter.
8. Connect to NSX Manager.
9. Click Detect Network.
10. Enter AZ2 TEP pool details.
11. Confirm or update AZ1/AZ2 names.
12. Enter AZ2 host FQDNs.
13. Enter Witness FQDN, Witness vSAN IP, and Witness vSAN CIDR.
14. Generate JSON.
15. Validate.
16. Review validation output and log details.
17. Execute only during the approved change window.
18. Monitor progress in VCF Operations Tasks.

---

## Required Inputs

### SDDC Manager

- FQDN
- Username
- Password

### vCenter

- FQDN
- Username
- Password

### NSX Manager

- FQDN
- Username
- Password

### AZ2 TEP Pool

- Pool name
- CIDR
- Gateway
- Range start
- Range end
- Transport VLAN

### Stretch Inputs

- AZ1 name
- AZ2 name
- AZ2 host FQDNs
- Witness FQDN
- Witness vSAN IP
- Witness vSAN CIDR
- Witness traffic sharing option
- Deploy without license keys option
- Edge multi-AZ option

---

## Output Files

The script writes outputs to a timestamped run folder:

```text
VCFStretch-Run-yyyyMMdd-HHmmss
```

Common files:

```text
VCFStretch-yyyyMMdd-HHmmss.log
DetectedNetworkRaw_<clusterId>_<timestamp>.json
clusterStretchSpec_<clusterId>_<timestamp>.json
clusterUpdateSpec_validationWrapper_<clusterId>_<timestamp>.json
ValidationResponse_<clusterId>_<timestamp>.json
ExecuteResponse_<clusterId>_<timestamp>.json
```

---

## Troubleshooting Guide

### Module install takes a long time

Module installation runs in the background in v2.0.6. The UI should remain responsive and status should show `Running`. If installation is slow, check PowerShell Gallery reachability, proxy configuration, DNS, TLS, and internet access from the workstation.

### Witness validation fails

The script blocks the workflow when the Witness FQDN does not resolve in DNS or when the Witness host cannot be found in vCenter inventory. Correct the FQDN or add the Witness host to vCenter inventory and retry.

### TEP range overlaps an existing NSX pool

The script blocks the workflow and logs the overlapping ranges. Update the range to a non-overlapping value and retry.

### Active uplink names do not match NSX

Expand Advanced and update Active Uplinks and vDS-to-NSX mapping to match the names reported by NSX.

### SDDC Manager network query unavailable

This is not fatal. The script uses vCenter PowerCLI to discover vDS names and vmnic mappings.

### Generated uplink profile already exists

The script logs a warning. Review whether the workflow should reuse, overwrite, or generate a unique profile name according to the operational design.

---

## Security and Operational Notes

- Passwords are not saved in configuration files.
- API tokens remain in memory only.
- Logs and generated JSON may contain sensitive infrastructure details.
- Store run folders securely.
- Execute should be used only inside an approved change window.
- Keep generated payloads and response files with the change record.

---

## Version

Production release: **v2.0.6**  
Script name: `VCF9-StretchCluster-Automation-v2.0.6.ps1`

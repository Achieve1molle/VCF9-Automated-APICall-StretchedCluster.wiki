Welcome to the VCF9-Automated-APICall-StretchedCluster wiki!

# VCF 9 Stretched Cluster Automation v2.0 Wiki

## Purpose

This wiki page documents the production v2.0 release of the VCF 9 Stretched Cluster Automation tool. The tool is a WPF-based PowerShell 7 utility for generating, validating, and executing the JSON payload required to stretch a VCF 9 management cluster across AZ1 and AZ2.

---

## Architecture Summary

The tool coordinates three control planes:

- **SDDC Manager**: source of truth for clusters, hosts, validation, and execution.
- **vCenter**: fallback discovery source for vDS names and vmnic mappings.
- **NSX Manager**: pre-validation source for TEP pool overlaps and uplink profile consistency.

The tool writes all generated JSON, validation responses, execute responses, raw detection output, and logs to a timestamped run folder.

---

## Production v2.0 Highlights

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

### Cleaner workflow

- SDDC Manager, vCenter, and NSX connection sections.
- Detect Network button uses vCenter fallback when SDDC Manager network query is unavailable.
- Generated network-profile names hidden from the main workflow.
- Advanced section available for uplink override only when needed.
- Cluster detection summary grouped cleanly beside Detect Network.

### Reduced operator error

- Invalid IPs are blocked before validation.
- Overlapping NSX pools are blocked before validation.
- Uplink-name mismatches can be blocked before SDDC Manager validation or execution.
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
    Runner->>NSX: Query existing IP pools
    NSX-->>Runner: Existing IP ranges
    Runner->>Runner: Block overlap or continue

    Runner->>NSX: Query uplink profiles
    NSX-->>Runner: Uplink names, VLANs, policies
    Runner->>Runner: Validate requested uplinks

    Runner->>Disk: Write clusterStretchSpec JSON
    Runner->>Disk: Write validation wrapper JSON

    Runner->>SDDC: POST /v1/clusters/{clusterId}/validations
    SDDC-->>Runner: Validation response
    Runner->>Disk: Save ValidationResponse JSON

    alt Operator executes after successful validation
        Runner->>SDDC: PATCH /v1/clusters/{clusterId}
        SDDC-->>Runner: Execution response
        Runner->>Disk: Save ExecuteResponse JSON
    else Validation or pre-check fails
        Runner->>Runner: Correct inputs and re-run validation
    end
```

---

## Standard Operating Procedure

1. Start PowerShell 7.
2. Run the v2.0 script.
3. Recheck prerequisites.
4. Connect to SDDC Manager.
5. Select the target cluster.
6. Verify vCenter.
7. Connect to NSX Manager.
8. Click Detect Network.
9. Enter AZ2 TEP pool details.
10. Enter AZ1/AZ2 names.
11. Enter AZ2 host FQDNs.
12. Enter witness FQDN, witness vSAN IP, and witness vSAN CIDR.
13. Generate JSON.
14. Validate.
15. Review validation output.
16. Execute only during the approved change window.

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

---

## Version

Production release: **v2.0**

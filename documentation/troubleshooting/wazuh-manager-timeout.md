# TRB-005 | Wazuh Manager Startup Timeout

## Issue Overview

| Field | Details |
|---|---|
| Case ID | TRB-005 |
| Date Identified | November 28, 2026 |
| Affected System | SOC-WAZUH-01 |
| Affected Service | wazuh-manager |
| Category | SIEM Infrastructure |
| Status | Resolved |
| Root Cause | Unconfirmed |

## 1. Problem Description

During the preliminary infrastructure health check for SOC-001
(Windows Security Event Analysis), the Wazuh Manager service
was identified as failed.

The Wazuh Indexer, Wazuh Dashboard, and Filebeat services
remained active.

The investigation was paused until the SIEM infrastructure
could be restored and validated.

## 2. Observed Symptoms

- Wazuh Manager reported a failed service state.
- Systemd reported a timeout result.
- The configured startup timeout was 45 seconds.
- Other core Wazuh services remained active.

## 3. Diagnostic Investigation

### Initial Service Health Check

```bash
sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat
```

The initial health check identified Wazuh Manager as failed.

### Detailed Service Status

```bash
sudo systemctl status wazuh-manager --no-pager --full
```

The service status indicated:

- Service state: failed
- Failure result: timeout
- Service startup configuration: enabled

### Startup Timeout Verification

```bash
sudo systemctl show wazuh-manager -p TimeoutStartUSec -p TimeoutStopUSec -p Result
```

The configured startup timeout was confirmed to be 45 seconds.

## 4. Root Cause Assessment

The immediate failure mechanism was a service startup timeout.

A possible contributing factor was delayed initialization
while other Wazuh services were starting.

However, resource contention and service initialization delays
were not independently verified.

The underlying root cause remains unconfirmed.

## 5. Corrective Action

After the other Wazuh services had initialized, the Wazuh
Manager service was restarted.

```bash
sudo systemctl restart wazuh-manager
```

No permanent configuration changes were required.

The existing startup timeout was retained.

## 6. Recovery Validation

The Wazuh Manager service was checked following the restart.

```bash
sudo systemctl is-active wazuh-manager
```

Observed result:

```text
active
```

A complete infrastructure service health check was then
performed.

```bash
sudo systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard filebeat
```

### Validation Results

| Service | Final Status |
|---|---|
| Wazuh Manager | Active |
| Wazuh Indexer | Active |
| Wazuh Dashboard | Active |
| Filebeat | Active |

All four core services returned an active status.

Endpoint telemetry and end-to-end alert delivery will be
verified separately before proceeding with SOC-001.

## 7. Security and Operational Impact

An unavailable Wazuh Manager may interrupt security event
processing, alert generation, and endpoint monitoring.

This condition could reduce security visibility during
the service outage.

No actual telemetry loss was confirmed during this event.

## 8. Preventive Recommendations

- Perform SIEM health checks before security investigations.
- Monitor Wazuh Manager startup behavior.
- Investigate resource utilization if the issue recurs.
- Review service initialization logs during future failures.
- Evaluate startup timeout adjustments only if justified
  by additional diagnostic evidence.

## 9. Lessons Learned

- Infrastructure health must be verified before conducting
  security investigations.
- A running dashboard does not guarantee that all SIEM
  components are operational.
- Diagnostic evidence should be collected before applying
  corrective actions.
- Successful service recovery does not establish the
  underlying root cause.
- Configuration changes should be avoided when unnecessary.

## 10. Resolution Summary

The Wazuh Manager startup timeout was resolved through
a controlled service restart.

All four core Wazuh services subsequently returned an
active status without permanent configuration changes.

The issue remains subject to monitoring for recurrence.

---

**DEFYNTEK | SOC Home Lab**

Detect. Defend. Engineer.

# SentinelForge | SIEM & Incident Response Lab

![Wazuh](https://img.shields.io/badge/Wazuh-4.14.11-0878b9) ![Windows](https://img.shields.io/badge/Endpoint-Windows_11-0078D4) ![Ubuntu](https://img.shields.io/badge/Server-Ubuntu-E95420) ![Focus](https://img.shields.io/badge/Focus-DFIR-0C716E)

A hands-on defensive security project demonstrating SIEM deployment, Windows telemetry collection, detection engineering, forensic analysis, and incident response with Wazuh.

**Author:** Yahia Alomari  
**Project type:** Individual lab | December 2026

[Read the full public lab report](docs/SentinelForge_Public_Report.pdf)

## Architecture

![SentinelForge lab architecture](architecture/Lab-Architecture.png)

The environment consisted of a Windows 11 Pro endpoint and an Ubuntu virtual machine running the Wazuh manager, indexer and dashboard. A host-only VirtualBox network supported local communication; a NAT interface provided connectivity for the guest.

| Component | Technology |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Endpoint | Windows 11 Pro, Wazuh Agent |
| Server | Ubuntu |
| Virtualization | Oracle VirtualBox |
| Telemetry | Windows Security Event Logs |
| Analysis | Wazuh Threat Hunting, Ruleset Test, PowerShell |

## Project workflow

1. Verified Wazuh services and dashboard connectivity.
2. Enrolled the Windows endpoint and captured a pre-test baseline.
3. Generated a controlled local failed sign-in on a dedicated, non-admin test account.
4. Compared the Windows event with its indexed Wazuh alert.
5. Validated a custom correlation rule using synthetic JSON records in an isolated ruleset test.
6. Manually disabled the test account to demonstrate containment, then reset its password and re-enabled it to demonstrate recovery.
7. Documented observations, caveats, and recommendations.

## Results

| Validation | Evidence | Result |
|---|---|---|
| Endpoint enrollment | Agent 001, Active | Passed |
| Live authentication failure | Event 4625 / rule 60122 / level 5 | Passed |
| Synthetic correlation | Rule 100101 / level 10 | Passed |
| Containment | Event 4725 / rule 60111 / level 8 | Passed |
| Recovery state | Rule 60109 / level 8; Enabled = True | Passed |

The observed difference between the live Windows event timestamp and the Wazuh alert timestamp was **approximately 1.184 seconds**, assuming synchronized clocks. This is a single observation, not a performance benchmark.

## Evidence

### Endpoint integration

![Active Wazuh endpoint](evidence/agent-enrollment.png)

### Baseline

The selected baseline window showed 488 alerts, with zero authentication failures and zero authentication successes.

![Pre-test baseline](evidence/security-baseline.png)

### Real failed authentication event

The Windows event recorded a local interactive logon failure for a dedicated test account. The substatus indicated an incorrect password. Wazuh indexed the event under rule 60122.

![Live failed authentication alert](evidence/authentication-failure.png)

### Custom correlation test

A synthetic JSON record initially matched generic rule 1002. The lab ruleset was then adapted and tested. The observed result was rule 100101 (level 10), configured to correlate repeated synthetic failures.

- [Illustrative lab rule configuration](rules/sentinelforge_lab_rules.xml)
- [Transcribed validation result](evidence/correlation-test.txt)
- [Initial ruleset screenshot](evidence/initial-custom-rules.png)

These are lab-only rules for the synthetic account marker; this test does **not** establish live brute-force detection, an actual compromise, or production deployment readiness.

### Incident response

**Containment:** manually disabled the dedicated test account; Wazuh indexed an account-disablement event.

![Containment alert](evidence/containment-alert.png)

**Recovery:** reset the test account password and re-enabled the account; the enabled account state was verified locally.

![Recovery alert](evidence/recovery-alert.png)

## Forensic findings and limitations

- The source address on the live failed login was the loopback address, consistent with a local test rather than a remote intrusion.
- The Wazuh alert carried MITRE ATT&CK T1531 metadata; a single failed login alone does not establish account access removal.
- The correlation demonstration was conducted on synthetic input, separate from live endpoint alerts.
- Containment and recovery were manual, not automated.
- The recovery evidence establishes the enabled state; it does not independently establish a successful post-recovery sign-in or a separate indexed password-reset alert.
- Only one endpoint and one live deliberate failed authentication event were documented.

## Skills demonstrated

- SIEM deployment and endpoint monitoring
- Windows event analysis
- Defensive detection engineering
- Alert triage and correlation testing
- Incident containment and recovery
- Technical reporting and evidence documentation

## Future improvements

- Expand telemetry coverage to additional lab endpoints and Windows event channels.
- Validate rules against representative benign and suspicious datasets.
- Measure detection latency over multiple events with synchronized clocks.
- Document evidence handling, rule change control, and recovery testing more rigorously.

## References

- [Wazuh log collection](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/configuration.html)
- [Wazuh ruleset testing](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html)
- [Wazuh custom rules](https://documentation.wazuh.com/current/user-manual/ruleset/rules/custom.html)
- [Microsoft Learn: Audit Logon](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/audit-logon)
- [MITRE ATT&CK: T1531](https://attack.mitre.org/techniques/T1531/)

## Responsible use

All observations were collected in a controlled local learning environment. No unauthorized systems were targeted. Public materials omit national identification information and raw credentials. The rules are provided as a defensive lab example, not a production-ready deployment.

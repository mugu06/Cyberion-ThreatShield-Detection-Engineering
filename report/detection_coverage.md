# Detection Coverage Assessment

## Summary

This project developed Sigma detection rules and threat hunting procedures for Active Directory and Windows Security monitoring.

## Covered Techniques

| Technique | Event ID | Detection Available |
|------------|-----------|--------------------|
| Kerberoasting | 4769 | Yes |
| Password Reset Abuse | 4724 | Yes |
| DCSync Activity | 4662 | Yes |
| Failed Logons | 4625 | Yes |
| Privileged Logons | 4672 | Yes |
| Account Creation | 4720 | Yes |
| Account Deletion | 4726 | Yes |
| Group Membership Changes | 4728 | Yes |
| Service Installation | 7045 | Yes |
| Security Log Clearing | 1102 | Yes |

## Metrics

- Sigma Rules Developed: 16
- Threat Hunt Reports: 3
- Incident Reports: 2
- Incident Response Playbooks: 3

## Findings

The developed detection library provides visibility across multiple ATT&CK techniques and Windows Security Event categories.

## Recommendations

- Expand logging coverage
- Enable advanced auditing
- Implement centralized SIEM monitoring
- Review privileged account usage regularly
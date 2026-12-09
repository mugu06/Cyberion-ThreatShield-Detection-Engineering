# Incident Response Playbook: Kerberoasting Activity

## Detection

Event ID:
4769

Sigma Rule:
kerberoast_detection.yml

## Investigation

1. Identify affected service account.
2. Review Kerberos ticket activity.
3. Determine source system.
4. Review authentication logs.

## Containment

1. Disable compromised account if necessary.
2. Reset service account password.
3. Restrict account permissions.

## Eradication

1. Remove malicious access.
2. Review group memberships.
3. Enforce strong password policies.

## Recovery

1. Restore normal account operations.
2. Monitor for repeated TGS requests.

## Lessons Learned

Improve service account monitoring and detection coverage.

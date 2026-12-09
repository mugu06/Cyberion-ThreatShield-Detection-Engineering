# Incident Response Playbook: Potential DCSync Activity

## Detection

Event ID:
4662

Sigma Rule:
dcsync_detection.yml

## Investigation

1. Identify requesting account.
2. Review replication-related permissions.
3. Analyze directory service access logs.
4. Assess privilege levels.

## Containment

1. Disable compromised accounts.
2. Remove replication permissions.
3. Restrict privileged access.

## Eradication

1. Reset exposed credentials.
2. Review Active Directory permissions.

## Recovery

1. Restore directory services.
2. Verify account security.

## Lessons Learned

Regularly audit replication permissions and monitor privileged access.
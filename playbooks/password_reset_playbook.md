# Incident Response Playbook: Unauthorized Password Reset

## Detection

Event ID:
4724

Sigma Rule:
password_reset_abuse.yml

## Investigation

1. Identify initiating account.
2. Identify target account.
3. Verify authorization.
4. Review privileged activity.

## Containment

1. Disable suspicious accounts.
2. Revert unauthorized changes.
3. Force password reset.

## Eradication

1. Remove excessive privileges.
2. Review delegated permissions.

## Recovery

1. Restore approved credentials.
2. Monitor affected users.

## Lessons Learned

Review administrative delegation and password reset policies.
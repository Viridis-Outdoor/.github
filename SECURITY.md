# Security

## Reporting a problem

Please do not open a public issue for a security problem.

- If the affected repository offers **Report a vulnerability** under its Security tab, use that.
- Otherwise, contact an owner of this organization privately.

Say what you found, where, and how to reproduce it. You will get a reply within five working days.

## If a secret is exposed

If a password, token or key is committed or pasted somewhere it should not be:

1. Treat it as compromised. Rotate it first; removing it from history comes second.
2. Tell an organization owner.
3. Record what was rotated and when in the repository that uses it.

## Practices in this organization

- Secrets are kept in a password manager and loaded at run time. They are not stored in repositories.
- Two-factor sign-in is required for every member.
- Commits use GitHub's no-reply email address.

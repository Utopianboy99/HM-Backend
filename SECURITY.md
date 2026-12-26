# Security Policy

## Reporting a vulnerability

Please do not report security vulnerabilities in public GitHub issues, discussions or pull requests.

Use GitHub's **Report a vulnerability** option on the affected repository's Security tab to submit a private vulnerability report, if private vulnerability reporting is enabled.

If that option is unavailable, contact the maintainer through:

https://github.com/Utopianboy99

Include as much of the following information as you safely can:

- The affected repository, component and version or commit.
- A clear description of the vulnerability.
- Steps to reproduce it or a proof of concept that does not access other people's data.
- The possible impact.
- Any suggested mitigation.

Do not include real user data, passwords, access tokens, private keys or other secrets in the report.

## What to expect

The maintainer will acknowledge the report when reasonably possible, investigate it and work with the reporter on a fix and responsible disclosure. Please allow time for the issue to be assessed and resolved before sharing details publicly.

## Supported versions

HussleMatch is under active development. At present, security fixes are primarily intended for the latest version on the default branch of the affected repository. Older commits and deployments may not receive fixes.

## Security guidance for contributors

- Keep secrets in local environment files or a secrets manager; never commit them.
- Use the provided `.env.example` files as templates with placeholder values only.
- Never commit Firebase service-account credentials, AWS keys, database connection strings, payment secrets, private keys or real user data.
- Validate and authorise requests on the server. Do not rely on frontend checks for access control.
- Avoid logging passwords, tokens, personal information or sensitive request payloads.
- Keep dependencies updated and review security advisories.
- If a secret is accidentally exposed, revoke or rotate it immediately. Removing it from the latest commit does not invalidate it or remove it from Git history.

## Scope

This policy applies to the HussleMatch monorepo and its linked frontend and backend repositories. Each application repository also maintains its own copy of this policy.

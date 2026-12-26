# Contributing to HM-Backend

Thank you for your interest in contributing to the HussleMatch backend.

## Before you begin

- Read the README and Code of Conduct.
- Search existing issues and pull requests.
- Discuss substantial changes in an issue before implementation.
- Consider whether the frontend depends on the route, response or data model you are changing.

## Local setup

```bash
git clone https://github.com/Utopianboy99/HM-Backend.git
cd HM-Backend
npm install
```

Copy `.env.example` to `.env` and configure local MongoDB, Firebase Admin and OpenAI credentials. Never commit the real environment file or production secrets.

Start the server:

```bash
node server.js
```

## Development expectations

- Keep routes, middleware, models and service logic organised and understandable.
- Validate incoming data and return useful, consistent errors.
- Enforce authentication and authorisation on the server.
- Do not trust role, ownership or identity values merely because they came from the client.
- Handle database and third-party service failures.
- Avoid logging passwords, tokens, private keys or sensitive personal information.
- Do not commit real user data, database dumps or credentials.
- Add or update tests when practical.

## Branches and commits

Create a focused branch:

```bash
git switch -c fix/short-description
```

Use clear commit messages, for example:

- `feat: add filtering to opportunity endpoint`
- `fix: reject expired authentication tokens`
- `test: cover application creation`
- `docs: explain backend environment setup`

## Pull requests

A pull request should include:

1. The problem being solved.
2. A summary of the implementation.
3. Routes, request/response formats or database models affected.
4. Any new environment variables or migration steps.
5. Tests and checks performed.
6. Known limitations or follow-up work.

If an API contract changes, explain what the frontend needs to update. Keep changes focused and avoid unrelated modifications.

## Security reports

Do not publish vulnerabilities in public issues. Follow [SECURITY.md](./SECURITY.md).

## Licence and contribution terms

By submitting a contribution, you agree that it may be distributed under this repository's MIT Licence. You confirm that you have the right to submit it. Identify third-party code, dependencies or assets and their licences.

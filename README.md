# HussleMatch Backend

The backend API for **HussleMatch**, a South African opportunity and networking platform.

The service is built with Node.js and Express. It uses MongoDB through Mongoose, Firebase Admin for authentication and token verification, and the OpenAI SDK for AI-powered functionality.

## Tech stack

- Node.js
- Express 5
- MongoDB and Mongoose
- Firebase Admin SDK
- Firebase Authentication ID-token verification
- OpenAI Node.js SDK
- Helmet and Express Rate Limit

## Requirements

- Git
- Node.js (use a currently supported LTS release)
- npm
- A MongoDB database and connection URI
- A Firebase project and Firebase Admin service-account credentials
- An OpenAI API key for the current startup connection check and AI functionality

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/Utopianboy99/HM-Backend.git
cd HM-Backend
```

Or clone the complete workspace from the [HussleMatch monorepo](https://github.com/Utopianboy99/HussleMatch-Monorepo).

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file from the example:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Fill in the values using your own development services. Never commit the real `.env` file.

| Variable | Purpose |
|---|---|
| `PORT` | Port used by the API. The example uses 3001 to match the frontend default. |
| `DNS_HOST` | Hostname printed in the startup message; defaults to `localhost`. |
| `MONGODB_URI` | MongoDB connection string. |
| `OPENAI_API_KEY` | API key used by the OpenAI SDK. |
| `FIREBASE_PROJECT_ID` | Firebase project ID for the Admin SDK. |
| `FIREBASE_CLIENT_EMAIL` | Service-account client email. |
| `FIREBASE_PRIVATE_KEY` | Service-account private key. Preserve newline characters as escaped `\n` in the environment file. |

**Important:** the Firebase private key and OpenAI key are secrets. Keep them on the backend only. Do not use real production credentials for local development.

### 4. Start the API

```bash
node server.js
```

The server checks its MongoDB, OpenAI and Firebase connections before it starts listening. If one of those checks fails, inspect the terminal output and verify the corresponding environment variable and service.

With the example `PORT=3001`, the API is available at:

```text
http://localhost:3001
```

The health endpoint is:

```text
GET /health
```

## API overview

The current server mounts these route groups:

| Route | Purpose | Authentication |
|---|---|---|
| `/auth` | Authentication and account setup | Auth router applies its own requirements |
| `/health` | Service health response | Public |
| `/users` | User resources | Firebase ID token |
| `/jobs` | Opportunity/job resources | Firebase ID token |
| `/applications` | Applications | Firebase ID token |
| `/transactions` | Transaction resources | Firebase ID token |
| `/messages` | Messages | Firebase ID token |
| `/notifications` | Notifications | Firebase ID token |

Protected requests must include a valid Firebase ID token:

```http
Authorization: Bearer YOUR_FIREBASE_ID_TOKEN
```

The server applies authentication middleware to the protected route groups. The authentication router has its own route-level behaviour; consult the route implementation before relying on a particular endpoint's access requirements.

## Authentication flow

The frontend uses the Firebase client SDK. The backend uses Firebase Admin to verify Firebase ID tokens and manage relevant account operations.

For protected API requests, the frontend obtains a current ID token and sends it in the Authorization header. Never trust a user ID, role or permission supplied only by the browser; verify identity and enforce access rules on the server.

## Development notes

- Keep API responses and frontend expectations compatible.
- Validate request bodies and route parameters.
- Handle database and external-service failures safely.
- Do not log credentials, authentication tokens or sensitive user data.
- Do not use real production user records in local tests.

## Contributing

Read [CONTRIBUTION.md](./CONTRIBUTION.md) before submitting a change. Follow the [Code of Conduct](./CODE_OF_CONDUCT.md).

## Security

Do not publish vulnerabilities in public issues. Follow [SECURITY.md](./SECURITY.md) to report them privately.

## Licence

This project is licensed under the MIT Licence. See [LICENSE](./LICENSE).

## Related repositories

- Frontend: https://github.com/Utopianboy99/HM-Frontend
- Monorepo workspace: https://github.com/Utopianboy99/HussleMatch-Monorepo

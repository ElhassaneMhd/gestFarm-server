# gestFram-server
## Configuration

Secrets are read from environment variables, never from the repository:

| Variable | Used for |
|---|---|
| `JWT_SECRET_KEY` | Signing JWTs (Base64, at least 256 bits; generate with `openssl rand -base64 32`) |
| `GOOGLE_CLIENT_ID` | Google OAuth login |
| `GOOGLE_CLIENT_SECRET` | Google OAuth login |

Export them before running the server, for example `export JWT_SECRET_KEY=...`.

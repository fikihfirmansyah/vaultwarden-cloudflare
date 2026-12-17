# Vaultwarden on Cloudflare Workers

![Visitors](https://visitor-badge.laobi.icu/badge?page_id=fikihfirmansyah.vaultwarden-cloudflare)

An unofficial port of [Vaultwarden](https://github.com/dani-garcia/vaultwarden) (alternative Bitwarden server) that runs on Cloudflare's free-tier infrastructure. It does not have full parity with upstream, see [Not implemented](#not-implemented).

## Architecture

```
Bitwarden Clients (Web/Desktop/Mobile/CLI/Browser Extension)
              │
              ▼
    ┌─────────────────────┐
    │  Cloudflare Worker   │  ◄─ Rust compiled to WASM
    │  (vaultwarden-cf)    │
    └──┬──────┬──────┬────┘
       │      │      │
       ▼      ▼      ▼
    ┌─────┐ ┌────┐ ┌────┐
    │ D1  │ │ KV │ │ R2 │    ◄─ All free tier
    │(SQL)│ │    │ │    │
    └─────┘ └────┘ └────┘
       │
       ▼
 ┌──────────────┐
 │Durable Object│  ◄─ WebSocket push (free tier)
 │(per-user WS) │
 └──────────────┘
```

| Original Component | Cloudflare Replacement | Cost |
|---------------------|----------------------|------|
| Rocket web framework | `worker` crate (Rust→WASM) | $0 |
| Diesel ORM + SQLite/PG/MySQL | **D1** (SQLite-compatible) | $0 |
| Filesystem storage | **R2** object storage | $0 |
| OpenSSL RSA | `rsa` crate (pure Rust) | $0 |
| tokio async runtime | Worker runtime | $0 |
| Background jobs | `#[event(scheduled)]` cron | $0 |
| SMTP email | **Email Workers** / HTTP APIs | $0 |
| WebSocket push | **Durable Objects** (hibernatable) | $0 |

## Quick Start

### Prerequisites

- [Rust](https://rustup.rs/) with `wasm32-unknown-unknown` target
- [Node.js](https://nodejs.org/) 18+
- [Cloudflare account](https://dash.cloudflare.com/sign-up) (free)

```bash
# Install tools
rustup target add wasm32-unknown-unknown
npm install   # worker-build is installed by the build step

# Login to Cloudflare
npx wrangler login
```

### 1. Create Resources

```bash
# Create D1 database
npx wrangler d1 create vaultwarden
# → Copy database_id into wrangler.local.toml (see step 2)

# Create KV namespace
npx wrangler kv namespace create KV
# → Copy id into wrangler.local.toml

# Optional: R2 bucket for files (without it, files go to KV, 25 MB per file)
npx wrangler r2 bucket create vaultwarden-attachments
```

### 2. Configure

`wrangler.toml` is a template. Copy it to `wrangler.local.toml`, which git ignores, and put your resource IDs, domain and mail address there, so they never end up in a commit:

```bash
cp wrangler.toml wrangler.local.toml
```

```toml
[vars]
DOMAIN = "https://vaultwarden.your-subdomain.workers.dev"
# Keep "true" until your own account exists, then set "false" and deploy again
SIGNUPS_ALLOWED = "true"
```

For the web vault, extract a release of [bw_web_builds](https://github.com/dani-garcia/bw_web_builds/releases) into `web-vault/build` (deploy fails if the folder is missing; remove `[assets]` to run without a web UI).

### 3. Set Secrets

```bash
# Generate and set RSA key (PKCS#8 or PKCS#1 format both work)
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 | npx wrangler secret put RSA_PRIVATE_KEY_PEM -c wrangler.local.toml

# Set admin token
echo "your-admin-token" | npx wrangler secret put ADMIN_TOKEN -c wrangler.local.toml
```

### 4. Deploy

```bash
# Run database migrations (again after every update; they are safe to repeat)
for f in migrations/*.sql; do npx wrangler d1 execute vaultwarden --remote -c wrangler.local.toml --file="$f"; done

# Deploy
npx wrangler deploy -c wrangler.local.toml
```

### 5. Configure Client

In any Bitwarden client, go to **Settings → Self-hosted** and set the server URL to your Worker URL.

## Features

| Category | Supported |
|----------|-----------|
| **Identity** | Login (password, refresh, API key, SSO), prelogin, register |
| **2FA** | TOTP authenticator, email, recovery codes |
| **SSO/OIDC** | Authorization code flow with PKCE, auto-create users |
| **Accounts** | Profile, password, email and KDF changes, key rotation, API key, devices, delete |
| **Vault** | Sync, ciphers (bulk actions, import, purge, trash, archive, share), folders |
| **Sends** | Text and file, password, expiration |
| **Attachments** | R2 or KV |
| **Organizations** | Members, roles, collections with read-only / hide-password / manage permissions |
| **Emergency Access** | Invite, accept, confirm, initiate, approve, reject, view, takeover |
| **Other** | WebSocket push, email (Cloudflare, Resend, SendGrid, Mailgun), admin API, events |

Scheduled cleanup (expired Sends, old trash) runs only if you enable `[triggers]` in your config.

### Not implemented

Groups, organization policies, organization import, passkeys / WebAuthn, YubiKey, Duo, and login with device. There is no admin web page, only the admin API.

## Configuration Reference

### Environment Variables (`[vars]` in `wrangler.local.toml`)

| Variable | Default | Description |
|----------|---------|-------------|
| `DOMAIN` | required | Full URL where the worker is deployed |
| `SIGNUPS_ALLOWED` | `"true"` | Allow new user registration |
| `PASSWORD_ITERATIONS` | `"100"` in the template, `"600000"` if unset | Server-side PBKDF2 iterations on top of the client's own KDF. Low to fit the Free plan CPU limit; raise it on a paid plan |
| `ACCESS_TOKEN_VALIDITY` | `"7200"` | JWT access token lifetime in seconds |
| `REFRESH_TOKEN_VALIDITY_DAYS` | `"30"` | Refresh token lifetime in days |
| `MAIL_ENABLED` | `"false"` | Enable email sending |
| `MAIL_BACKEND` | `"cloudflare"` | Email backend: `cloudflare`, `resend`, `sendgrid`, `mailgun` |
| `MAIL_FROM` | `"vaultwarden@yourdomain.com"` | Sender email address |
| `MAIL_FROM_NAME` | `"Vaultwarden"` | Sender display name |
| `SSO_ENABLED` | `"false"` | Enable SSO/OIDC authentication |
| `SSO_CLIENT_ID` | - | OIDC client ID |
| `SSO_AUTHORITY` | - | OIDC issuer URL |
| `CORS_ALLOWED_ORIGIN` | `DOMAIN` | CORS allowed origin |
| `MAILGUN_DOMAIN` | - | Mailgun sending domain |

### Inviting people while signups are closed

Allow one address to register, then ask that person to sign up as usual:

```bash
curl -X POST https://vault.example.com/admin/invite \
  -H "Authorization: Bearer $ADMIN_TOKEN" -H "Content-Type: application/json" \
  -d '{"email":"person@example.com"}'
```

Organization invites only work for people who already have an account.

### Secrets (`wrangler secret put -c wrangler.local.toml`)

| Secret | Description |
|--------|-------------|
| `RSA_PRIVATE_KEY_PEM` | RSA private key for JWT signing (PKCS#1 or PKCS#8 PEM) |
| `ADMIN_TOKEN` | Admin panel authentication token |
| `MAIL_API_KEY` | API key for Resend/SendGrid/Mailgun |
| `SSO_CLIENT_SECRET` | OIDC client secret |

### Bindings

| Binding | Type | Description |
|---------|------|-------------|
| `DB` | D1 Database | Main database |
| `KV` | KV Namespace | 2FA email codes, SSO state, files when R2 is not set |
| `ATTACHMENTS` | R2 Bucket (optional) | File attachments and Send files |
| `NOTIFICATION_HUB` | Durable Object | WebSocket push notifications |

## Email Setup

### Cloudflare Email Workers (Free)
1. Enable Email Routing on your domain
2. Uncomment `[[send_email]]` in `wrangler.local.toml`
3. Set `MAIL_ENABLED = "true"`, `MAIL_BACKEND = "cloudflare"`

### Resend / SendGrid / Mailgun
```bash
npx wrangler secret put MAIL_API_KEY -c wrangler.local.toml
```
Set `MAIL_BACKEND` to `resend`, `sendgrid`, or `mailgun`.

When email cannot be sent, organization invites are accepted automatically and only need to be confirmed.

## SSO/OIDC Setup

1. Register client in your OIDC provider (Keycloak, Auth0, Okta, etc.)
2. Redirect URI: `https://your-worker.workers.dev/identity/connect/oidc-signin`
3. Set secrets and vars:
```bash
npx wrangler secret put SSO_CLIENT_SECRET -c wrangler.local.toml
```
```toml
SSO_ENABLED = "true"
SSO_CLIENT_ID = "vaultwarden"
SSO_AUTHORITY = "https://auth.example.com/realms/master"
```

## Testing

Create `.dev.vars` (ignored by git) for the local server:

```bash
RSA_PRIVATE_KEY_PEM="<PEM key, newlines written as \n>"
ADMIN_TOKEN="test-admin-token"
DOMAIN="http://localhost:8787"
SIGNUPS_ALLOWED="true"
```

```bash
for f in migrations/*.sql; do npx wrangler d1 execute vaultwarden --local --file="$f"; done
npm run dev &
npm run test:full   # once the server is up
```

## Cloudflare Free Tier Limits

| Resource | Free Limit | Typical Personal Usage |
|----------|-----------|----------------------|
| Workers requests | 100K/day | ~100-1000/day |
| D1 reads | 5M rows/day | ~1000-5000/day |
| D1 writes | 100K rows/day | ~100-500/day |
| D1 storage | 5 GB | < 100 MB |
| R2 storage | 10 GB | Depends on attachments |
| Durable Objects | Free tier | 1 per user (hibernated) |

## Security Model

- **Zero-knowledge**: All encryption/decryption happens client-side
- **Double-hashed passwords**: client PBKDF2/Argon2, then server PBKDF2 (`PASSWORD_ITERATIONS`)
- **RSA-256 JWTs**: Private key stored as Cloudflare secret
- **2FA enforcement**: TOTP + email verified during login flow
- **Access control**: per-cipher ownership, organization roles and collection permissions
- **Rate limits**: 10 attempts per 15 minutes for login/2FA, Send passwords and the admin token
- **TOTP**: each code is accepted once
- **Security stamp rotation**: Invalidates all sessions on password change
- **Constant-time comparison**: For all password and token checks
- **Configurable CORS**: Restrict to your vault domain

## License

AGPL-3.0 (same as original Vaultwarden)

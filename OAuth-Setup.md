# OAuth Setup

This page explains the minimum OAuth configuration flow.

## 1) Register provider app

Create OAuth apps in your provider portal:

- Google Cloud Console (for Gmail)
- Microsoft Entra ID / Azure Portal (for Microsoft 365)

Use callback URL:

- `http://127.0.0.1:7777/oauth/callback`

## 2) Configure `mail-bridge.yml`

Define app credentials under `oauth_apps`, for example:

- `provider`
- `client_id`
- `client_secret`
- `redirect_url`
- `tenant` (for Microsoft 365 when needed)

For each account in `accounts`, set:

- `provider`
- `oauth_ref` (must match an entry in `oauth_apps`)
- `local_login` credentials used by your local mail client

## 3) Authorize in Admin UI

1. Start the proxy.
2. Open `http://127.0.0.1:7777`.
3. Sign in as admin.
4. Run OAuth authorization for each account.

## 4) Configure your mail client

- IMAP host: `127.0.0.1`, port `1143`
- SMTP host: `127.0.0.1`, port `1025`
- Username/password: values from `accounts[].local_login`

# Troubleshooting

Common issues and quick checks.

## Port already in use

Symptom: app fails to bind SMTP/IMAP/Admin port.

Fix:

- change `listen` ports in `mail-bridge.yml`
- restart app/service

## OAuth callback mismatch

Symptom: OAuth flow fails during callback/redirect.

Fix:

- ensure `redirect_url` matches exactly what is registered in provider app
- common value: `http://127.0.0.1:7777/oauth/callback`

## Service fails to start

Check:

- `C:\proxy-mail\mail-bridge.out.log`
- `C:\proxy-mail\mail-bridge.err.log`
- `sc.exe query MailBridge`

## Build errors

Check:

- Go version is 1.22 or newer
- run `go mod tidy`
- rebuild with `.\scripts\build.ps1`

## Authentication issues in mail client

Check:

- client uses local endpoints (`127.0.0.1`)
- credentials match `accounts[].local_login`
- OAuth authorization completed successfully in Admin UI

# oauth2-mail-proxy Wiki

Welcome to the official wiki for `oauth2-mail-proxy`.

## Overview

`oauth2-mail-proxy` is a local Windows-focused IMAP/SMTP bridge that lets mail clients authenticate through OAuth2 (Gmail and Microsoft 365) instead of storing provider passwords in the client.

## Start Here

- [Installation](Installation)
- [Windows Service](Windows-Service)
- [OAuth Setup](OAuth-Setup)
- [Troubleshooting](Troubleshooting)

## Default Local Endpoints

- SMTP: `127.0.0.1:1025`
- IMAP: `127.0.0.1:1143`
- Admin UI: `127.0.0.1:7777`

## Security Reminder

Never commit real credentials. Keep local secrets in `mail-bridge.yml` and ensure it stays ignored by Git.

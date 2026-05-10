# Installation

This guide covers local setup on Windows.

## Requirements

- Windows 10/11
- Go 1.22+
- PowerShell

## 1) Clone and build

```powershell
git clone https://github.com/mirelsen/oauth2-mail-proxy.git
cd oauth2-mail-proxy
powershell -ExecutionPolicy Bypass -File .\scripts\build.ps1
```

Expected output binary:

- `dist\mail-bridge.exe`

## 2) Create local configuration

```powershell
copy .\scripts\mail-bridge.yml.example .\mail-bridge.yml
```

Then edit:

- `accounts`
- `oauth_apps`
- `security.admin_password_hash`

Generate password hash:

```powershell
go run .\cmd\hashpw
```

## 3) Run manually

```powershell
.\dist\mail-bridge.exe --config .\mail-bridge.yml
```

Open Admin UI:

- `http://127.0.0.1:7777`

# Windows Service

Run the proxy in the background and auto-start it after reboot.

## Install service

Open PowerShell as Administrator and run:

```powershell
powershell -ExecutionPolicy Bypass -File .\service.ps1
```

The script:

- installs NSSM if needed
- creates/updates the `MailBridge` service
- configures restart policy
- enables auto-start
- writes logs to local files

## Useful paths

- stdout log: `C:\proxy-mail\mail-bridge.out.log`
- stderr log: `C:\proxy-mail\mail-bridge.err.log`

## Useful commands

```powershell
sc.exe query MailBridge
sc.exe start MailBridge
sc.exe stop MailBridge
```

If NSSM is present:

```powershell
.\nssm\nssm.exe restart MailBridge
```

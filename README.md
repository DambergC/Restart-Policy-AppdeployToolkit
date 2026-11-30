# Restart-Policy-AppdeployToolkit

A restart (reboot) policy solution for Windows clients built on the [PSAppDeployToolkit (PSADT)](https://psappdeploytoolkit.com/). It enforces a maximum-uptime policy by prompting users to restart their computer — with friendly dialogs, deferral options, and a hard deadline — and is designed to be deployed through **Microsoft Configuration Manager (ConfigMgr/MECM)** or **Microsoft Intune**.

## Why?

Machines that run for weeks without a restart miss pending Windows Updates, accumulate memory/driver issues, and fall out of compliance. Forcing an immediate reboot frustrates users; this toolkit provides a middle ground:

- ✅ Detects when a client exceeds the allowed uptime (or has a pending reboot)
- 💬 Shows a branded, user-friendly restart prompt via PSADT dialogs
- ⏳ Lets users defer the restart a configurable number of times
- ⏰ Enforces a countdown/deadline after which the restart runs automatically
- 📦 Packages cleanly for ConfigMgr applications/baselines or Intune Win32 apps

## How it works

1. **Detection** – A detection/discovery script checks the client's last boot time (and optionally pending-reboot state). If uptime is within the allowed window, the client is compliant and nothing happens.
2. **Notification** – When the threshold is exceeded, the PSADT deployment runs and shows a restart prompt with the remaining deferrals and countdown.
3. **Deferral** – The user may postpone the restart until the deferral limit or deadline is reached.
4. **Enforcement** – Once deferrals are exhausted (or the countdown expires), the computer restarts gracefully.

## Repository layout

> ⚠️ This repository is under initial development — the structure below reflects the planned layout.

```
.
├── Invoke-AppDeployToolkit.ps1   # Main PSADT deployment script (restart policy logic)
├── PSAppDeployToolkit/           # PSADT framework files
├── SupportFiles/                 # Branding, icons, configuration
├── Detection/                    # Detection scripts for ConfigMgr/Intune
└── README.md
```

## Configuration

Typical settings you can adjust in the deployment script:

| Setting | Description | Example |
|---|---|---|
| `MaxUptimeDays` | Allowed days since last restart before the policy triggers | `7` |
| `DeferralLimit` | Number of times a user may postpone the restart | `3` |
| `CountdownSeconds` | Countdown shown before the forced restart | `3600` |

## Deployment

### ConfigMgr (MECM)
1. Create an application (or configuration baseline) pointing at the package content.
2. Use the detection script to evaluate uptime compliance.
3. Deploy to your workstation collection as required.

### Intune
1. Wrap the content with the [Win32 Content Prep Tool](https://learn.microsoft.com/en-us/intune/intune-service/apps/apps-win32-prepare) (`IntuneWinAppUtil.exe`).
2. Use the detection script as a custom detection rule.
3. Assign to your device groups as required.

## Requirements

- Windows 10/11 client
- PowerShell 5.1 or later
- PSAppDeployToolkit (bundled with the package)
- ConfigMgr client or Intune management extension

## Contributing

Issues and pull requests are welcome.

## License

See [LICENSE](./LICENSE) (to be added).

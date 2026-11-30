# RestartPolicy for Windows 11

English | [Svenska](README.sv.md)

Standalone restart reminders based on the last Windows boot, using the locally packaged **PSAppDeployToolkit 4.1.8**. No SQL, Active Directory, MessengerTool configuration or MessengerTool module is required.

**The example configuration can restart the computer automatically.** Set `UseToolkitRestartPrompt` to `false` for acknowledgement-only reminders without an automatic restart. Pilot the policy before deployment.

## Default behavior

| Time since Windows boot | Action |
| --- | --- |
| 66 hours | Reminder: at most 6 hours until the deadline |
| 69 hours | Reminder: at most 3 hours left |
| 71 hours 30 minutes | Toolkit restart dialog with a 30-minute countdown |
| 72 hours or later | Same restart dialog if not already shown |

Time comes from `Win32_OperatingSystem.LastBootUpTime`, including sleep and hibernation, not login or script startup. Windows Fast Startup can preserve the boot time across shutdown and power-on; choose **Restart** to reset it.

Each process checks once and exits. The scheduled task starts a new check every minute by default; reminders appear on the next check, not necessarily at the exact threshold. After sleep or a late login only the most urgent due stage is shown. If no active user session is available, the next scheduled run can try again.

Ordinary reminders are acknowledged at most once per stage **per computer and Windows boot**, in `HKLM:\SOFTWARE\RestartPolicy`. This state is shared across users and processes and resets after a real reboot. Acknowledgement does not postpone the next stage or deadline. With the restart prompt disabled, no more reminders appear after the final reminder is acknowledged until the next boot.

Ordinary dialogs close after `DialogTimeoutSeconds`; a timeout is not an acknowledgement and the next run retries or selects a more urgent stage. A process waits while a dialog is open, potentially until reboot for the restart dialog. Concurrent runs are prevented.

## Requirements and installation

- Windows 11, 64-bit Windows PowerShell 5.1 and local administrator rights for installation.
- The entire repository folder, including the XSD and the unmodified, locally packaged PSAppDeployToolkit **4.1.8**. No download occurs at runtime.
- The task runs as **SYSTEM**. Manual tests can also run from an elevated administrator session; standard users are rejected because state is shared in HKLM.

Example layout (the toolkit's other files and subdirectories are also required):

```text
C:\Program Files\AppDeployToolkit-MessengerTool\
  RestartPolicy\
    Start-RestartPolicy.ps1
    Register-RestartPolicyTask.ps1
    RestartPolicy.psm1
    RestartPolicy.xml
    RestartPolicy.xsd
    Dependencies\
      PSAppDeployToolkit\
        4.1.8\
          PSAppDeployToolkit.psd1
          ...
```

The folder can also be deployed independently; configure the local toolkit path in XML. Protect **code, XML, XSD and the entire toolkit directory** with file ACLs: only SYSTEM and administrators should be able to modify them; ordinary users should only read/execute. Never load SYSTEM code from a user-writable path. Default Program Files ACLs are a suitable starting point. Keep the HKLM key non-writable by ordinary users.

Edit the XML, then run in **elevated 64-bit Windows PowerShell**:

```powershell
$root = 'C:\Program Files\AppDeployToolkit-MessengerTool\RestartPolicy'
& "$root\Register-RestartPolicyTask.ps1" -ConfigPath "$root\RestartPolicy.xml"
```

Registration creates or replaces only the `RestartPolicy` task and starts it immediately. It runs as SYSTEM at startup, at logon and on a daily repeating schedule, including on battery and without an execution time limit. Concurrent scheduled instances are ignored. Task Scheduler retries failures three times at one-minute intervals; persistent errors require administrator intervention. Re-register after upgrading or changing `PollSeconds`. Use `-WhatIf` to preview registration or `-TaskName` for a different name. Multiple policy instances on one computer are not supported.

## XML settings

`RestartPolicy.xml` is validated against `RestartPolicy.xsd` at process startup. Invalid settings terminate the process; DTDs and external entities are prohibited. Keep the element order from the example.

| Setting | Meaning |
| --- | --- |
| `ToolkitModulePath` | Toolkit manifest; relative paths are resolved against the XML directory. |
| `RestartAfterHours` | Whole hours from boot, 1–8760; default 72. |
| `PollSeconds` | Whole-minute scheduled interval, 60–3600 seconds; default 60. Re-register after changing it. |
| `DialogTimeoutSeconds` | Ordinary dialog timeout, 10–300 seconds; default 120. Must not exceed toolkit `UI.DefaultTimeout`. |
| `UseToolkitRestartPrompt` | `true` enables the toolkit restart dialog for the final reminder and overdue stage. `false` or omitted uses acknowledgement dialogs. |
| `AllowMove` | `true` allows moving ordinary reminders using toolkit `AllowMove`. Default is `false`, including when omitted in older XML. Does not affect the restart dialog. |
| `Title` | Dialog title. |
| `AcknowledgeButtonText` | Button text, 1–200 characters; `Timeout` is reserved. |
| `OverdueMessage` | Text for the overdue ordinary reminder. |
| `Reminders/Reminder` | One or more reminder texts with a `MinutesBefore` attribute. |

`MinutesBefore` values must be unique positive integers, no greater than 1440 and less than `RestartAfterHours × 60`. XML ordering does not matter. Defaults are **360, 180 and 30**, meaning minutes remaining, not hours elapsed.

With the restart prompt enabled, `Show-ADTInstallationRestartPrompt` is used from the smallest `MinutesBefore` threshold, even if the deadline has already passed. **The computer can restart automatically when the countdown ends.** The countdown is the full smallest reminder interval from dialog launch, not the remaining time until the deadline. The final 30 seconds cannot be hidden. Toolkit-localized text is used instead of `Reminder`, `OverdueMessage`, `AcknowledgeButtonText` or `DialogTimeoutSeconds`.

The script exits if there is no active session during its check. However, the toolkit can restart silently if the session disappears between that check and its own session check. The restart dialog returns no acknowledgement; if it returns without a restart, the next scheduled run retries.

Ordinary dialog text can contain `{DeadlineLocal}`, replaced with the deadline in local time (`yyyy-MM-dd HH:mm`). XML is not evaluated as PowerShell and toolkit markup in messages is neutralized. Escape XML special characters (for example `&amp;` and `&lt;`) and save as UTF-8.

After changing XML:

```powershell
Stop-ScheduledTask -TaskName 'RestartPolicy'
& "$root\Register-RestartPolicyTask.ps1" -ConfigPath "$root\RestartPolicy.xml"
```

Acknowledgements persist across process restarts. Changing policy or times does not redisplay acknowledged or less urgent stages during the same boot. To reset deliberately for a pilot, stop the task, remove **only** `HKLM:\SOFTWARE\RestartPolicy` as administrator, then start the task.

## Logs and troubleshooting

`Write-ADTLogEntry` writes to `RestartPolicy.log` in toolkit `Toolkit.LogPath` (default `C:\Windows\Logs\Software`), using toolkit `LogStyle` and source `RestartPolicy`. A warning is logged before launching a real restart dialog, including the selected stage and countdown; logging must succeed before the dialog is launched. Missing active sessions, timeouts and returned restart prompts are warnings because a later run can retry. A check with nothing due does not log a result. Errors before logging is initialized are terminating PowerShell errors and fail the task.

For detailed decision diagnostics, add `-Log` to a manual run or task registration:

```powershell
& "$root\Register-RestartPolicyTask.ps1" -ConfigPath "$root\RestartPolicy.xml" -Log
```

This appends timestamped lines to `RestartPolicy-diagnostic.log` beside the script. It records boot and evaluation times, uptime, deadline, remaining time, acknowledgement state, every configured stage and its eligibility/status, selected dialog, countdown and result. `Restart decision` is calculated before the session check; it does not mean a restart has already happened. Times include local UTC offsets. The file grows on every check and needs your normal retention procedure. SYSTEM or the administrator needs write access to the directory; do not make it writable by ordinary users. Log errors stop the run. Without `-Log`, this diagnostic file is not written.

The packaged toolkit's `Config/config.psd1` describes options such as `UI.DialogStyle`, `UI.DefaultTimeout`, `Assets`, `Toolkit.LogStyle` and `Toolkit.LogPath` for further investigation. The packaged directory is signed and should not be edited. Follow toolkit documentation for separately managed future customization, and pilot any changes to restart or session behavior.

```powershell
Get-ScheduledTask -TaskName 'RestartPolicy'
Get-ScheduledTaskInfo -TaskName 'RestartPolicy'
Get-ItemProperty -LiteralPath 'HKLM:\SOFTWARE\RestartPolicy' -ErrorAction SilentlyContinue
```

For a manual policy check, first stop the task and run the script in a separate SYSTEM process or elevated administrator session:

```powershell
Stop-ScheduledTask -TaskName 'RestartPolicy' -ErrorAction SilentlyContinue
& "$root\Start-RestartPolicy.ps1" -ConfigPath "$root\RestartPolicy.xml"
```

Administrator mode uses the same HKLM state and toolkit session bridge as SYSTEM. An active user session is still needed for a dialog.

### Safe dialog previews

Stop the scheduled task first and use **elevated 64-bit PowerShell** with an active user session:

```powershell
Stop-ScheduledTask -TaskName 'RestartPolicy'
& "$root\Start-RestartPolicy.ps1" -ConfigPath "$root\RestartPolicy.xml" -Demo -Log
& "$root\Start-RestartPolicy.ps1" -ConfigPath "$root\RestartPolicy.xml" -Demo -DemoMinutesBefore 30 -Log
& "$root\Start-RestartPolicy.ps1" -ConfigPath "$root\RestartPolicy.xml" -Demo -DemoMinutesBefore 0 -Log
& "$root\Start-RestartPolicy.ps1" -ConfigPath "$root\RestartPolicy.xml" -DemoRestartPrompt -Log
```

`-Demo` and `-DemoRestartPrompt` are mutually exclusive and cannot run as SYSTEM or through the registration script. `-DemoMinutesBefore` requires `-Demo` and must match a configured stage or be 0 for the overdue message. The default is the earliest configured reminder. Demos validate XML and the toolkit but do not read real boot/acknowledgement state or save acknowledgements. The ordinary demo uses XML text even for the final stage.

**Neither demo restarts the computer.** The restart preview is a static image of the packaged toolkit's dialog, with configured title, toolkit language, assets, dialog style and initial countdown. Its original buttons are not interactive and the countdown is inactive; only the preview's close button works. The original dialog's dormant timer is disposed before rendering, and its controls are not shown. The preview uses version-locked internal 4.1.8 constructors because there is no public preview API; errors terminate the demo without falling back to an active restart dialog. It requires STA; start `powershell.exe -STA` as administrator if needed. Diagnostic demo entries are marked `DEMO`.

Restart the task with `Start-ScheduledTask -TaskName 'RestartPolicy'` afterward. **The real policy applies again**, including any automatic restart.

Run isolated Pester 5 tests from the repository root:

```powershell
Invoke-Pester -Path .\RestartPolicy.Tests.ps1 -CI
Invoke-ScriptAnalyzer -Path . -Recurse -Severity Error
```

Tests mock the clock, registry and toolkit; Windows tests also render both packaged restart-dialog styles without showing the originals. They do not change the actual boot time or HKLM state. Also verify on a Windows 11 pilot: both preview styles and closing/timeouts, interactive SYSTEM dialogs, no logged-in user, user switching, sleep, process restart and a real Windows restart. Mocked tests cannot replace this.

## Uninstall

```powershell
Stop-ScheduledTask -TaskName 'RestartPolicy'
Unregister-ScheduledTask -TaskName 'RestartPolicy' -Confirm:$false
# Optional: remove only this policy's acknowledgements.
Remove-Item -LiteralPath 'HKLM:\SOFTWARE\RestartPolicy' -Recurse -Force
```

Remove the deployed RestartPolicy folder according to your distribution procedure. Do **not** remove a shared toolkit directory still used by MessengerTool.

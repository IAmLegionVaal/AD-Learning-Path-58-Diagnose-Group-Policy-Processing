# AD Learning Path 58 — Diagnose Group Policy Processing

## Goal
Explain why a user or computer setting did or did not apply, correct the root cause, and prove the intended state.

## Prerequisites
- Test user and computer
- Known test GPO
- GPMC/RSAT
- Access to client and DC logs

## Diagnostic steps
1. Record the expected setting, target identity, computer, OU, GPO name, and link location.
2. Generate text and HTML `gpresult` reports.
3. Review applied and denied GPOs and the stated denial reason.
4. Check the GroupPolicy Operational log at the processing time.
5. Verify DNS, DC discovery, time, and access to SYSVOL.
6. Review link state, order, security filtering, WMI filter, inheritance, enforcement, loopback, and user versus computer scope.
7. Check AD replication when different DCs show different policy versions.
8. Correct one root cause, refresh policy, and validate the controlled setting itself.

## Commands
```powershell
gpresult.exe /h "$env:TEMP\gpresult.html" /f
gpresult.exe /r
Get-WinEvent -LogName 'Microsoft-Windows-GroupPolicy/Operational' -MaxEvents 100
Test-Path '\\corp.lab\SYSVOL\corp.lab\Policies'
nltest.exe /dsgetdc:corp.lab
repadmin.exe /replsummary
Get-GPInheritance 'OU=Workstations,DC=corp,DC=lab'
gpupdate.exe /force
```

## Evidence
Under `evidence/`, store expected and observed state, OU/link path, `gpresult` report, denied-GPO reason, relevant events, SYSVOL/DC checks, replication state, root cause, remediation, and final pass/fail status.

## Troubleshooting guide
- GPO absent: verify object location, link, inheritance, and replication.
- GPO denied: review security and WMI filtering.
- GPO applies but the setting is absent: verify user/computer side, preference behavior, registry/file path, and competing policy.
- Different results across clients: compare selected DC, site, network state, and policy version.

## Security notes
Do not remove filtering or enforcement broadly just to make a setting apply. Preserve the original policy state and make the smallest scoped correction.

## Cleanup
Remove the disposable fault and test GPO after the successful post-fix result is captured.

## Next activity
`AD-Learning-Path-59-Harden-Privileged-Administration`

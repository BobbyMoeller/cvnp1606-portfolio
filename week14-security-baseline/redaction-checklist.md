Submission Redaction Checklist


| File Name | File Type | Sensitive Data Audit Findings | Status |
| :--- | :--- | :--- | :--- |
| baseline-variance-note.md | Markdown | Contains only generic policy status and Defender/Firewall configuration values. No PII, credentials, Tenant IDs, or recovery keys present. | PASS |
| bitlocker-sop.md | Markdown | All recovery key examples and ticket log references are replaced with the [RECOVERY-KEY-REDACTED] placeholder. No real keys or PII present. | REDACTED |
| defender-status.txt | Text Output | Standard Get-MpComputerStatus output. Contains local Defender ComputerID GUID (93C4A5A4-5CD7-462B-98DB-4D166ACAA060), which is a non-sensitive local machine identifier. PSComputerName is blank. No usernames, emails, or secrets. | PASS |
| firewall-status.txt | Text Output | Standard Get-NetFirewallProfile output for Domain, Private, and Public profiles. No IP addresses, usernames, hostnames, or secrets. | PASS |
| disk-encryption-policy.jpg | Screenshot | Intune ACME-BitLocker-Review configuration settings blade. Properly croppedno browser bar, signed-in user UPN/email, Tenant ID, or recovery keys visible. | PASS |
| security-policy-assignment.png | Screenshot | Intune ACME-Firewall-Baseline assignment blade showing generic lab group ACME-Pilot-Devices. Properly cropped no signed-in user UPN/email or Tenant ID visible. | PASS |
| security-policy-settings.jpg | Screenshot | Intune ACME-Firewall-Baseline configuration settings blade. Properly cropped,no signed-in user UPN/email or Tenant ID visible. | PASS |
| Get-NetFirewallProfile-Output.png | Screenshot | PowerShell terminal output. Displays lab directory path C:\Users\acme.com\Documents\cvnp1606-portfolio\week14-security-baseline> using the generic lab account acme.com. No real PII, IPs, or secrets visible. | PASS |
| Get-MpComputerStatus-Output.png | Screenshot | PowerShell terminal output showing Defender status and local ComputerID GUID. No prompt/username, emails, or secrets visible. | PASS |

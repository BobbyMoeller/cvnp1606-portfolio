Bobby Moeller

Matt M

CVNP1606

12/1/2026


In this scenario, ACME is undergoing an external security audit and Riley needs documented proof that every managed endpoint meets the security baseline. Maya has flagged two devices showing non-compliant Defender status in Intune. We must document at least one endpoint security policy, verify local Defender and firewall posture using PowerShell, produce a baseline variance note comparing local state to policy intent, and write a BitLocker SOP — all while ensuring no sensitive data (recovery keys, credentials, or PII) appears in the final submission.

First, I ran Get-MpComputerStatus in PowerShell to see Microsoft Defender's status, exported the output to defender-status.txt, and captured a terminal screenshot. Next, I ran Get-NetFirewallProfile to check the Domain, Private, and Public firewall profiles, exported the results to firewall-status.txt, and verified the file using Get-Content. In the provided screenshots, I reviewed the ACME-Firewall-Baseline policy settings and confirmed its assignment to the ACME-Pilot-Devices group. I then compared my local PowerShell outputs against Intune policy intent and documented the findings and security gaps, including outdated Defender signatures, disabled Tamper Protection, and unconfigured default firewall actions, which was entered in baseline-variance-note.md. Then, I reviewed the ACME-BitLocker-Review policy, noting the XTS-AES 256-bit encryption settings for OS and fixed drives, and confirmed the Microsoft Entra ID recovery key backup path. Using this information, I created bitlocker-sop.md covering enforcement, recovery key backup, authorization, and ticket documentation with [RECOVERY-KEY-REDACTED] placeholders and audited every file and screenshot in my submission to redaction-checklist.md.


Evidence:

Screenshot Folder: Screenshots for each step

baseline-variance-note.md

bitlocker-sop.md

defender-status.txt

evidence-report.txt

firewall-status.txt

redaction-checklist.md


Portfolio Card: I was able to verify Defender and BitLocker policy against an Intune security baseline, documented those baseline variance findings to be used for an external audit, and redacted my evidence following the sensitive-data handling standard.

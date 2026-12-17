# Final ACME Audit — CVNP1606 Practicum README

**Author:** Bobby Moeller  
**Course:** CVNP1606  
**Date:** 12/17/2026  

---

## 1. Scenario Summary

Nexus is the managed service provider that is supporting ACME's Windows endpoint environment during an external security and compliance audit. I was asked to prove that ACME's devices meet the baseline standards across local access controls, endpoint security, cloud configuration, and Windows Update patching, all of these backed by clean, redacted evidence. This audit demonstrates a complete,  workflow that pairs Intune policy intent with cloud reporting telemetry and local PowerShell verification, that is ready for an auditor or engineer to review without exposing credentials or recovery keys.

---

## 2. Tools Used Across the Course

- **PowerShell:** `Get-LocalUser`, `Get-LocalGroupMember`, `Get-MpComputerStatus`, `Get-NetFirewallProfile`, `Get-WinEvent`, `Get-ComputerInfo`, `manage-bde`, `Out-File`
- **Microsoft Intune admin center:** Update rings, Compliance policies, Endpoint security policies, Reports, Remote actions, and Device assignment/check-in, and monitoring
- **Settings Catalog:** Windows configuration profiles
- **Microsoft Entra ID:** Group management and BitLocker recovery key backup verification
- **Windows Security Stack:** Microsoft Defender Antivirus, Windows Defender Firewall, BitLocker Drive Encryption 
- **Windows Autopilot & Diagnostics:** Event Viewer, Windows Update history
- **Virtualization:** VMware Workstation Pro 

---

## 3. Three Things I Got Right

1. 
2. **Applying redaction:** I wrote `[RECOVERY-KEY-REDACTED]` placeholders in `bitlocker-sop.md`, audited screenshots and exports in `redaction-checklist.md`.
3. **Pairing raw artifacts with clear context notes:** Instead of having unlabeled screenshots into a folder, I tried to attach short cnotes explaining the screenshot and what step it went to.

---

## 4. One Thing I Would Do Differently

I feel like this semester, I was prettey inconsistant. From changing formats halfway though the semester, or doing something new, or not doing something I did before. This can make each week drasticly differnt from the next. So I would try to keep the same standerd toughout the weeks if I had to do this again.

---

## 5. Portfolio Card

This audit shows I can manage, audit, and document Windows endpoints using PowerShell, Microsoft Intune, Entra ID, Defender, Firewall, BitLocker, and patch-ring reporting to create redacted evidence and safe operational SOPs that goes well into a Tier 1 help desk role.
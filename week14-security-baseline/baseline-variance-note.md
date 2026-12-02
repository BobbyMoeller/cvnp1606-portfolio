#Endpoint Security Baseline Variance Note


Summary

No Intune Endpoint Security policies are currently configured or assigned in the tenant.  

Because no Antivirus, Firewall, or Security Baseline policies exist in Intune, there is no enforced policy to compare against. All observed local settings reflect the Windows OS defaults rather than the Intune-managed configurations. While some protections such as, Real-Time Protection and Firewall profiles, are active by default, there are several security gaps that exists such as out-of-date Defender signatures, disabled Tamper Protection, and unmanaged firewall profiles.

---

Variances & Security Gaps

| Setting Name | Local Value (PowerShell) | Policy Value (Intune) | Most Likely Cause |
| :--- | :--- | :--- | :--- | :--- |
| Intune Endpoint Security Policy Coverage | Local OS defaults active | No policy configured / assigned | Endpoint Security policies (Antivirus, Firewall, Security Baselines) have not yet been created or assigned in Intune. | 
| DefenderSignaturesOutOfDate | True (Signature Age: 9 days; Last Updated: 11/22/2026 2:41:55 PM) | Not configured (Expected: False / up to date) | No Intune signature update schedule enforced, or VM was powered off/disconnected from Windows Update  | 
| IsTamperProtected | False (TamperProtectionSource: E3 transition) | Not configured (Expected: True) | Tamper Protection is not enforced via Intune Endpoint Security or Microsoft Defender for Endpoint. Device is in an E3 transition state without active enforcement. | 
| QuickScanAge / FullScanAge | Quick Scan: 20 days (11/11/2026); Full Scan: 4294967295 (Never run) | Not configured | No scheduled scan policy deployed via Intune Antivirus policy. | 
| Firewall DefaultInboundAction & DefaultOutboundAction (Domain, Private, Public) | NotConfigured | Not configured (Expected: Inbound Block, Outbound Allow) | No Intune Firewall policy is assigned. Windows falls back to default behavior without enforcement. | 
| Firewall LogBlocked (Domain, Private, Public) | False | Not configured (Expected: True for security auditing) | Windows Firewall does not log dropped packets by default unless enabled by policy. | 
| SmartAppControlState | Off | Not configured | Smart App Control is disabled by default on existing/non-clean-install Windows images unless enabled during OOBE or by a policy. | 
| DeviceControlState | Disabled | Not configured | Device Control (removable media restrictions) is not enabled by default without an Intune Device Control policy. |


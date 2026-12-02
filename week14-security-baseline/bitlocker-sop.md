BitLocker Drive Encryption Standard Operating Procedure (SOP)

Document Owner: Endpoint Security / IT Operations  
Applies To: All Windows 10/11 endpoints managed by Microsoft Intune  
Related Intune Policy: ACME-BitLocker-Review (Endpoint security → Disk encryption)

---

1. Enforcement

BitLocker Drive Encryption is enforced through Microsoft Intune to protect data against unauthorized access from lost or stolen devices.

Policy Path: Microsoft Intune admin center → Endpoint security → Disk encryption → ACME-BitLocker-Review.
Cipher Strength & Encryption Methods:
Operating System Drives: XTS-AES 256-bit
Fixed Data Drives: XTS-AES 256-bit
Removable Data Drives: AES-CBC 128-bit (default)
Silent Encryption & Hardware Requirements:
Devices must have a functioning TPM 2.0 chip enabled in UEFI/BIOS.
Encryption is triggered silently without requiring end-user interaction, provided the device is Microsoft Entra joined and recovery key is configured.
Verification: Administrators can confirm encryption compliance though Intune → Devices → Monitor → Encryption report or locally from PowerShell (Get-BitLockerVolume).

---

2. Recovery Key Backup Path


Primary Backup Location: Microsoft Entra ID
Enforcement Rule: The Intune BitLocker policy is configured to require recovery key backup to Microsoft Entra ID prior to enabling BitLocker on the OS drive.
Admin Retrieval Path:
  1. Sign in to the Microsoft Intune admin center (intune.microsoft.com).
  2. Navigate to Devices → All devices → select the affected device.
  3. Select Recovery keys in the left-hand blade.
  4. Locate the matching Key ID and select Show recovery key.
  5. The 48-digit recovery password ([RECOVERY-KEY-REDACTED]) is displayed and logged automatically in Entra ID Audit Logs.
Prohibited Storage: Recovery keys ([RECOVERY-KEY-REDACTED]) must never be saved in local text files, spreadsheets, shared drives, email, or chat messages.

---

3. Authorization

Access to BitLocker recovery keys is restricted under the principle of least privilege and requires strict identity verification before release.

Authorized Retrievers: Only personnel assigned to the Help Desk Tier 2, Endpoint Administrator, Intune Administrator, or Cloud Device Administrator roles may view recovery keys.
Identity Verification (Required Before Release):
  1. Confirm the requester is the primary assigned user of the device in Intune.
  2. Verify the requester's identity using at least one out-of-band method (e.g., callback to their directory-listed phone number, live video verification with company badge, or written approval from their direct manager).
  3. Confirm the Recovery Key ID (first 8 characters) displayed on the user's blue BitLocker recovery screen matches the Key ID stored in Intune.
Secure Delivery: Read the 48-digit recovery key ([RECOVERY-KEY-REDACTED]) verbally over the verified phone/video call. Do not send [RECOVERY-KEY-REDACTED] via email, SMS, or Teams.
Key Rotation: Once the device successfully boots into Windows, Intune automatically triggers (or the technician manually initiates) a BitLocker key rotation so that the disclosed key (`[RECOVERY-KEY-REDACTED]`) is invalidated and replaced.

---

4. Ticket Documentation

Every BitLocker recovery event must be logged in the IT Service Management (ITSM) ticketing system for auditability, without exposing the recovery key itself.

Required Ticket Fields
Ticket Number: Unique ITSM incident/request ID
Requester Name & Department: Verified user requesting the unlock
Device Name / Asset Tag: Hostname matching Intune record
Trigger Reason: Cause of recovery prompt (e.g., BIOS/UEFI update, TPM reset, hardware change, unknown)
Verification Method: How the user's identity was confirmed
Recovery Key ID (First 8 Characters Only): Safe identifier used to match the key
Key Rotation Status: Confirmation that a new recovery key was escrowed post-unlock

